# Hey Santa wake word preview

Two experimental wake-word models trained from multi-speaker Piper audio, similar-sounding negative phrases, and public background-audio features. The clips used for evaluation used separate synthetic speakers. Test with real speech in the listening environment before enabling either model for routine use.

| Runtime | Files | Test configuration | Held-out phrase detections | Similar-phrase false triggers |
|---|---|---|---|---|
| Home Assistant Wyoming openWakeWord | `openwakeword/hey_santa.tflite` | Isolated server, threshold 0.95, two activations | 22 of 32 | 6 of 32 |
| Butler on-device microWakeWord | `microwakeword/hey_santa.json` and `microwakeword/hey_santa.tflite` | Butler's native detector on an Android emulator, cutoff 0.5, two-frame window | 8 of 32 | 1 of 32 |

The `openwakeword/hey_santa.onnx` export is for ONNX-compatible openWakeWord runners. The installed Wyoming server discovers the TFLite version in its custom model directory. Test in a separate server instance if you want to use the same thresholds without affecting existing wake words.

Butler imports a microWakeWord v2 JSON manifest over HTTP or HTTPS. Keep the manifest and model at the same URL path. These models are distributed separately from the stable Butler APK.

The Wyoming smoke test streamed audio over the Wyoming protocol. The Android smoke test fed recorded PCM directly into Butler's native detector after a warm-up interval. These are runtime checks, and they leave live microphone performance unmeasured.

## Training references

- [openWakeWord](https://github.com/dscripka/openWakeWord)
- [openWakeWord background feature dataset](https://huggingface.co/datasets/davidscripka/openwakeword_features)
- [microWakeWord](https://github.com/kahrendt/microWakeWord)
- [microWakeWord negative feature dataset](https://huggingface.co/datasets/kahrendt/microwakeword)


## Model terms

- **openWakeWord weights (ONNX and TFLite)** are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Biofects trained the Hey Santa detection classifier using synthetic Piper clips and the negative training features prepared by David Scripka from ACAV100M. Its benchmark also uses the separate false-positive validation features from the same dataset card.
- **microWakeWord weights and manifest** are shared under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Biofects trained and quantized the Hey Santa detector using synthetic Piper clips and negative features prepared by Kevin Ahrendt and contributors from dinner-party, speech, and nonspeech datasets. See the linked dataset card for its underlying sources.
- The preview includes model weights, a manifest, and documentation. It contains no training recordings or Piper voice models.
