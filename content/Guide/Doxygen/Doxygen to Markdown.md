---
title: Doxygen to Markdown
---
Doxygen reads the comments in your code and writes XML. A second tool converts the XML to Markdown. These steps are for Arch Linux and CachyOS, with Doxygen 1.18.0.

## Install

1. Install Doxygen:
   ```bash
   sudo pacman -S doxygen unzip
   ```
2. Install `doxybook2` from its last release:
   ```bash
   curl -LO https://github.com/matusnovak/doxybook2/releases/download/v1.5.0/doxybook2-linux-amd64-v1.5.0.zip
   unzip doxybook2-linux-amd64-v1.5.0.zip -d doxybook2
   sudo install -m 755 doxybook2/bin/doxybook2 /usr/local/bin/
   ```

`doxybook2` gets no more updates: its repository is archived, and version 1.5.0 is from 2022.

## Comment the Code

Create `src/add.h`:
```c
/** \file
 * \brief Functions to add numbers.
 */

/**
 * \brief Add two numbers.
 *
 * The result must fit in an `int`.
 *
 * \param[in] first The first number.
 * \param[in] second The second number.
 * \return The sum.
 */
int add(int first, int second);
```

## Settings

1. In the folder of your project, create the file `Doxyfile`:
   ```bash
   doxygen -g
   ```
2. Change these lines in `Doxyfile`:
   ```ini
   INPUT            = src
   RECURSIVE        = YES
   GENERATE_XML     = YES
   OUTPUT_DIRECTORY = docs
   ```

| Setting            | Use                                           |
|:------------------ |:--------------------------------------------- |
| `INPUT`            | The folders and files with your code.         |
| `RECURSIVE`        | Also read the folders in these folders.       |
| `GENERATE_XML`     | Write XML. The converters read it.            |
| `OUTPUT_DIRECTORY` | The folder for the output. XML is in `docs/xml`. |

## Run Doxygen

```bash
doxygen
```

## Convert with doxybook2

`doxybook2` needs an output folder that exists.

```bash
mkdir -p docs/markdown
doxybook2 --input docs/xml --output docs/markdown
```

The page for `src/add.h` is `docs/markdown/Files/add_8h.md`.

## Or Convert with moxygen

[moxygen](https://github.com/sourcey/moxygen) is a different converter that still gets updates. It writes one Markdown file.

1. Install Node.js and npm:
   ```bash
   sudo pacman -S nodejs npm
   ```
2. Convert the XML. The first time, `npx` downloads moxygen. If it asks, answer `y`.
   ```bash
   npx moxygen --output docs/api.md docs/xml
   ```
