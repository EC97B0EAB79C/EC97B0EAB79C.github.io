---
title: Use a Native Library (JNI)
---
JNI lets Kotlin call C++ code. For more, see [Link Gradle to your native library](https://developer.android.com/studio/projects/gradle-external-native-builds).

## Add C++ to a Module

You need the NDK and CMake. In Android Studio, install both in **SDK Manager > SDK Tools**. To install them with the command line, see [[Guide/Android/Android SDK|Install the Android SDK]].

### With the Menu

1. Select the **Android** view in the **Project** panel.
2. Right-click the module and select **Add C++ to Module**.
3. Click **OK**.

### By Hand

Add this block to `app/build.gradle` or `app/build.gradle.kts`:
```kotlin
android {
    externalNativeBuild {
        cmake {
            path = file("src/main/cpp/CMakeLists.txt")
        }
    }
}
```

## First Function

1. Create `app/src/main/cpp/CMakeLists.txt`:
   ```cmake
   cmake_minimum_required(VERSION 3.22.1)
   project(sample LANGUAGES CXX)

   add_library(sample SHARED sample.cc)

   target_link_libraries(sample log)
   ```
2. Create `app/src/main/cpp/sample.cc`:
   ```cpp
   #include <jni.h>

   extern "C" JNIEXPORT jstring JNICALL
   Java_com_example_app_NativeSample_greet(JNIEnv *env, jobject thiz) {
       return env->NewStringUTF("Hello from C++");
   }
   ```
3. Create the Kotlin class `NativeSample`:
   ```kotlin
   package com.example.app

   class NativeSample {
       external fun greet(): String

       companion object {
           init {
               System.loadLibrary("sample")
           }
       }
   }
   ```
4. Call the function with `NativeSample().greet()`.

### Names of the C++ Functions

The C++ name is `Java_<package>_<class>_<function>`, with `_` in place of each `.`.

- An `_` in a package, class, or function name becomes `_1`. For example, `com.example.my_app` becomes `com_example_my_1app`.
- Declare `external fun` in the class, not in the `companion object`. A function in the companion object has `_00024Companion` after the class name in its C++ name.

## Pass Values

Add these functions to the class `NativeSample`:
```kotlin
external fun utf8Length(text: String): Int
external fun add(first: Int, second: Long): Long
external fun sum(bytes: ByteArray): Int
external fun invert(bytes: ByteArray)
external fun createBytes(): ByteArray
external fun createStats(): Stats
external fun createCounter(): Long
external fun increment(counter: Long): Int
external fun deleteCounter(counter: Long)
```

Create the class `Stats`:
```kotlin
package com.example.app

class Stats {
    var total: Long = 0
    var count: Int = 0
}
```

Add these includes at the top of `sample.cc`:
```cpp
#include <android/log.h>

#include <cstring>
```

Then add the functions below to `sample.cc`.

### Numbers

Numbers need no conversion. A C++ `long` has only 32 bits on 32-bit ABIs, so use `jlong` for a Kotlin `Long`.

```cpp
extern "C" JNIEXPORT jlong JNICALL
Java_com_example_app_NativeSample_add(JNIEnv *env, jobject thiz, jint first, jlong second) {
    return first + second;
}
```

### String

Release each string that you get with `GetStringUTFChars`. The result has a length in bytes, which can differ from `String.length`.

```cpp
extern "C" JNIEXPORT jint JNICALL
Java_com_example_app_NativeSample_utf8Length(JNIEnv *env, jobject thiz, jstring text) {
    const char *chars = env->GetStringUTFChars(text, nullptr);
    if (chars == nullptr) {
        return 0;  // Kotlin gets an OutOfMemoryError
    }
    const auto length = static_cast<jint>(std::strlen(chars));
    env->ReleaseStringUTFChars(text, chars);
    return length;
}
```

### Byte Array

Release each array that you get with `GetByteArrayElements`. The last argument of the release call is the mode:

| Mode        | Result                                         |
|:----------- |:---------------------------------------------- |
| `0`         | Copy the changes to the Kotlin array, and free |
| `JNI_ABORT` | Free, and do not copy the changes              |

C++ can get the array itself and not a copy. Thus, do not change the data if you use `JNI_ABORT`.

```cpp
extern "C" JNIEXPORT jint JNICALL
Java_com_example_app_NativeSample_sum(JNIEnv *env, jobject thiz, jbyteArray bytes) {
    const jsize length = env->GetArrayLength(bytes);
    jbyte *elements = env->GetByteArrayElements(bytes, nullptr);
    if (elements == nullptr) {
        return 0;
    }
    jint total = 0;
    for (jsize i = 0; i < length; ++i) {
        total += elements[i];  // jbyte is signed: -128 to 127
    }
    env->ReleaseByteArrayElements(bytes, elements, JNI_ABORT);
    return total;
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_app_NativeSample_invert(JNIEnv *env, jobject thiz, jbyteArray bytes) {
    const jsize length = env->GetArrayLength(bytes);
    jbyte *elements = env->GetByteArrayElements(bytes, nullptr);
    if (elements == nullptr) {
        return;
    }
    for (jsize i = 0; i < length; ++i) {
        elements[i] = static_cast<jbyte>(~elements[i]);
    }
    env->ReleaseByteArrayElements(bytes, elements, 0);
}
```

To return an array, create it and copy the data into it:
```cpp
extern "C" JNIEXPORT jbyteArray JNICALL
Java_com_example_app_NativeSample_createBytes(JNIEnv *env, jobject thiz) {
    const jbyte values[] = {1, 2, 3};
    jbyteArray bytes = env->NewByteArray(3);
    if (bytes == nullptr) {
        return nullptr;
    }
    env->SetByteArrayRegion(bytes, 0, 3, values);
    return bytes;
}
```

### Object

`J` is the type signature of `Long`, and `I` is the type signature of `Int`.

If the app uses R8, add `-keep class com.example.app.Stats { *; }` to the ProGuard rules. C++ finds the class and the fields by name.

```cpp
extern "C" JNIEXPORT jobject JNICALL
Java_com_example_app_NativeSample_createStats(JNIEnv *env, jobject thiz) {
    jclass statsClass = env->FindClass("com/example/app/Stats");
    jmethodID constructor = env->GetMethodID(statsClass, "<init>", "()V");
    jobject stats = env->NewObject(statsClass, constructor);
    jfieldID total = env->GetFieldID(statsClass, "total", "J");
    jfieldID count = env->GetFieldID(statsClass, "count", "I");
    env->SetLongField(stats, total, 5000000000LL);
    env->SetIntField(stats, count, 3);
    return stats;
}
```

### Pointer

Keep a C++ pointer in a Kotlin `Long`. Call `deleteCounter` one time, and do not use the value after that.

```cpp
struct Counter {
    jint value = 0;
};

extern "C" JNIEXPORT jlong JNICALL
Java_com_example_app_NativeSample_createCounter(JNIEnv *env, jobject thiz) {
    return reinterpret_cast<jlong>(new Counter());
}

extern "C" JNIEXPORT jint JNICALL
Java_com_example_app_NativeSample_increment(JNIEnv *env, jobject thiz, jlong counter) {
    return ++reinterpret_cast<Counter *>(counter)->value;
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_app_NativeSample_deleteCounter(JNIEnv *env, jobject thiz, jlong counter) {
    delete reinterpret_cast<Counter *>(counter);
}
```

## Log

Link the `log` library in `target_link_libraries`. Then write to Logcat from C++:
```cpp
#include <android/log.h>

#define LOG_TAG "JNI"

void logValue(jlong value) {
    __android_log_print(ANDROID_LOG_DEBUG, LOG_TAG, "value: %lld", static_cast<long long>(value));
}
```

The type in the format string must match the argument. `%d` is for `int`, and `%lld` is for `long long`.

## Use a Ready `.so` Library

You need one `.so` file for each ABI. The folder depends on the code that uses the library.

### Your C++ Code Calls It

Do not put this library in `jniLibs`. Gradle packs an `IMPORTED` library of CMake itself. A second copy in `jniLibs` can stop the build with `2 files found with path`.

1. Copy the files to `app/src/main/cpp/libs/<abi>/libsample_service.so`.
2. Copy the header files to `app/src/main/cpp/include/`.
3. Add these lines to `CMakeLists.txt`, after `add_library(sample ...)`:
   ```cmake
   add_library(sample_service SHARED IMPORTED)
   set_target_properties(sample_service PROPERTIES
           IMPORTED_LOCATION ${CMAKE_CURRENT_SOURCE_DIR}/libs/${ANDROID_ABI}/libsample_service.so)

   target_include_directories(sample PRIVATE include)
   target_link_libraries(sample sample_service)
   ```

The library must have a `SONAME`. Without it, `sample` keeps the file path of your computer, and the load fails. To check, run `readelf -d libsample_service.so`.

### Only Kotlin Loads It

A library with its own JNI functions needs no CMake.

1. Copy the files to `app/src/main/jniLibs/<abi>/`.
2. Load the library: `System.loadLibrary("name")` for the file `libname.so`.

## Use a System Library

NDK libraries, such as `log`, need no entry in the manifest.

An app with target SDK 31 or higher must declare a library of the device maker. The file `/vendor/etc/public.libraries.txt` on the device lists these libraries.

```xml
<application>
    <uses-native-library
        android:name="libOpenCL.so"
        android:required="false" />
</application>
```

With `android:required="true"`, the app does not install on a device without the library.

## Limit the Architectures

Use `abiFilters` to pack only some ABIs. The common ABIs are `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `x86`. The NDK no longer has `armeabi`. Emulators on a PC usually need `x86_64`.

`build.gradle` (Groovy):
```groovy
android {
    defaultConfig {
        ndk {
            abiFilters 'arm64-v8a', 'armeabi-v7a', 'x86_64'
        }
    }
}
```

`build.gradle.kts` (Kotlin):
```kotlin
android {
    defaultConfig {
        ndk {
            abiFilters += listOf("arm64-v8a", "armeabi-v7a", "x86_64")
        }
    }
}
```
