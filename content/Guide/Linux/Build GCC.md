---
title: Build GCC
---
These steps are for Arch Linux and CachyOS.

## Build
1. Download the GCC [source](https://gcc.gnu.org/).
2. Extract the source:
   ```bash
   tar -xvf gcc-x.y.z.tar.gz
   cd gcc-x.y.z
   ```
3. Install the dependencies:
   ```bash
   sudo pacman -S --needed base-devel gmp mpfr libmpc libisl zstd
   ```
4. Configure:
   ```bash
   ./configure --prefix=/opt/gcc-x.y.z --enable-languages=c,c++ --disable-multilib
   ```
5. Make and install:
   ```bash
   make -j$(nproc)
   sudo make install
   ```

## Choose the Default GCC
Do not rename `/usr/bin/gcc`. It belongs to the package `gcc`, and an update puts it back. Put the new GCC first in `PATH`.

1. Add the folder to `PATH`.
   - In bash, add this line to `~/.bashrc`:
     ```bash
     export PATH="/opt/gcc-x.y.z/bin:$PATH"
     ```
   - In fish, run this command one time:
     ```bash
     fish_add_path /opt/gcc-x.y.z/bin
     ```
2. Open a new terminal, and check the version:
   ```bash
   gcc --version
   ```
