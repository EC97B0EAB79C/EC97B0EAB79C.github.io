---
title: Camera Preview with CameraX
---
CameraX is the camera library of Android Jetpack. These steps show the picture of the back camera in a `Fragment`.

## Dependencies

Add these lines to `app/build.gradle.kts`:
```kotlin
dependencies {
    implementation("androidx.camera:camera-camera2:1.7.0")
    implementation("androidx.camera:camera-lifecycle:1.7.0")
    implementation("androidx.camera:camera-view:1.7.0")
    implementation("androidx.fragment:fragment-ktx:1.9.2")
}
```

## Manifest

Add the camera permission to `AndroidManifest.xml`, before `<application>`:
```xml
<uses-permission android:name="android.permission.CAMERA" />
```

## Fragment

The user must also allow the camera while the app runs. The fragment asks for the permission, and then starts the camera. Its only view is a `PreviewView`.

```kotlin
package com.example.app

import android.Manifest
import android.content.pm.PackageManager
import android.os.Bundle
import android.util.Log
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.activity.result.contract.ActivityResultContracts
import androidx.camera.core.CameraSelector
import androidx.camera.core.Preview
import androidx.camera.core.resolutionselector.AspectRatioStrategy
import androidx.camera.core.resolutionselector.ResolutionSelector
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.camera.lifecycle.awaitInstance
import androidx.camera.view.PreviewView
import androidx.core.content.ContextCompat
import androidx.fragment.app.Fragment
import androidx.lifecycle.lifecycleScope
import kotlinx.coroutines.launch

class CameraFragment : Fragment() {
    private val askForCamera =
        registerForActivityResult(ActivityResultContracts.RequestPermission()) { granted ->
            if (granted) startCamera() else Log.w(TAG, "No permission for the camera")
        }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = PreviewView(requireContext())

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        val permission =
            ContextCompat.checkSelfPermission(requireContext(), Manifest.permission.CAMERA)
        if (permission == PackageManager.PERMISSION_GRANTED) {
            startCamera()
        } else {
            askForCamera.launch(Manifest.permission.CAMERA)
        }
    }

    private fun startCamera() {
        val previewView = requireView() as PreviewView
        viewLifecycleOwner.lifecycleScope.launch {
            val cameraProvider = ProcessCameraProvider.awaitInstance(requireContext())

            val resolutionSelector = ResolutionSelector.Builder()
                .setAspectRatioStrategy(AspectRatioStrategy.RATIO_4_3_FALLBACK_AUTO_STRATEGY)
                .build()
            val preview = Preview.Builder()
                .setResolutionSelector(resolutionSelector)
                .build()
            preview.surfaceProvider = previewView.surfaceProvider

            try {
                cameraProvider.unbindAll()
                cameraProvider.bindToLifecycle(
                    viewLifecycleOwner,
                    CameraSelector.DEFAULT_BACK_CAMERA,
                    preview,
                )
            } catch (exception: IllegalArgumentException) {
                Log.e(TAG, "The device has no back camera", exception)
            }
        }
    }

    private companion object {
        const val TAG = "Camera"
    }
}
```

Add `CameraFragment` to a `FragmentActivity` of your app.

## The Parts

| Part       | Code                                 | Note                                                          |
|:---------- |:------------------------------------ |:------------------------------------------------------------- |
| Camera     | `ProcessCameraProvider.awaitInstance` | A suspend function. It returns when CameraX is ready.        |
| Preview    | `Preview`, `surfaceProvider`         | `PreviewView` gives the surface that shows the picture.       |
| Size       | `ResolutionSelector`                 | Asks for 4:3. It replaces the deprecated `setTargetAspectRatio`. |
| Bind       | `bindToLifecycle`                    | The camera starts and stops with the view of the fragment.    |
| Old binds  | `unbindAll`                          | Removes earlier use cases before the new bind.                |

- In a `Fragment`, bind to `viewLifecycleOwner`, not to `this`. The view can end before the fragment ends.
- `PreviewView` turns the picture to agree with the display. The preview needs no `setTargetRotation`.
- A preview needs no executor of your own. If you add `ImageAnalysis`, give it an executor, and shut the executor down in `onDestroyView`.
