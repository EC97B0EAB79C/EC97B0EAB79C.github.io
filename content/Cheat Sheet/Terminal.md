---
title: Terminal Cheat Sheet
tags:
  - CheatSheet
---
## Hash Check

**Get the SHA-256 hash on Linux**
```bash
sha256sum filename
```

**Get the SHA-256 hash on Windows**
```bash
CertUtil -hashfile filename SHA256
```

**Get the MD5 hash on Linux**
```bash
md5sum filename
```

**Get the MD5 hash on Windows**
```bash
certutil -hashfile filename MD5
```

## grep

**Match one of two patterns (OR)**
```bash
grep 'pattern1\|pattern2' file.txt
grep -E 'pattern1|pattern2' file.txt
grep -e pattern1 -e pattern2 file.txt
```

**Match `pattern1` and then `pattern2` (AND)**
```bash
grep -E 'pattern1.*pattern2' file.txt
```

**Match both patterns in any order (AND)**
```bash
grep -E 'pattern1.*pattern2|pattern2.*pattern1' file.txt
```

**Show the lines without a pattern (NOT)**
```bash
grep -v 'pattern1' file.txt
```

## Vim

**Replace a word in the current line**
```vim
:s/foo/bar/g
```

**Replace a word in lines 6 to 10**
```vim
:6,10s/foo/bar/g
```

**Replace a word in the full file**
```vim
:%s/foo/bar/g
```

**Show the line numbers**
```vim
:set number
```

**Hide the line numbers**
```vim
:set nonumber
```

**Show relative line numbers**
```vim
:set relativenumber
```

**Keep the line numbers on: add these lines to `~/.vimrc`**
```vim
set number
set relativenumber
```
