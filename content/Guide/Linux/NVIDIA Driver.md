---
title: NVIDIA Driver
---
## Install
### Arch and CachyOS
#### 1. Enable Multilib

1. Edit `/etc/pacman.conf`:
	```
	[multilib]
	Include = /etc/pacman.d/mirrorlist
	```
2. Run:
	```bash
	sudo pacman -Syu
	```

#### 2. Install Drivers
DKMS builds the open kernel modules, so it needs the headers of your kernel. The open modules need a Turing GPU (GTX 16, RTX 20) or newer.

On Arch:
```bash
sudo pacman -S linux-headers nvidia-open-dkms nvidia-utils
```

On CachyOS:
```bash
sudo pacman -S linux-cachyos-headers nvidia-open-dkms nvidia-utils
```

On CachyOS, `pacman` can ask to remove `linux-cachyos-nvidia-open`. These are ready-made modules that conflict with the DKMS package. Answer yes.

#### 3. Enable DRM Modesetting

> KDE needs this step.

1. Edit `/etc/default/grub`:
	```
	GRUB_CMDLINE_LINUX_DEFAULT="... cryptdevice=... nvidia_drm.modeset=1"
	```

2. Update the GRUB configuration:
	```bash
	sudo grub-mkconfig -o /boot/grub/grub.cfg
	```

#### 4. Load the Modules Early

1. Edit `/etc/mkinitcpio.conf`:
	```
	MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)
	```

2. Regenerate the initramfs:
	```bash
	sudo mkinitcpio -P
	```

#### 5. Enable ASUS Hybrid Services

> Note: This step is for [[Guide/Linux/Arch/ASUS-Linux|ASUS-Linux]].

```
sudo systemctl enable --now supergfxd
```

## CUDA Toolkit

1. Install the toolkit:
   ```bash
   sudo pacman -S cuda
   ```
2. Log out and log in again. The package adds `/opt/cuda/bin` to `PATH`.
3. Check the version:
   ```bash
   nvcc --version
   ```
