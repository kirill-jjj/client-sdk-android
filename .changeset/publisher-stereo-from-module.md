---
'livekit-android': minor
---

Report stereo capture on published audio tracks from the configured `JavaAudioDeviceModule`: when the module is set up for stereo input, published tracks now include the `TF_STEREO` feature and the `stereo` field in the AddTrack request. This removes the possibility of a mismatch between what the audio device module captures and what the track advertises.
