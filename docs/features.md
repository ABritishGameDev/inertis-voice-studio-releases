# Features

Everything on this page is in the public 1.9.9.6 version. Planned work is in the [roadmap](../ROADMAP.md).

## Generate speech

<img src="../assets/screenshots/01-generate-speech.png" alt="Generate speech with a blacksmith voice" width="100%">

Up to 2,000 characters at a time, in ten languages. Set expression, speed, pitch and volume.

A bar shows how much speech has been made and an estimate of the time left. **Stop** ends it straight away.

## Dialogue Studio

<img src="../assets/screenshots/20-dialogue-write.png" alt="Writing a branching conversation with a blacksmith" width="100%">

Write a conversation line by line. Give each character a voice, add choices for the player, and say where each one leads. You can use generated speech or your own recordings.

### Timing

<img src="../assets/screenshots/21-dialogue-timeline.png" alt="Timeline with waveforms, pauses, subtitles and answer windows" width="100%">

Set the pause before and after a line, when subtitles show, when choices appear, how long the player has, when skipping is allowed, and what happens if nobody answers. Times are kept to the millisecond and apart from the audio, so changing one never changes a recording.

### Preview

<img src="../assets/screenshots/22-dialogue-preview.png" alt="Playing the conversation with subtitles and choices" width="100%">

Play it the way a player would, with the mouse or keyboard. Skip, replay a line, or let it move on by itself.

### Compare and check

<img src="../assets/screenshots/24-dialogue-compare.png" alt="Two sets of timing compared side by side" width="100%">

Try different pauses side by side, with total length, speech, silence and waiting time. Reading time is an estimate and is marked as one.

<img src="../assets/screenshots/25-dialogue-check.png" alt="Checks for a conversation" width="100%">

Checks look for overlaps, long silences, short subtitles, missing speech, clipping, and answers that lead nowhere. You choose the limits.

### Export

<img src="../assets/screenshots/26-dialogue-export.png" alt="Export options" width="100%">

Named clips or the whole conversation as WAV, FLAC or MP3. SRT and WebVTT subtitles. CSV, JSON, and files shaped for Unreal Engine DataTables, Unity and Godot. You import these yourself. Nothing connects to an engine.

## Voice design

<img src="../assets/screenshots/04-voice-design.png" alt="A storyteller voice described in words" width="100%">

Describe a voice that does not exist, and hear it. No recording is needed.

## Voice library

<img src="../assets/screenshots/02-voice-library.png" alt="Voice library" width="100%">

30 original designs: British, American, narration, gaming, assistants, content creation and international. Each is generated on your PC the first time you use it. Nine official Qwen voices are an optional download. Import and export voice packs that you have permission to share.

<img src="../assets/screenshots/03-saved-voice.png" alt="Using the saved Hamish voice for a new line" width="100%">

## Teach my voice

<img src="../assets/screenshots/05-teach-my-voice.png" alt="Guided recording for voice copying" width="100%">

Copies a voice from short recordings, with prompts to read, quality checks and a comparison before you save. It starts with a question: do you own this voice, or have clear permission? If not, please do not use it.

## Production

<img src="../assets/screenshots/08-dialogue-production.png" alt="Dialogue production" width="100%">

- **Narration**: paste a long script. It is split, generated and joined.
- **Dialogue**: one `Name: line` per row, using saved voices, with one gap setting for the whole scene.
- **Batch**: one file per row.

<img src="../assets/screenshots/09-task-manager.png" alt="Task manager with finished production jobs" width="100%">

Jobs are saved as they go. If you pause, or the computer restarts, carry on from the Task manager.

## Audio editor

<img src="../assets/screenshots/06-waveform-editor.png" alt="Waveform of a generated line" width="100%">

Trim, change speed and volume, and normalise. Every edit is saved as a new file.

## History

<img src="../assets/screenshots/07-history.png" alt="History of generated clips" width="100%">

Search past clips by their text, play them, export them, or send the text back to be generated again.

## Pronunciations

<img src="../assets/screenshots/11-pronunciations.png" alt="Pronunciation entries for invented names" width="100%">

Tell Voice Studio how to say invented names, one per line, such as `Eldhollow=Eld-hollow`.

## Hardware

<img src="../assets/screenshots/10-hardware.png" alt="Hardware report for a computer without a graphics card" width="100%">

Shows what was found and what is being used, and can compare your devices.

## Also included

- **Conversation**: talk, get a transcript, and hear a spoken reply from a language model on your own computer, if you have one set up.
- **Local API**: lets other programs on the same computer ask for speech.
- **Voice training** (experimental): fine-tuning for NVIDIA cards.
- **Ctrl+K** finds any workspace.
