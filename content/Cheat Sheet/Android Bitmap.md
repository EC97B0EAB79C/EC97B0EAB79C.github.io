---
title: Android Bitmap Cheat Sheet
tags:
  - CheatSheet
---
## Rotate

**Rotate a bitmap by 90 degrees**
```kotlin
val matrix = Matrix()
matrix.postRotate(90F)

val rotatedBitmap = Bitmap.createBitmap(bitmap, 0, 0, width, height, matrix, true)
```

## Crop

**Crop a bitmap**
```kotlin
val croppedBitmap =
    Bitmap.createBitmap(bitmap, x, y, width, height)
```

## Resize

**Resize a bitmap**
```kotlin
val resizedBitmap = Bitmap.createScaledBitmap(bitmap, width, height, true)
```
