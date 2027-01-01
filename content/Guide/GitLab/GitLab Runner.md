---
title: GitLab Runner
---
A runner is a program that runs the CI/CD jobs of GitLab. These steps are for Arch Linux, CachyOS, and Ubuntu, with GitLab Runner 19.7. The runner can be on the computer of the [[Guide/GitLab/GitLab Server|GitLab server]] or on a different computer.

## Install

These steps use the `docker` executor: each job runs in a new container. So the computer also needs Docker.

### Arch and CachyOS

```bash
sudo pacman -S gitlab-runner docker
sudo systemctl enable --now docker gitlab-runner
```

### Ubuntu

1. Install [Docker Engine](https://docs.docker.com/engine/install/ubuntu/).
2. Add the package source of the runner:
   ```bash
   curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
   ```
3. Install the runner:
   ```bash
   sudo apt install gitlab-runner
   ```

## Create the Runner in GitLab

1. In your project, open **Settings > CI/CD > Runners**.
2. Select **Create project runner**.
3. Select **Run untagged jobs**. The jobs in the pipeline guide have no tags.
4. Create the runner and copy its token. The token starts with `glrt-`.

A runner for all projects is in **Admin > CI/CD > Runners**.

## Register

Use your server address and your token:
```bash
sudo gitlab-runner register --non-interactive --url "https://gitlab.example.com" --token "glrt-..." --executor "docker" --docker-image "debian:stable"
```

The output ends with `Runner registered successfully`. In GitLab, the runner is now online.

Tags and **Run untagged jobs** are settings in GitLab, not options of this command. The old registration tokens are deprecated. Do not use them.

To check the connection later, run:
```bash
sudo gitlab-runner verify
```

## Settings of the Runner

The settings are in `/etc/gitlab-runner/config.toml`. The command `register` writes this file. These are the lines that you change most:

```toml
concurrent = 2

[[runners]]
  [runners.docker]
    image = "debian:stable"
    pull_policy = "if-not-present"
    volumes = ["/cache", "/srv/shared:/shared:ro"]
```

Keep the other lines of your file.

| Setting       | Use                                                          |
|:------------- |:------------------------------------------------------------ |
| `concurrent`  | The number of jobs that can run at the same time.            |
| `image`       | The image for a job that names no image.                     |
| `pull_policy` | When the runner downloads the image of a job. See below.     |
| `volumes`     | Folders for each job. The form is `host:container`.          |

| `pull_policy`    | What the runner does                                      |
|:---------------- |:--------------------------------------------------------- |
| `always`         | Downloads the image for each job. This is the default.    |
| `if-not-present` | Downloads the image only if the computer does not have it. |
| `never`          | Uses only images that are on the computer.                |

With `if-not-present` and `never`, a job can use a private image that a different project downloaded. Use them only on a runner for projects that you trust.

Restart the runner after a change:
```bash
sudo systemctl restart gitlab-runner
```

## Test a Pipeline File

The command `gitlab-runner exec` does not exist in current versions. Use these instead:

- To check the syntax, open **Build > Pipeline editor > Validate** in your project, then select **Lint CI/CD sample**.
- To run the jobs, push to a branch.

## Next

[[Guide/GitLab/GitLab CI Pipeline|Write your first pipeline]].
