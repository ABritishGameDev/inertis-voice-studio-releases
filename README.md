<p align="center"><img src="assets/branding/banner.png" alt="Voice Studio by Inertis Studios: create speech locally, bring your characters to life. Free for Windows 11." width="100%"></p>

<h1 align="center">Inertis Voice Studio</h1>

<p align="center"><b>Create speech locally. Bring your characters to life.</b><br>A free Windows app that turns text into speech on your own computer. Describe a voice in plain words, type a line, and export the result for your game, video or story.</p>

> [!IMPORTANT]
> **Before you download:** the setup file is tiny, but on first run it downloads **10 GB or more** (its own Python, PyTorch and the speech models) and needs **30 to 45 GB of free space**. After that, speech generation works offline.

<p align="center">
<a href="https://github.com/ABritishGameDev/inertis-voice-studio-releases/releases/download/v1.9.9.6/Inertis_Voice_Studio_Setup_v1.9.9.6.exe"><img src="assets/branding/button-download.png" alt="Download Voice Studio 1.9.9.6 for Windows" height="46"></a>
</p>

<p align="center">
<b>Free</b> · Public preview (development pre-release) · Windows 11, 64-bit · 10 GB or more during setup<br>
<a href="https://inertisstudios.co.uk/software/voice-studio">Website</a> · <a href="docs/getting-started.md">Getting started</a> · <a href="docs/features.md">Documentation</a> · <a href="https://github.com/ABritishGameDev/inertis-voice-studio-releases/releases">All releases</a> · <a href="https://ko-fi.com/inertisstudios">Support on Ko-fi</a>
</p>

<p align="center"><img src="assets/screenshots/01-generate-speech.png" alt="Voice Studio Generate speech page with a description of a gruff blacksmith voice, delivery controls, a script line about working the bellows, and a finished clip ready to play or export." width="100%"></p>

## What does it do?

You write what the voice should sound like, for example *"mature male blacksmith, gruff weathered baritone, northern English accent, tired at the end of a long day"*. You type the line. Voice Studio speaks it, on your own computer, and you save it as WAV, MP3 or FLAC.

There is no account, API key, subscription or character limit per month, and your scripts are not sent to a server.

## Why would I use it?

- **Game developers**: give characters a voice while you are still changing the script.
- **Writers**: hear whether a line sounds like something a person would say.
- **Film and animation**: build a timed scratch track before booking actors.
- **Video makers**: narrate a tutorial, and fix one sentence without recording it all again.
- **Anyone with private scripts** who does not want to upload them.

## See it in action

**Design a character voice in words.**

<img src="assets/demonstrations/design-a-voice.gif" alt="Typing a description of a gruff blacksmith into the voice description box" width="100%">

**Generate a line.** This is a real generation on a computer with no graphics card.

<img src="assets/demonstrations/generate-a-clip.gif" alt="Typing The forge is cold, come back at dawn, generating it, and opening the finished waveform in the audio editor" width="100%">

**Set the timing of a conversation, then play it.** Pauses are separate from the speech, so nothing is generated again.

<img src="assets/demonstrations/test-dialogue-timing.gif" alt="Playing a blacksmith conversation in Dialogue Studio, with subtitles and player choices" width="100%">

**Reuse a saved voice** so a character sounds the same in every line.

<img src="assets/demonstrations/reuse-a-voice.gif" alt="Choosing the Hamish voice from the library and loading it into Generate speech" width="100%">

<sub>Dialogue Studio was recorded with 1.9.9.6 on Windows, without its sound. The other clips were recorded with 1.9.9.5, which uses the same speech models. The wait while speech is generated is shortened: this 4 second clip took 4 minutes 13 seconds, including loading the model, on a very small cloud computer with one processor core and no graphics card. [Watch the overview video](assets/demonstrations/overview.mp4).</sub>

## Hear it

Every clip was made with Voice Studio 1.9.9.5, which uses the same speech models, and its original synthetic voices. No real person was copied, and the clips are only converted to MP3.

| Clip | Line | Listen |
| --- | --- | --- |
| Blacksmith, designed in words | "The forge is cold. Come back at dawn." | [Play](assets/audio/blacksmith-01.mp3) |
| Blacksmith, same description | "If you want a sword tonight, you're working the bellows." | [Play](assets/audio/blacksmith-02.mp3) |
| Storyteller, designed in words | "By the time the bells rang, only one forge in the valley was still burning." | [Play](assets/audio/narrator-01.mp3) |
| Two library voices in a scene | Hamish and Freya argue about a sword | [Play](assets/audio/dialogue-forge.mp3) |
| Rune, a library voice | "The road to Eldhollow had not seen a cart in seven winters..." | [Play](assets/audio/narration-valley.mp3) |

<sub>GitHub opens a page for each file. Use its download button if it does not play there.</sub>

## How does local voice generation work?

1. **Setup downloads the speech models once.** They are open models called Qwen3-TTS (1.7B), published by the Qwen team. They are stored in your installation folder.
2. **You describe a voice, or choose a saved one.** Voice design needs no recording of anyone.
3. **Your computer generates the audio.** A supported graphics card is faster. Without one, the processor does the work.
4. **The clip is saved on your PC** and listed in History, ready to edit or export.

| Topic | What to expect |
| --- | --- |
| **Local processing** | Scripts, recordings and results stay on your computer. The internet is used for setup, optional downloads and when you check for updates |
| **Graphics card** | NVIDIA with 8 GB or more of video memory is the best supported. AMD and Intel support is experimental |
| **No graphics card** | It works, slowly. On a four-thread server processor, a 5 second line took about 36 seconds, plus loading the model |
| **Storage** | 30 to 45 GB free. The two main speech models are about 4.5 GB each |
| **Voice design** | Make an original voice from a description, then save it to use again |
| **Voice copying** | *Teach my voice* learns from short recordings. **Only use your own voice, or one you have clear permission to copy** |
| **Narration** | Long scripts are split into parts and joined. You can pause and resume |
| **Dialogue** | Dialogue Studio for timing, choices and subtitles, or a quick scene in Production |
| **Batch** | One separate file per line, useful for short game barks |
| **Export** | WAV, MP3 or FLAC |

## Can I test the pause after a line on its own?

A game developer on Reddit asked us this, and the answer is yes. In **Dialogue Studio** every pause, subtitle time, answer window and skip setting is kept apart from the recording. Change them as often as you like and play the result. The speech is not generated again.

<img src="assets/screenshots/21-dialogue-timeline.png" alt="Dialogue Studio timeline with waveforms, pauses, subtitles and the time the player has to answer" width="100%">

| You can set | For example |
| --- | --- |
| **Pause before and after each line** | 400 ms of silence before the blacksmith answers |
| **When choices appear** | While the line is still playing, or after it |
| **How long the player has** | Five seconds, then a default answer |
| **Subtitles** | When they appear and disappear |
| **Skipping** | Whether, and from when, the player can skip |

[How Dialogue Studio works](docs/features.md#dialogue-studio)

### Model licences are separate from the app

Voice Studio is free, proprietary software. The Qwen3-TTS models it downloads are published under the **Apache 2.0** licence, and the optional Whisper transcription model under **MIT**. Check those terms, and any rules where you publish, before you use the results commercially. See [LICENSE.md](LICENSE.md).

## Features

| | |
| --- | --- |
| <img src="assets/screenshots/02-voice-library.png" alt="Voice library listing original voices by category and accent"> **Voice library.** 30 original voice designs, made on your PC when you want them, plus your own. | <img src="assets/screenshots/04-voice-design.png" alt="A storyteller voice description with a calm delivery"> **Voice design.** Describe age, tone, accent and mood, then set expression, speed and pitch. |
| <img src="assets/screenshots/06-waveform-editor.png" alt="The waveform of a generated clip in the audio editor"> **Audio editor.** Trim, change speed and volume, and normalise. The original is kept. | <img src="assets/screenshots/08-dialogue-production.png" alt="A four-line scene for Hamish and Freya in the Production workspace"> **Production.** Narration, dialogue and batch jobs. |
| <img src="assets/screenshots/24-dialogue-compare.png" alt="Two timings of the same conversation compared side by side"> **Compare timings.** Total length, silence and waiting time, side by side. | <img src="assets/screenshots/26-dialogue-export.png" alt="Dialogue export options for audio, subtitles and game data"> **Export for games.** Named clips, subtitles, CSV and JSON. |
| <img src="assets/screenshots/07-history.png" alt="History listing generated clips with their text and length"> **History.** Every clip, with its text and settings, searchable. | <img src="assets/screenshots/05-teach-my-voice.png" alt="Teach my voice with a reading prompt and a permission checkbox"> **Teach my voice.** Guided recording, with a permission check first. |

[See every feature](docs/features.md)

## Getting started

1. Run the setup and let the downloads finish. This is the long part.
2. Open **Generate speech** and keep **Design a voice** selected.
3. Describe a voice: `Mature male blacksmith, gruff weathered baritone, northern English accent, blunt but fair.`
4. Type a line: `The forge is cold. Come back at dawn.`
5. Choose **Generate speech**, then **Play**. If you like it, choose **Save as voice**.

The first clip takes longer because the model has to load. The longer version is in [Getting started](docs/getting-started.md).

## System requirements

| | Minimum | Recommended |
| --- | --- | --- |
| **Operating system** | Windows 11, 64-bit | Windows 11, 64-bit |
| **Memory** | 16 GB | 32 GB if you have no supported graphics card |
| **Graphics card** | None. The processor is used, slowly | NVIDIA with 8 GB or more of video memory |
| **Setup file** | Under 1 MB | |
| **Downloaded during setup** | 10 GB or more | About 20 GB with the optional official voices |
| **Free disk space** | 30 GB | 45 GB on a fast drive |
| **Internet** | For setup only | |

You do not need to install Python or anything else yourself. AMD and Intel graphics cards are experimental and have not been tested by us on real hardware. [More detail](docs/system-requirements.md)

## Installation

1. [Download the setup file](https://github.com/ABritishGameDev/inertis-voice-studio-releases/releases/download/v1.9.9.6/Inertis_Voice_Studio_Setup_v1.9.9.6.exe) from this repository.
2. Run it. It is **not code-signed yet**, so SmartScreen may warn about an unknown publisher. If you downloaded it from this page, choose **More info**, then **Run anyway**. Keep your antivirus on.
3. Choose a folder on a drive with 30 to 45 GB free, pick the optional parts you want, and choose **Install / continue**.
4. Stay connected until it finishes. If the download stops, run the setup again and choose the same folder. Finished downloads are reused.

SHA-256: `0e55dd0389f9ced3a0b140faebb8257ca59030b7b28d9bbcb9d503c94ca1666f`

[Checking the file, updating and uninstalling](INSTALLATION.md)

## Compatibility

Speech in English, Chinese, Japanese, Korean, German, French, Russian, Portuguese, Spanish and Italian. Exports to WAV, MP3 and FLAC, which game engines and editors can import. Dialogue Studio also writes subtitles and data files shaped for Unreal Engine, Unity and Godot. You import them yourself. There is no plugin. [Compatibility tables](docs/compatibility.md)

## Included examples

Dialogue Studio has a ready-made blacksmith conversation you can play straight away. There are also [example scripts](docs/examples.md) for a blacksmith scene, narration and game barks, with the voice descriptions used for the samples above.

## Frequently asked questions

**Is it really free?** Yes. No account, trial, watermark or monthly limit.

**Can I use the voices in my game?** The app does not restrict it. Check the model licences linked in [LICENSE.md](LICENSE.md), and the rules of the store or platform you publish on, which may ask you to say that you used AI voices.

**Can I copy a celebrity or a voice actor?** Not without their permission. You must confirm that you have permission before the app will copy a voice.

**Will it replace a voice actor?** It is good for drafts, prototypes and small projects. It does not act a scene the way a person does.

[More questions](FAQ.md)

## Known limitations

- The setup is large and takes a while.
- Speech without a graphics card is slow.
- The same line can sound a little different each time you generate it.
- Emotion and accent follow your description loosely. Some descriptions work better than others.

[Full list](docs/known-limitations.md)

## Reporting bugs

[Report a bug](https://github.com/ABritishGameDev/inertis-voice-studio-releases/issues/new?template=bug-report.yml). The form asks for your version, Windows version and steps. Please leave out passwords, personal details and confidential project files. Security problems go through [SECURITY.md](SECURITY.md), not a public issue.

## Requesting features

[Suggest a feature](https://github.com/ABritishGameDev/inertis-voice-studio-releases/issues/new?template=feature-request.yml). The most useful requests describe the problem you are trying to solve and what you do today instead.

## Roadmap

Next up are testing on more graphics cards and a code-signed setup file. The full list, with released and planned work kept apart, is in [ROADMAP.md](ROADMAP.md).

## Support development

Voice Studio is free, with no accounts, adverts, subscriptions or locked features. If it saves you time you can [support Inertis Studios on Ko-fi](https://ko-fi.com/inertisstudios). Donations are optional and unlock nothing.

## Inertis Studios

[Website](https://inertisstudios.co.uk/) · [YouTube](https://www.youtube.com/@InertisStudios) · Other free apps: [NodeTrace](https://github.com/ABritishGameDev/inertis-nodetrace-releases) (test gameplay logic), [Folio](https://github.com/ABritishGameDev/inertis-folio-releases) (organise creative assets)

<sub>Inertis Voice Studio is proprietary freeware, © 2026 Inertis Studios Ltd. This repository holds installers and documentation, not source code. See [LICENSE.md](LICENSE.md) and [PRIVACY.md](PRIVACY.md).</sub>
