---
title: SSH Setup
---
## Setup
### Install

```
sudo pacman -S openssh
```

#### Enable SSH Server
```bash
sudo systemctl start sshd
sudo systemctl enable sshd
```

### `ssh-agent`

1. Enable the user service:
   ```bash
   systemctl --user enable --now ssh-agent
   ```
2. Add this line to `.bashrc`:
   ```bash
   export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/ssh-agent.socket"
   ```
3. Add this line to `~/.ssh/config`:
   ```bash
   AddKeysToAgent yes
   ```

## Key
### Create a key

```bash
ssh-keygen -t rsa -C "your_email@example.com"
ssh-add ~/.ssh/id_rsa
```

### Register the public key on the server

Add the public key to `~/.ssh/authorized_keys`:

```bash
echo 'your-public-key' >> ~/.ssh/authorized_keys
```

## Disable Password Login

Warning: before you do this, make sure that the login with the key works, or you lose the access.

1. Set this line in `/etc/ssh/sshd_config`:
   ```bash
   PasswordAuthentication no
   ```
2. Restart the SSH server:
   ```bash
   sudo systemctl restart sshd
   ```