---
title: Run a TFLite Model
---
TensorFlow Lite now has the name LiteRT. The Java package is still `org.tensorflow.lite`.

## Add the Dependencies

Add these lines to `app/build.gradle` or `app/build.gradle.kts`:
```kotlin
dependencies {
    implementation("com.google.ai.edge.litert:litert:1.4.2")
    implementation("com.google.ai.edge.litert:litert-gpu:1.4.2") // for the GPU delegate
}
```

Version 2.x of `litert-gpu` does not have the class `GpuDelegate`, so this page uses 1.4.2.

## Add the Model

Copy the model to `app/src/main/assets/model.tflite`.

The app maps the file into memory, so the APK must not compress it. The Android Gradle plugin does not compress `.tflite` files.

## The Model Class

```kotlin
package com.example.app

import android.content.res.AssetManager
import org.tensorflow.lite.Interpreter
import org.tensorflow.lite.gpu.CompatibilityList
import org.tensorflow.lite.gpu.GpuDelegate
import java.io.FileInputStream
import java.nio.ByteBuffer
import java.nio.ByteOrder
import java.nio.MappedByteBuffer
import java.nio.channels.FileChannel

class TfliteModel(assets: AssetManager, path: String, useGpu: Boolean = false) : AutoCloseable {
    private var gpuDelegate: GpuDelegate? = null
    private val interpreter: Interpreter

    init {
        val options = Interpreter.Options()
        CompatibilityList().use { compatibility ->
            if (useGpu && compatibility.isDelegateSupportedOnThisDevice) {
                gpuDelegate = GpuDelegate(compatibility.bestOptionsForThisDevice)
                options.addDelegate(gpuDelegate)
            } else {
                options.setNumThreads(4)
            }
        }
        interpreter = Interpreter(loadModel(assets, path), options)
    }

    /** For a model with one input and one output. */
    fun run(input: ByteBuffer): ByteBuffer {
        val output = createOutput(0)
        interpreter.run(input, output)
        output.rewind()
        return output
    }

    /** For a model with more than one input or output. */
    fun runMultiple(inputs: Array<ByteBuffer>): List<ByteBuffer> {
        val outputs = List(interpreter.outputTensorCount) { createOutput(it) }
        val outputsByIndex = outputs.indices.associateWith<Int, Any> { outputs[it] }
        interpreter.runForMultipleInputsOutputs(arrayOf<Any>(*inputs), outputsByIndex)
        outputs.forEach { it.rewind() }
        return outputs
    }

    override fun close() {
        interpreter.close()
        gpuDelegate?.close() // after the interpreter, which uses it
    }

    private fun createOutput(index: Int): ByteBuffer =
        createBuffer(interpreter.getOutputTensor(index).numBytes())

    private fun loadModel(assets: AssetManager, path: String): MappedByteBuffer =
        assets.openFd(path).use { file ->
            FileInputStream(file.fileDescriptor).use { stream ->
                stream.channel.map(FileChannel.MapMode.READ_ONLY, file.startOffset, file.declaredLength)
            }
        }
}

/** A direct buffer saves a copy. The byte order must be the one of the device. */
fun createBuffer(size: Int): ByteBuffer =
    ByteBuffer.allocateDirect(size).order(ByteOrder.nativeOrder())
```

- `numBytes()` gives the size of a tensor for its own data type.
- Without `ByteOrder.nativeOrder()`, you read wrong float values.
- If the model does not load, the constructor throws an exception with the reason.

## One Input and One Output

This example is for a model with `float` tensors. `assets` is the `AssetManager` of a `Context`.

```kotlin
fun runModel(assets: AssetManager, values: FloatArray): FloatArray =
    TfliteModel(assets, "model.tflite").use { model ->
        val input = createBuffer(values.size * Float.SIZE_BYTES)
        input.asFloatBuffer().put(values)
        val output = model.run(input).asFloatBuffer()
        FloatArray(output.remaining()).also { output.get(it) }
    }
```

`runModel` is for a single run. For many runs, keep one object, and call `close` when you do not need the model.

## More than One Input or Output

Give one buffer for each input, in the order of the model. You get one buffer for each output.

```kotlin
val outputs = model.runMultiple(arrayOf(firstInput, secondInput))
val firstOutput = outputs[0]
```

## Delegates

A delegate runs the model, or a part of it, on other hardware.

### GPU

1. Create the object with `useGpu = true`. If the device has no supported GPU, the class uses 4 CPU threads.
2. Run and close the object on the thread that created it.
3. An app with target SDK 31 or higher must also declare OpenCL. See [[Guide/Android/Native Library#Use a System Library|Use a System Library]].

### NNAPI

`NnApiDelegate` uses NNAPI, which is deprecated since Android 15. Do not use it in new code.
