---
title: Increase the Swap Size of a Steam Deck
---
1. Set a password for the current user. `sudo` needs it.
   ```bash
   passwd
   ```
2. Make the file system writable:
   ```bash
   sudo steamos-readonly disable
   ```
3. Stop the swap:
   ```bash
   sudo swapoff -a
   ```
4. Write a new, larger swap file.

   Warning: `dd` overwrites the file in `of=`, so check the path first.
   ```bash
   sudo dd if=/dev/zero of=/home/swapfile bs=1G count=16
   ```
5. Format the file as swap:
   ```bash
   sudo mkswap /home/swapfile
   ```
6. Start the swap:
   ```bash
   sudo swapon /home/swapfile
   ```
7. Make the file system read-only again:
   ```bash
   sudo steamos-readonly enable
   ```
