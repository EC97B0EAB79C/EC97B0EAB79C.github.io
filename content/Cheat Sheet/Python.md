---
title: Python Cheat Sheet
tags:
  - CheatSheet
---
## argparse

**Create a parser and read the arguments**
```python
import argparse

parser = argparse.ArgumentParser(
    prog='prog_name',
    description='prog_description.'
    )

# Add arguments
# ...

args = parser.parse_args()
```

**Add a positional argument**
```python
parser.add_argument('arg_name')
```

**Add an optional argument with a value**
```python
parser.add_argument('-v', '--value')
```

**Add an optional argument with more settings**
```python
parser.add_argument('-v', '--value',
                    help='help_message',
                    nargs='+',
                    type=int,
                    default=[1],
                   )
```

`nargs` is the number of command-line arguments.

**Add a flag**
```python
parser.add_argument('-f', '--flag',
                    action='store_true')
```

## pytest

**Install pytest**
```bash
pip install pytest
```

Run this in a virtual environment. See [[Cheat Sheet/Python Package|Python Package]].

**Set up the project folders**
```
project/
    src/
        files.py
    tests/
        __init__.py
        test_*.py
        *_test.py
```

**Write a test case**
```python
import pytest

from src.files import *

def test_target_function():
    result = target_function()
    assert result == expected
```

**Run a test case with parameters**
```python
import pytest

from src.files import *

@pytest.mark.parametrize("input_value,expected", [
    (2, 4),
    (3, 6),
    (0, 0),
    (-1, -2)
])
def test_double(input_value, expected):
    assert double(input_value) == expected
```

**Create a fixture**
```python
import pytest

@pytest.fixture
def yaml_test_data():
    return [
        "---",
        "test_entry: 'The quick brown fox jumps over the lazy dog'",
        "---",
        "",
        "This is a test"
    ]
```

## Pillow

**Resize an image for an input shape of N, H, W, C**
```python
from PIL import Image

image = Image.open('input.jpg')
image_resized = image.resize((input_shape[2], input_shape[1]))
```

**Resize an image and pad it to a square**
```python
from PIL import Image

image = Image.open('input.jpg')

old_size = image.size
ratio = float(expected_size) / max(old_size)
new_size = tuple([int(x * ratio) for x in old_size])
new_im = image.resize(new_size, Image.LANCZOS)

new_im_padded = Image.new("RGB", (expected_size, expected_size), (255, 255, 255))
new_im_padded.paste(new_im, ((expected_size - new_size[0]) // 2, (expected_size - new_size[1]) // 2))
```

**Convert the image to a NumPy array in NHWC form**
```python
import numpy as np

input_data = np.array(image_resized, dtype=np.uint8)
input_data = np.expand_dims(input_data, axis=0)
```
