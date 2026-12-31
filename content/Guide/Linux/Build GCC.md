---
title: Build GCC
---
These steps are for a system with `dnf`, for example Fedora.

## Build
1. Download the GCC [source](https://gcc.gnu.org/).
2. Extract the source:
   ```bash
   tar -xvf gcc-x.y.z.tar.gz
   cd gcc-x.y.z
   ```
3. Install the dependencies:
   ```bash
   sudo dnf builddep gcc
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
1. Rename the existing binary:
   ```bash
   sudo mv /usr/bin/gcc /usr/bin/gcc.original
   ```
2. Configure `alternatives`:
   ```bash
   sudo alternatives --install /usr/bin/gcc gcc /usr/bin/gcc.original 60
   sudo alternatives --install /usr/bin/gcc gcc /opt/gcc-x.y.z/bin/gcc 50
   sudo alternatives --config gcc
   ```
