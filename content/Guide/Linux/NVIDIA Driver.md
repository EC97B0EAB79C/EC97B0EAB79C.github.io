---
title: NVIDIA Driver
---
## Install
### Arch
#### 1. Enable Multilib

1. Edit `/etc/pacman.conf`:
	```
	[multilib]
	Include = /etc/pacman.d/mirrorlist
	```
2. Run:
	```bash
	sudo pacman -Sy
	```

#### 2. Install Drivers
```bash
sudo pacman -S nvidia-open-dkms nvidia-utils
```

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

### Ubuntu
#### 1. List the Drivers

For a desktop:
```bash
sudo ubuntu-drivers list
```

For a server:
```bash
sudo ubuntu-drivers list --gpgpu
```

#### 2. Install the Open DKMS Driver

DKMS builds the open kernel modules, so it needs the kernel headers. The open modules need a Turing GPU (GTX 16, RTX 20) or newer.

For a desktop:
```bash
sudo apt install linux-headers-$(uname -r) nvidia-dkms-<version>-open nvidia-driver-<version>-open
```

For a server:
```bash
sudo apt install linux-headers-$(uname -r) nvidia-dkms-<version>-server-open nvidia-driver-<version>-server-open
```

## CUDA Toolkit

These steps are for Ubuntu.

1. Choose your system on the [CUDA download page](https://developer.nvidia.com/cuda-downloads), and run the commands of that page.
2. Add these lines to `~/.bashrc`:
	```bash
	export PATH="/usr/local/cuda-<version>/bin:$PATH"
	export LD_LIBRARY_PATH="/usr/local/cuda-<version>/lib64:$LD_LIBRARY_PATH"
	```
