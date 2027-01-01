---
title: fish Cheat Sheet
tags:
  - CheatSheet
---
This page is for people who know bash, and it was tested with fish 4.10. To install fish, see [[Guide/Linux/Fish|the install guide]].

## Main Differences

- `x=1` is an error. `FOO=1 command` works.
- Each variable is a list. fish does not split a value at spaces, so `$x` needs no quotes.
- `(command)` and `$(command)` split the output at new lines only.
- Lists start at 1.
- A wildcard without a match is an error.
- Blocks end with `end`. There is no `then`, `do`, `fi`, or `done`.
- These do not work: `[[ ]]`, backticks, `${x}`, `$((1+1))`, here documents, `$?`, `$@`, and `unset`.
- These work: `$(command)`, `&&`, `||`, `!`, `[ ]`, `2>&1`, `&>`, and `export X=1`.
- fish does not read `~/.bashrc`.

## Variables

| Task                    | bash                  | fish                             |
|:----------------------- |:--------------------- |:-------------------------------- |
| Set                     | `x=1`                 | `set x 1`                        |
| Local to a block        | `local x=1`           | `set -l x 1`                     |
| Export                  | `export x=1`          | `set -gx x 1`                    |
| Remove                  | `unset x`             | `set -e x`                       |
| Append to a list        | `a+=(c)`              | `set -a a c`                     |
| Set a default value     | `: "${x=default}"`    | `set -q x; or set x default`     |
| Check if set            | `[[ -v x ]]`          | `set -q x`                       |
| Value next to text      | `echo "${x}text"`     | `echo {$x}text`                  |

`set -U x 1` sets a universal variable: all sessions see it, and it stays after a restart.

## Special Variables

| bash          | fish                  | Value                            |
|:------------- |:--------------------- |:-------------------------------- |
| `$?`          | `$status`             | Exit status of the last command  |
| `$PIPESTATUS` | `$pipestatus`         | Exit status of each pipe part    |
| `$!`          | `$last_pid`           | PID of the last background job   |
| `$$`          | `$fish_pid`           | PID of the shell                 |
| `$@`          | `$argv`               | All arguments                    |
| `$1`          | `$argv[1]`            | First argument                   |
| `$#`          | `(count $argv)`       | Number of arguments              |
| `$0`          | `(status filename)`   | Path of the script               |

## Lists

```fish
set fruits apple banana cherry
echo $fruits[1]       # first: apple
echo $fruits[-1]      # last: cherry
echo $fruits[2..3]    # range: banana cherry
count $fruits         # 3
echo "$fruits"        # one string: apple banana cherry
for fruit in $fruits
    echo $fruit
end
```

## Text and Numbers

| bash                  | fish                                |
|:--------------------- |:----------------------------------- |
| `$((7 / 2))`          | `(math -s0 7 / 2)`                  |
| `${#x}`               | `(string length -- $x)`             |
| `${x%.txt}`           | `(string replace -r '\.txt$' '' $x)` |
| `${x/a/b}`            | `(string replace a b $x)`           |
| `${x//a/b}`           | `(string replace -a a b $x)`        |
| `${x:0:3}`            | `(string sub -l 3 $x)`              |
| `[[ $x == a* ]]`      | `string match -q 'a*' $x`           |
| `[[ $x =~ ^a.c$ ]]`   | `string match -qr '^a.c$' $x`       |
| `{1..5}`              | `(seq 5)`                           |
| `{a,b}.txt`           | `{a,b}.txt`                         |

- `math 7 / 2` gives 3.5. Use `-s0` to get 3.
- Quote `*` in `math`: `math '3 * 4'`.
- `path change-extension '' $x` removes the extension, for any extension.

## Control Flow

**If**
```fish
set x 2
if test $x -eq 1
    echo one
else if test $x -eq 2
    echo two
else
    echo many
end
```

**For**
```fish
for i in (seq 3)
    echo $i
end
```

**While**
```fish
set n 3
while test $n -gt 0
    echo $n
    set n (math $n - 1)
end
```

**Switch** (bash: `case`)
```fish
set file notes.md
switch $file
    case '*.txt' '*.md'
        echo text
    case '*'
        echo other
end
```

**Function with arguments**

bash:
```bash
greet() {
    echo "Hello $1, you gave $# arguments"
}
greet Ann Bob
```

fish:
```fish
function greet
    echo "Hello $argv[1], you gave "(count $argv)" arguments"
end
greet Ann Bob
```

## Commands and Redirection

| Task                   | bash                  | fish                              |
|:---------------------- |:--------------------- |:--------------------------------- |
| Command substitution   | `x=$(date)`           | `set x (date)`                    |
| Process substitution   | `cat <(date)`         | `cat (date \| psub)`              |
| Here document          | `cat <<EOF`           | `printf '%s\n' one two \| cat`    |
| Separate process       | `(cd /tmp; ls)`       | `fish -c 'cd /tmp; ls'`           |
| Group of commands      | `{ date; ls; }`       | `begin; date; ls; end`            |
| Ask for input          | `read -p "Name: " n`  | `read -P "Name: " n`              |
| Trace commands         | `set -x`              | `set fish_trace 1`                |
| Read a file of commands | `source file`        | `source file`                     |
| Stop on an error       | `set -e`              | `command; or exit`                |

- `begin` does not isolate. A `cd` or a variable change stays after `end`.
- A quoted text can have more than one line. You can use it in place of a here document:
  ```fish
  echo 'line 1
  line 2' | cat
  ```
- fish has no `set -e` mode. In fish, `set -e` removes a variable. Add `; or exit` or `|| exit` after each command that can fail.
- `source` reads fish code only.

## Prompt Keys

These keys help at the prompt. Many of them are new for a bash user.

| Key                  | Action                                            |
|:-------------------- |:------------------------------------------------- |
| `Right` or `Ctrl+F`  | Accept the suggestion (the gray text)             |
| `Alt+Right`          | Accept one word of the suggestion                 |
| `Tab`                | Complete, and show the choices                    |
| `Ctrl+R`             | Search the history                                |
| `Alt+Up` or `Alt+.`  | Insert an argument from the history, last first   |
| `Alt+S`              | Put `sudo` in front of the command                |
| `Alt+E`              | Edit the command in your editor                   |
| `Alt+H`              | Show the manual page of the command               |
| `Alt+L`              | List the folder under the cursor                  |
| `Ctrl+Z`             | Undo the last edit of the command line            |

## Settings

Put your settings in `~/.config/fish/config.fish`. Put settings that only you need at the keyboard, such as abbreviations, in this block:

```fish
if status is-interactive
    abbr -a gs git status
end
```

**Add a folder to `PATH`** (run it one time, the folder must exist)
```fish
fish_add_path ~/.local/bin
```

**Abbreviation or alias**
```fish
abbr -a gs git status
alias ll 'ls -l'
```

An abbreviation changes to the full command on the line before it runs, but an alias is a function with a short name.

**Save a function for all sessions**
```fish
function hi
    echo hi
end
funcsave hi
```

**Change the settings in a web browser**
```fish
fish_config
```

**Use `!!` as in bash** (put these lines in `config.fish`)
```fish
function last_history_item; echo $history[1]; end
abbr -a !! --position anywhere --function last_history_item
```

## Run bash Code

**Run a bash script or a bash command**
```fish
bash script.sh
bash -c 'for i in 1 2 3; do echo $i; done'
```

A script with `#!/bin/bash` in its first line runs as before.

`source` cannot read bash code such as `x=1`. **Load the variables of a bash script, and start fish with them**
```fish
bash -c 'source ./env.sh; exec fish'
```

This starts a new fish in the current one. The script must export the variables.
