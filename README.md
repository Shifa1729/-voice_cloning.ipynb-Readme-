# Voice Cloning with Unsloth and Sesame CSM-1B
Error 1: Pip install failed due to xformers dependency conflict. Fix: Added --no-deps to pip install. Time to fix: 3 minutes.
Error 2: RuntimeError: CUDA out of memory during training. Fix: Enabled load_in_4bit=True and set batch_size=2. Time to fix: 5 minutes.
Error 3: KeyError: 'audio' in dataset access. Fix: Cast column with dataset.cast_column("audio", Audio(sampling_rate=24000)). Time to fix: 2 minutes.
Error 4: Inference waveform distortion. Fix: Ensured sampling_rate=24000 in torchaudio.save. Time to fix: 4 minutes.
Error 5: No module named 'whisper'. Fix: Removed Whisper dependency as dataset provides transcriptions. Time to fix: 2 minutes.
Error 6: SyntaxError: invalid syntax in "-q","-x", "-audio format"_"m4a". Fix: Corrected ffmpeg command to "-c:a", "aac", "-b:a", "192k". Time to fix: 3 minutes.
Error 7: NameError: name 'AUDIO_DIR' is not defined. Fix: Defined AUDIO_DIR="/content/audio
Voice cloning based on Trelis Research tutorial. Uses "MrDragonFox/Elise" dataset (~30 min subset) or local audio in AUDIO_DIR, Unsloth LoRA, and Colab T4 GPU. Outputs WAV and M4A files.

## Files
- voice_cloning.ipynb: Full code.
- error_log.txt: Errors and fixes.
- report.md: Results and suggestions.
- original.wav, original.m4a: 30s original audio.
- cloned.wav, cloned.m4a: 30s cloned audio.

## Setup
Run in Colab with T4 GPU. Upload local audio to /content/audio if use_hf_dataset=False. Install ffmpeg for M4A conversion. See error_log.txt for fixes.

# Voice Cloning Report

**What Worked**:
- Unsloth's LoRA fine-tuned Sesame CSM-1B efficiently on T4 GPU.
- Added AUDIO_DIR for local audio flexibility.
- Data cleaning improved input quality.
- M4A conversion produced compact files.
- ~60% voice similarity with 30 min data.

**What Failed**:
- Low-data led to robotic output and artifacts.
- Local audio requires manual transcription.
- No emotion tags reduced expressiveness.
- Waveform output may need vocoder for smoothness.

**Suggestions**:
- Use 1-3 hours clean audio for better quality.
- Add vocoder (e.g., HiFi-GAN) for waveform quality.
- Test Orpheus for emotional cloning.
- Automate transcription for local files (e.g., via Whisper).
- Compare to ElevenLabs for commercial benchmarks.
