# irodori-iphone-trial

Build an unsigned, improved Irodori V5 Trial IPA from the fixed upstream
`Corvelis/irodori-tts-coreml` v0.3.1 release. No model, credentials, secrets,
or personal data are included.

The patch in `patches/irodori-v5-recording.patch` adds:

- a keyboard “完了” button and interactive scroll dismissal;
- longer default synthesis and generated-reference sample texts;
- a separate in-app microphone recording flow with a generic reading script,
  elapsed time, 30-second automatic stop, preview, re-record, and registration
  through the existing reference library;
- fixed-height tag/whisper buttons and a taller scrolling text editor.

The upstream bundle identifier and model/reference storage paths are unchanged.
Recordings stay on the device. Use only your own voice or a voice you have
permission to use.
