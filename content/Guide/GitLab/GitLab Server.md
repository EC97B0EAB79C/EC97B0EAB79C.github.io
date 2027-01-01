---
title: GitLab Server
---
These steps set up your own GitLab server with GitLab CE 19.7. Use Docker on Arch Linux and CachyOS. Use the package on Ubuntu. Replace `gitlab.example.com` with the name of your server.

## Install with Docker

GitLab makes no package for Arch Linux, so use the Docker image. Arch has a community package `gitlab`, but you set it up in a different way.

1. Install Docker and start it:
   ```bash
   sudo pacman -S docker
   sudo systemctl enable --now docker
   ```
2. Start GitLab. The configuration, the logs, and the data stay in `/srv/gitlab`.
   ```bash
   sudo docker run --detach \
     --hostname gitlab.example.com \
     --env GITLAB_OMNIBUS_CONFIG="external_url 'http://gitlab.example.com'" \
     --publish 80:80 --publish 443:443 --publish 22:22 \
     --name gitlab --restart always \
     --volume /srv/gitlab/config:/etc/gitlab \
     --volume /srv/gitlab/logs:/var/log/gitlab \
     --volume /srv/gitlab/data:/var/opt/gitlab \
     --shm-size 256m \
     gitlab/gitlab-ce:19.7.0-ce.0
   ```
3. Wait until the status is `healthy`. The first start takes some minutes.
   ```bash
   sudo docker ps
   ```

If your computer has an SSH server on port 22, use `--publish 2424:22`. Then add `gitlab_rails['gitlab_shell_ssh_port'] = 2424` to `gitlab.rb`, as in [[#Configure]].

### Update the Container

Read the [upgrade paths](https://docs.gitlab.com/update/upgrade_paths/) first, because you cannot skip some versions. Your data stays in `/srv/gitlab`.

1. Remove the old container:
   ```bash
   sudo docker stop gitlab
   sudo docker rm gitlab
   ```
2. Run the `docker run` command again with the new version tag.

## Install on Ubuntu

1. Install `curl`:
   ```bash
   sudo apt update && sudo apt install -y curl
   ```
2. Add the GitLab package source:
   ```bash
   curl --location "https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh" | sudo bash
   ```
3. Install GitLab:
   ```bash
   sudo EXTERNAL_URL="https://gitlab.example.com" apt install gitlab-ce
   ```

With an `https` address, GitLab gets a certificate from Let's Encrypt. Your server name must be public, and port 80 must be open from the internet.

To update, read the upgrade paths, then run:
```bash
sudo apt update && sudo apt install gitlab-ce
```

## First Login

The user is `root`. Read the first password.

Docker:
```bash
sudo docker exec gitlab cat /etc/gitlab/initial_root_password
```

Ubuntu:
```bash
sudo cat /etc/gitlab/initial_root_password
```

Log in, then change the password. GitLab deletes this file at the first `gitlab-ctl reconfigure` that runs more than 24 hours after the install. An update also runs `reconfigure`.

## Configure

The settings are in `/etc/gitlab/gitlab.rb`. The commands below are for Ubuntu. **For Docker, write `sudo docker exec -it gitlab` in place of `sudo`.**

1. Edit the file:
   ```bash
   sudo editor /etc/gitlab/gitlab.rb
   ```
2. Apply the changes:
   ```bash
   sudo gitlab-ctl reconfigure
   ```

### External URL with a Port

```ruby
external_url 'http://gitlab.example.com:8090'
```

GitLab then listens on port 8090. With Docker, also add `--publish 8090:8090` to the `docker run` command.

## Storage Paths

Add only the lines that you need. With Docker, each path is a path in the container. Add a volume for it to the `docker run` command, for example `--volume /mnt/nas:/mnt/nas`.

```ruby
# Git repositories. The path must end in /repositories.
gitaly['configuration'] = {
  storage: [
    { name: 'default', path: '/mnt/nas/git-data/repositories' },
  ],
}

# CI/CD artifacts
gitlab_rails['artifacts_path'] = '/mnt/nas/artifacts'
# LFS files
gitlab_rails['lfs_storage_path'] = '/mnt/nas/lfs-objects'
# Uploaded files
gitlab_rails['uploads_directory'] = '/mnt/nas/uploads'
# Backups
gitlab_rails['backup_path'] = '/mnt/nas/backups'
# Images of the container registry
gitlab_rails['registry_path'] = '/mnt/nas/registry'
```

- The old setting `git_data_dirs` does not work since GitLab 18.0.
- A new path does not move old files. On a server with data, move the files too.
- GitLab advises against a new uploads folder on a server that has data.

### Move the Repositories

> [!warning]
> Make a [[#Backup and Restore|backup]] first. `rsync --delete` removes files in the target folder that the source does not have.

1. Add the `gitaly['configuration']` block to `gitlab.rb`.
2. Apply it. This makes the new folder.
   ```bash
   sudo gitlab-ctl reconfigure
   ```
3. Stop GitLab:
   ```bash
   sudo gitlab-ctl stop
   ```
4. Copy the repositories. Do not add a `/` after `repositories`.
   ```bash
   sudo rsync -av --delete /var/opt/gitlab/git-data/repositories /mnt/nas/git-data/
   ```
5. Apply the settings again:
   ```bash
   sudo gitlab-ctl reconfigure
   ```
6. Check that the folder `repositories` is there:
   ```bash
   sudo ls /mnt/nas/git-data/
   ```
7. Start GitLab:
   ```bash
   sudo gitlab-ctl start
   ```
8. Open a project and clone it. Delete the old folder only after this works.

## Backup and Restore

Make a backup:
```bash
sudo gitlab-backup create
```

The file is in `/var/opt/gitlab/backups`, or in your `backup_path`.

The backup does **not** contain these two files. Copy them to a safe place:
```bash
sudo cp /etc/gitlab/gitlab.rb /etc/gitlab/gitlab-secrets.json /mnt/nas/
```

Without `gitlab-secrets.json`, GitLab cannot read the encrypted data in a restored database.

### Restore

The server must have the same GitLab version as the backup. Put `gitlab-secrets.json` back first, then run `sudo gitlab-ctl reconfigure`.

The name of a backup file is `<id>_gitlab_backup.tar`.

> [!warning]
> The restore replaces the database of the server.

1. Put the file in the backup folder. Skip the copy if it is there.
   ```bash
   sudo cp <id>_gitlab_backup.tar /var/opt/gitlab/backups/
   sudo chown git:git /var/opt/gitlab/backups/<id>_gitlab_backup.tar
   ```
2. Stop the processes that use the database:
   ```bash
   sudo gitlab-ctl stop puma
   sudo gitlab-ctl stop sidekiq
   ```
3. Restore. Use the name without `_gitlab_backup.tar`. Answer `yes` to the questions. Lines such as `ERROR:  must be owner of extension pg_trgm` are normal.
   ```bash
   sudo gitlab-backup restore BACKUP=<id>
   ```
4. Update the statistics of the database:
   ```bash
   sudo gitlab-psql -c "SET statement_timeout = 0" -c "ANALYZE VERBOSE"
   ```
5. Apply the settings and start GitLab:
   ```bash
   sudo gitlab-ctl reconfigure
   sudo gitlab-ctl start
   ```
6. Check the result:
   ```bash
   sudo gitlab-rake gitlab:check SANITIZE=true
   sudo gitlab-rake gitlab:doctor:secrets
   ```

With Docker, then run `sudo docker restart gitlab`.

## Troubleshooting

These two problems are for the Ubuntu package.

### The Reconfigure Waits at logrotate

`reconfigure` stops at `ruby_block[wait for logrotate service socket] action run`. Open a second terminal and restart the GitLab service manager:
```bash
sudo systemctl restart gitlab-runsvdir
```

### Signature Error in apt update

`apt update` shows `An error occurred during the signature verification`. Get the current key of the GitLab package source.

1. Download the key:
   ```bash
   sudo mkdir -p /etc/apt/keyrings
   sudo curl --fail --silent --show-error --output /etc/apt/keyrings/gitlab-keyring.asc --url "https://packages.gitlab.com/gpgkey/gpg.key"
   ```
2. Make the package source use this key:
   ```bash
   sudo sed -i 's|signed-by=[^]]*|signed-by=/etc/apt/keyrings/gitlab-keyring.asc|' /etc/apt/sources.list.d/gitlab_gitlab-ce.list
   ```
3. Check the file. Each `deb` line must contain `[signed-by=/etc/apt/keyrings/gitlab-keyring.asc]`.
   ```bash
   cat /etc/apt/sources.list.d/gitlab_gitlab-ce.list
   ```
   If a line has no `signed-by`, add the part in brackets after `deb` or `deb-src`.
4. Update the package lists:
   ```bash
   sudo apt update
   ```

## Next

[[Guide/GitLab/GitLab Runner|Add a runner]] to run CI/CD jobs.
