# Voice Journal · AudioNote2Text

A published Android app for turning spoken thoughts into written journal entries. It is for people who prefer to capture ideas by speaking and want to organize the resulting notes by journal and date.

[Google Play listing](https://play.google.com/store/apps/details?id=com.voicejournal) · [Screenshots](screenshots/)

## Problem, role, and product decisions

I independently built the app and its transcription service around a short flow: record a thought, convert it into text, and save the entry in a journal. Separate notebooks and dates help users find notes later. The interface is available in English, Spanish, and Russian.

## User journey

Choose a journal, record a note, request transcription, and save the result with the entry. The app handles microphone permissions and provides feedback while transcription is in progress.

## Speech recognition and implementation

The React Native client in [mobile/](mobile/) stores journal state and recorded files on the device. To transcribe an entry, the client sends audio to the Flask service in [backend/](backend/). The service uses Vosk for speech recognition, prepares the input audio with FFmpeg-supported processing, and returns text to the client. Transcription depends on service availability and can vary with audio quality, background noise, and speech patterns.

The [backend Dockerfile](backend/Dockerfile) documents the Python runtime, audio dependency, and model setup. The [mobile package manifest](mobile/package.json) lists the React Native development commands.

## Evidence and next steps

Google Play shows **1K+ downloads** for AudioNote2Text. The published source demonstrates the recording, storage, and transcription workflow. The case study reports store reach. Transcription accuracy and the proportion of successful requests would require a separate evaluation.

I would compare short, consented or synthetic samples by language and audio condition, then report transcription completion and error rates separately.

## Demo

https://github.com/user-attachments/assets/b39da83c-a17b-4d34-827f-dd6330f4876e
