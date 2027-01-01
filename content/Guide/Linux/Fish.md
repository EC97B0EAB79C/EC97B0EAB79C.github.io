---
title: Use fish in Place of bash
---
These steps are for Arch Linux, CachyOS, and Ubuntu. To learn the syntax, see [[Cheat Sheet/Fish|fish Cheat Sheet]].

## Install

### Arch and CachyOS

1. Install fish:
   ```bash
   sudo pacman -S fish
   ```
2. On CachyOS, you can also install the CachyOS settings for fish (optional):
   ```bash
   sudo pacman -S cachyos-fish-config
   ```

### Ubuntu

The fish package of Ubuntu can be old: Ubuntu 24.04 has fish 3.7. The PPA of the fish project has the current 4.x version.

1. Add the PPA:
   ```bash
   sudo add-apt-repository ppa:fish-shell/release-4
   ```
   If this command is missing, install it first with `sudo apt install software-properties-common`.
2. Install fish:
   ```bash
   sudo apt update
   sudo apt install fish
   ```
3. Check the version:
   ```bash
   fish --version
   ```

### Try fish

1. Start fish:
   ```bash
   fish
   ```
2. Go back to your shell:
   ```fish
   exit
   ```

## Make fish the Login Shell

1. Make sure that `/usr/bin/fish` is in `/etc/shells`:
   ```bash
   grep fish /etc/shells
   ```
2. Change your login shell:
   ```bash
   chsh -s /usr/bin/fish
   ```
3. Log out and log in again.
4. Check the shell:
   ```bash
   echo $SHELL
   ```

A fish login does not read `/etc/profile`, `~/.bash_profile`, or `~/.bashrc`. [[#Move Your Settings|Move your settings]] to fish.

SDDM and Plasma Login are different: they read `/etc/profile` and `~/.profile` before they start fish. A text login and SSH do not.

## Or Keep bash as the Login Shell

Use this way if you want bash to read the profile files first. Use this way or the login shell, not both.

Add these lines at the end of `~/.bashrc`:

```bash
if [[ $- == *i* && -z $BASH_EXECUTION_STRING && $(ps -o comm= -p $PPID) != fish ]]; then
  exec fish
fi
```

- `$- == *i*`: only an interactive bash starts fish.
- `-z $BASH_EXECUTION_STRING`: `bash -c` runs its command and does not start fish.
- `!= fish`: when you type `bash` in fish, you stay in bash.

fish gets the variables that bash exported.

## Move Your Settings

Move your settings from `~/.bashrc` to `~/.config/fish/config.fish`.

| Setting    | `~/.bashrc`                        | fish                                                      |
|:---------- |:---------------------------------- |:--------------------------------------------------------- |
| Variable   | `export EDITOR=vim`                | `set -gx EDITOR vim`                                      |
| `PATH`     | `export PATH="$HOME/bin:$PATH"`    | `fish_add_path ~/bin` (run it one time in the terminal)   |
| Alias      | `alias ll='ls -l'`                 | `alias ll 'ls -l'`                                        |
| Prompt     | `PS1='\w> '`                       | `fish_config prompt`, or the function `fish_prompt`       |
| Function   | `mkcd() { mkdir -p "$1"; cd "$1"; }` | `function mkcd; mkdir -p $argv[1]; cd $argv[1]; end`    |

**Choose a ready prompt** (`fish_config prompt` shows the names)
```fish
fish_config prompt choose arrow
fish_config prompt save    # answer y
```

**Write your own prompt** (put it in `config.fish`)
```fish
function fish_prompt
    echo (prompt_pwd)'> '
end
```

## Keep bash

Do not remove the package `bash`. The system and many scripts need it. Scripts with `#!/bin/bash` run as before.

## Go Back

Make bash the login shell again:
```bash
chsh -s /bin/bash
```

If a broken `config.fish` stops the terminal, start fish without your settings:
```bash
fish --no-config
```
