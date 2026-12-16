## Keep the last dictation when the microphone is silent

A completely silent push-to-talk recording used to overwrite the clip for **Retry last dictation**. VoiceKey now discards the all-zero recording, keeps the previous clip byte for byte, and reports when it is available to retry. If the first recording is silent, Retry stays disabled. The next recording with a signal replaces the clip normally.

The check uses the incoming PCM samples. Background noise can still count as signal. Manual vocal WAV recording is unchanged.

Extract **VoiceKey-Windows-x64.zip**, close the running copy and double-click **Install.cmd**, or run **VoiceKey.exe** directly. Existing models and preferences stay in place. Use **SHA256SUMS.txt** to check the download.
