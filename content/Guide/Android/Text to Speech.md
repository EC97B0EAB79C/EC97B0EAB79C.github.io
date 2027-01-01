---
title: Text to Speech
---
`TextToSpeech` reads text aloud with the speech engine of the device.

## Manifest

An app with target SDK 30 or higher must declare that it looks for a speech engine. Add `<queries>` to `AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <queries>
        <intent>
            <action android:name="android.intent.action.TTS_SERVICE" />
        </intent>
    </queries>

    <application android:label="Speak">
        <activity
            android:name=".SpeakActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

## Activity

The screen has one button. The button stays off until the engine and the language are ready.

```kotlin
package com.example.app

import android.app.Activity
import android.os.Bundle
import android.speech.tts.TextToSpeech
import android.util.Log
import android.widget.Button
import java.util.Locale

class SpeakActivity : Activity(), TextToSpeech.OnInitListener {
    private lateinit var tts: TextToSpeech
    private lateinit var speakButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        speakButton = Button(this).apply {
            text = "Speak"
            isEnabled = false
            setOnClickListener { speak("Hello") }
        }
        setContentView(speakButton)
        tts = TextToSpeech(this, this)
    }

    override fun onInit(status: Int) {
        if (status != TextToSpeech.SUCCESS) {
            Log.e(TAG, "TextToSpeech did not start: $status")
            return
        }
        val result = tts.setLanguage(Locale.US)
        if (result == TextToSpeech.LANG_MISSING_DATA || result == TextToSpeech.LANG_NOT_SUPPORTED) {
            Log.e(TAG, "The language is not available: $result")
            return
        }
        speakButton.isEnabled = true
    }

    private fun speak(text: String) {
        tts.speak(text, TextToSpeech.QUEUE_FLUSH, null, "greeting")
    }

    override fun onDestroy() {
        tts.stop()
        tts.shutdown()
        super.onDestroy()
    }

    private companion object {
        const val TAG = "TTS"
    }
}
```

## The Parts

| Part     | Code                   | Note                                                   |
|:-------- |:---------------------- |:------------------------------------------------------ |
| Init     | `TextToSpeech(this, this)` | The engine starts later and then calls `onInit`.   |
| Language | `setLanguage`          | The engine can have no data for a language.            |
| Speak    | `speak`                | `QUEUE_FLUSH` stops the current speech. `QUEUE_ADD` waits for it. |
| Clean up | `stop`, `shutdown`     | `shutdown` releases the engine.                        |

The last argument of `speak` is the utterance ID. An `UtteranceProgressListener` gets this ID, so you know which text started or ended. With `null` as the ID, you get no progress callbacks.
