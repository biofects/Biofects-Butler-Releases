# Biofects Butler Wake Word Roster Preview 1

This noncommercial test pack includes Pickle Rick, Hey Bender, Hey Homer, Hey Butler, and Hey HAL. Each phrase has separate server and on-device models. These files detect the phrase. The Assist pipeline supplies the speaking voice.

## Home Assistant openWakeWord

Copy the TFLite files from the `openwakeword` folders into the custom model directory mounted by your Wyoming openWakeWord container, then restart that container. Select one of the new models in the Home Assistant Assist pipeline you want to test. The ONNX files are for compatible openWakeWord runners. For the preview, use an isolated server if you want to set a threshold of 0.95 and trigger level of 2 without affecting other wake words.

## Butler on-device microWakeWord

In Butler’s Wake Word settings choose the on-device engine and import the individual model’s JSON URL from the GitHub release. Butler supports up to three imported custom models at once. If you host the files yourself, keep each JSON file next to its TFLite file and retain both names.

## Test results

These were held-out synthetic voices and clips. The openWakeWord test streamed audio through an isolated Wyoming service. The microWakeWord test fed PCM to Butler’s native Android detector on an emulator after warm-up. “Other wake phrases” contains five clips from each other phrase in this pack. Counts in the last two columns are unwanted triggers. The models still need testing with real people and microphones.

| Phrase | Runtime | Wake phrase hits | Similar speech triggers | Other wake phrase triggers |
|---|---|---:|---:|---:|
| Pickle Rick | openWakeWord | 20/24 | 3/20 | 0/20 |
| Pickle Rick | microWakeWord | 20/24 | 4/20 | 1/20 |
| Hey Bender | openWakeWord | 23/24 | 3/20 | 0/20 |
| Hey Bender | microWakeWord | 21/24 | 7/20 | 0/20 |
| Hey Homer | openWakeWord | 19/24 | 3/20 | 0/20 |
| Hey Homer | microWakeWord | 17/24 | 3/20 | 0/20 |
| Hey Butler | openWakeWord | 17/24 | 2/20 | 0/20 |
| Hey Butler | microWakeWord | 16/24 | 5/20 | 0/20 |
| Hey HAL | openWakeWord | 23/24 | 6/20 | 0/20 |
| Hey HAL | microWakeWord | 19/24 | 3/20 | 0/20 |

## Model terms

- **openWakeWord weights** are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Biofects trained the classifiers with synthetic Piper clips and [negative training features prepared by David Scripka from ACAV100M](https://huggingface.co/datasets/davidscripka/openwakeword_features). The same dataset card describes the separate background validation features.
- **microWakeWord weights and manifests** are shared under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Biofects trained and quantized the models using synthetic Piper clips and [negative features prepared by Kevin Ahrendt and contributors](https://huggingface.co/datasets/kahrendt/microwakeword) from dinner-party, speech, and nonspeech datasets.
- The ZIP contains model weights, manifests, documentation, and results. Training recordings and Piper speaking voices are separate.
