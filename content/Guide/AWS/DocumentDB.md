---
title: Connect to DocumentDB from Your Computer
---
A DocumentDB cluster is in a VPC, and you cannot reach it from the internet. An EC2 instance in the same VPC can forward your connection through an SSH tunnel. For the database commands, see [[Cheat Sheet/PyMongo|PyMongo Cheat Sheet]].

## When You Need This

Use the tunnel for development, to run code on your own computer. In these cases you do not need it:

- **A few queries:** in the DocumentDB console, select the cluster and choose **Connect to cluster**. This opens AWS CloudShell in the VPC.
- **A VPN into the VPC:** allow the VPN in the security group of the cluster. Then connect as in [[#Connect from Inside the VPC]].
- **An app in production:** run it in the VPC.

AWS Session Manager can make the same tunnel without an open SSH port or a key file.

## AWS Setup

1. Make a **VPC** with subnets in two or more Availability Zones.
2. Start an **EC2** instance in the VPC:
   - Use an Ubuntu image.
   - Give it a public IP address.
   - In its security group, allow SSH (port 22) only from your IP address.
3. Make a **security group** for the cluster. Allow TCP port 27017 only from the security group of the EC2 instance.
4. In DocumentDB, make a **subnet group** with the subnets of the VPC.
5. Make the **DocumentDB cluster** with this VPC, subnet group, and security group.

## CA File

TLS is on by default in a new cluster. Download the certificate bundle on the computer that runs your code:

```bash
curl -O https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
```

## SSH Tunnel

Run this on your computer. Replace the two names in `<>`.

```bash
chmod 400 ec2Access.pem
ssh -i ec2Access.pem -L 27017:<cluster-endpoint>:27017 ubuntu@<ec2-host> -N
```

- `<cluster-endpoint>`: the endpoint of the cluster, for example `my-cluster.cluster-abc123.us-east-1.docdb.amazonaws.com`.
- `<ec2-host>`: the public DNS name of the EC2 instance.

The command prints nothing and continues to run. Keep it open while you work. `Ctrl+C` stops the tunnel.

## Connect with PyMongo

1. Install PyMongo in a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install pymongo
   ```
   In fish, use `source .venv/bin/activate.fish`.
2. Connect through the tunnel:
   ```python
   import pymongo

   client = pymongo.MongoClient(
       "mongodb://my-user:my-password@localhost:27017/"
       "?tls=true&tlsCAFile=global-bundle.pem"
       "&tlsAllowInvalidHostnames=true"
       "&directConnection=true&retryWrites=false"
   )
   print(client.admin.command("ping"))
   ```

- `tlsAllowInvalidHostnames=true`: the certificate has the name of the cluster, but you connect to `localhost`. The client still checks the certificate against the CA file.
- `directConnection=true`: the client talks only to the server at the end of the tunnel. It does not try to reach the other members of the cluster.
- `retryWrites=false`: DocumentDB engines before 8.0.2 do not support retryable writes.

If the password has characters such as `@`, `:`, or `/`, encode it with `urllib.parse.quote_plus`.

## Connect from Inside the VPC

Code that runs in the VPC needs no tunnel. Its security group must be a source in the security group of the cluster.

```python
import pymongo

client = pymongo.MongoClient(
    "mongodb://my-user:my-password@<cluster-endpoint>:27017/"
    "?tls=true&tlsCAFile=global-bundle.pem"
    "&replicaSet=rs0&readPreference=secondaryPreferred&retryWrites=false"
)
print(client.admin.command("ping"))
```

Here the host name is correct, so do not use `tlsAllowInvalidHostnames`.
