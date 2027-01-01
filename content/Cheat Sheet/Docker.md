---
title: Docker Cheat Sheet
tags:
  - CheatSheet
---
## Install

**Install Docker**
```bash
sudo pacman -S docker docker-buildx
```

**Start the service now and at each start of the system**
```bash
sudo systemctl enable --now docker
```

**Use Docker without `sudo`**
```bash
sudo usermod -aG docker username
```

Log out and log in again. Warning: a user in the group `docker` has the same rights as root.

## Images

**Build an image from a Dockerfile**
```bash
docker build .
```

**Add a tag**
```bash
docker tag example-image:1.1.0 example-image:1.1.0-example
```

**Remove a tag**
```bash
docker rmi example-image:1.1.0
```

Options of `docker build`:

| Option             | Parameter    | Description                            |
|:------------------ |:------------ |:-------------------------------------- |
| `-t`               | `image_name` | Tag the image as `image_name`          |
| `--progress=plain` |              | Disable the interactive progress bars  |

## Save and Load

**Save an image to a file**
```bash
docker save -o myimage.tar myimage:tag
```

**Load an image from a file**
```bash
docker load -i myimage.tar
```

## Run

**Start a container**
```bash
docker run image_name
```

| Option                | Parameter                    | Description                          |
|:--------------------- |:---------------------------- |:------------------------------------ |
| `-i`, `--interactive` |                              | Keep the input open                  |
| `-t`, `--tty`         |                              | Give a terminal                      |
| `-it`                 |                              | Both `-i` and `-t`                   |
| `-v`, `--volume`      | `/host/path:/container/path` | Create a bind mount                  |
| `-e`                  | `env=variable`               | Set an environment variable          |
| `-d`                  |                              | Run the container in the background  |
| `--rm`                |                              | Remove the container when it exits   |
| `-m`                  | `512m`, `2g`                 | Maximum amount of memory             |

## Prune

**Remove unused images without a tag**
```bash
docker image prune -f
```

**Remove the build cache**
```bash
docker buildx prune
```

## Tips

### Pass Parameters to a Python Entry Point Script

Dockerfile:
```Dockerfile
ENTRYPOINT [ "python3", "./converter.py" ]
CMD []
```

**Run with parameters**
```bash
docker run image_name --flag --parameter test
```

### Use ADB in a Container

Warning: `--privileged` gives the container full access to the host.

1. Add the current user to the Docker image. The groups `plugdev` and `sudo` are for a Debian or Ubuntu image:
   ```Dockerfile
   ARG HOST_UID
   ARG HOST_GID

   RUN groupadd -g ${HOST_GID} hostuser && \
     useradd -u ${HOST_UID} -g ${HOST_GID} -m hostuser && \
     usermod -aG plugdev hostuser && \
     usermod -aG sudo hostuser

   USER hostuser
   ```
2. Build the image:
   ```bash
   docker build --build-arg HOST_UID=$(id -u) --build-arg HOST_GID=$(id -g) ...
   ```
3. Run the container:
   ```bash
   docker run --user "$(id -u):$(id -g)" \
     -v /dev/bus/usb:/dev/bus/usb --privileged \
     ...
   ```
