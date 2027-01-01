---
title: Merge Fonts with FontForge
---
## Install

```bash
sudo pacman -S fontforge
```

## Merge Two Fonts

```python
import fontforge

font = fontforge.open("NotoSans-Regular.ttf")

# Merge the emoji font into the base font
font.mergeFonts("NotoEmoji-Regular.ttf")

font.fontname = "NotoSansWithEmoji-Regular"
font.familyname = "Noto Sans With Emoji"
font.fullname = "Noto Sans With Emoji Regular"
font.weight = "Regular"

font.generate("NotoSansWithEmoji-Regular.ttf")
font.close()
```

## Merge Fonts with Different Sizes

```python
import fontforge
import psMat

base_font = fontforge.open("NotoSans-Regular.ttf")
emoji_font = fontforge.open("NotoEmoji-Regular.ttf")

# UPM (units per em) is the size of the em square of a font
upm_base = base_font.em
upm_emoji = emoji_font.em

print(f"Base font UPM: {upm_base}")
print(f"Emoji font UPM: {upm_emoji}")

# Scale all emoji glyphs to the UPM of the base font
if upm_base != upm_emoji:
    scale_factor = float(upm_base) / float(upm_emoji)
    scale_matrix = psMat.scale(scale_factor)
    emoji_font.selection.all()
    emoji_font.transform(scale_matrix)

base_font.mergeFonts(emoji_font)

base_font.fontname = "NotoSansWithEmoji-Regular"
base_font.familyname = "Noto Sans With Emoji"
base_font.fullname = "Noto Sans With Emoji Regular"
base_font.weight = "Regular"

base_font.generate("NotoSansWithEmoji-Regular.ttf")
base_font.close()
emoji_font.close()
```

## Run a Script

```bash
fontforge -script your_script_name.py
```
