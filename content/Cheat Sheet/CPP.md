---
title: C++ Cheat Sheet
tags:
  - CheatSheet
---
## Console Output

**Include the headers**
```cpp
#include <iomanip>
#include <iostream>
#include <string>
```

**Define the text colors**
```cpp
const std::string COLOR_RED = "\033[1;31m";
const std::string COLOR_GREEN = "\033[1;32m";
const std::string COLOR_RESET = "\033[0m";
```

**Print colored text**
```cpp
std::cout << COLOR_GREEN << "Green Text" << COLOR_RESET << std::endl;
std::cout << COLOR_RED << "Red Text" << COLOR_RESET << std::endl;
```

**Define a format for a 64-bit hex value**
```cpp
#define STDOUT_64HEX std::hex << std::uppercase << std::setw(16) << std::setfill('0')
```

**Print a 64-bit hex value**
```cpp
std::cout << STDOUT_64HEX << value << std::dec << std::endl;
```

## std::vector

**Include the header**
```cpp
#include <vector>
```

**Create a vector**
```cpp
std::vector<val_type> vec;
```

**Insert a value**
```cpp
vec.push_back(val);
vec.insert(vec.begin() + pos, val);
```

**Remove one value or a range**
```cpp
vec.erase(vec.begin() + pos);
vec.erase(vec.begin() + start, vec.begin() + end);
```

**Remove the last value**
```cpp
vec.pop_back();
```

**Remove all values**
```cpp
vec.clear();
```

## std::unordered_map

**Include the header**
```cpp
#include <unordered_map>
```

**Create a map**
```cpp
std::unordered_map<key_type, val_type> map;
```

**Insert a value**
```cpp
map[key] = val;
map.insert({key, val});
```

**Get a value with `[]`**
```cpp
val_type val = map[key];
```

**Get a value with `at`**
```cpp
val_type val = map.at(key);
```

**Remove a key**
```cpp
map.erase(key);
```

**Search for a key (C++20)**
```cpp
map.contains(key);
```

## std::priority_queue

By default, `std::priority_queue` is a max-heap. The largest element is always at the top.

**Include the headers**
```cpp
#include <functional>
#include <queue>
#include <vector>
```

**Create a max-heap (largest element first)**
```cpp
std::priority_queue<int> max_pq;
```

**Create a min-heap (smallest element first)**
```cpp
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;
```

**Fill a queue with existing data**
```cpp
std::vector<int> data = {5, 2, 8, 3};
std::priority_queue<int> pq(data.begin(), data.end()); // {8, 5, 3, 2}
```

## CLI11

**Include the headers**
```cpp
#include <string>
#include <vector>

#include "include/CLI11.hpp"
```

**Create the app**
```cpp
CLI::App app{"App description"};
// Add following options/flags
```

**Add a string option**
```cpp
std::string arg1;
app.add_option("--arg1", arg1, "String argument");
```

**Add an option with multiple strings**
```cpp
std::vector<std::string> arg2;
app.add_option("--arg2", arg2, "Multiple string argument");
```

**Add number options**
```cpp
int arg3;
float arg4;

app.add_option("--arg3", arg3, "Int argument");
app.add_option("--arg4", arg4, "Float argument");
```

**Add a flag**
```cpp
bool flag = false;

app.add_flag("--flag", flag, "Flag");
```

**Make an option required**
```cpp
app.add_option("--arg1", arg1, "String argument")
    ->required();
```

**Check the value of an option**
```cpp
app.add_option("--arg3", arg3, "Int argument")
    ->check(CLI::NonNegativeNumber);
```

**Set a default value**
```cpp
app.add_option("--arg4", arg4, "Float argument")
    ->default_val("0.0");
```

**Read the arguments after you add the options**
```cpp
CLI11_PARSE(app, argc, argv);
```
