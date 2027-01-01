---
title: AWS CodeCommit
---
CodeCommit is the Git repository service of AWS. These steps connect to it with SSH from Arch Linux or CachyOS. You need an IAM user and a CodeCommit repository.

## IAM Policy

Attach one of these AWS managed policies to the IAM user:

| Policy                       | Access                                     |
|:---------------------------- |:------------------------------------------ |
| `AWSCodeCommitPowerUser`     | Daily work (recommended)                   |
| `AWSCodeCommitFullAccess`    | All actions, also delete of a repository   |
| `AWSCodeCommitReadOnly`      | Read only                                  |

## SSH Key

IAM accepts only RSA keys, so an Ed25519 key does not work here.

1. Install Git and OpenSSH:
   ```bash
   sudo pacman -S git openssh
   ```
2. Make an RSA key:
   ```bash
   ssh-keygen -t rsa -b 4096 -f ~/.ssh/codecommit_rsa
   ```
3. Show the public key:
   ```bash
   cat ~/.ssh/codecommit_rsa.pub
   ```
4. In the IAM console, open the user and then **Security credentials**.
5. Upload the public key in the section for the SSH keys of CodeCommit.
6. Copy the **SSH key ID**. It starts with `APKA`.

## SSH Config

Add these lines to `~/.ssh/config`. Replace `APKAEXAMPLE` with your SSH key ID.

```
Host git-codecommit.*.amazonaws.com
    User APKAEXAMPLE
    IdentityFile ~/.ssh/codecommit_rsa
```

Let only your user read and write the file:
```bash
chmod 600 ~/.ssh/config
```

## Check the Connection

```bash
ssh git-codecommit.us-east-2.amazonaws.com
```

Use the region of your repository. At the first connection, SSH asks you to accept the host key. The answer tells you that the login was successful, and then the server closes the connection.

## Clone

```bash
git clone ssh://git-codecommit.us-east-2.amazonaws.com/v1/repos/my-repo
```

The SSH config gives the key ID, so the URL does not need it.
