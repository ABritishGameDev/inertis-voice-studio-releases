# Frequently asked questions

## Cost and rights

**Is it free?** Yes. There is no account, trial, watermark, monthly limit or locked feature. Donations on [Ko-fi](https://ko-fi.com/inertisstudios) are optional.

**Can I use the audio commercially?** The app does not add its own restriction on clips you make. The speech models have their own licence, Apache 2.0 at the time of writing. Stores and platforms may have rules about AI voices. This is not legal advice. See [LICENSE.md](LICENSE.md).

**Can I copy someone's voice?** Only with their clear permission. You must confirm that before the app will do it.

**Are there celebrity voices?** No, and there will not be.

**Where do the library voices come from?** They are written descriptions of made-up people. Your computer generates each voice from its description. They are not recordings.

## Running it

**Do I need a graphics card?** No, but it is much slower without one. NVIDIA with 8 GB or more of video memory works best.

**Does it work with AMD or Intel cards?** That support is experimental, and we have not yet tested it on real hardware. If it does not work, the processor is used.

**Why is the setup so big?** The speech models are about 9 GB and the software that runs them is several more. They are downloaded once.

**Does it work offline?** Yes, after setup.

**Which languages?** English, Chinese, Japanese, Korean, German, French, Russian, Portuguese, Spanish and Italian. We have listened most closely to English.

## Dialogue and games

**Can I test the gap after a line separately from the clip?** Yes. In **Dialogue Studio** every pause, subtitle time, answer window and skip setting is kept apart from the recording. Change them as often as you like and play the result. The speech is not generated again.

**Does it export subtitles or data tables?** Yes. Dialogue Studio writes SRT and WebVTT subtitles, CSV and JSON, a CSV for Unreal Engine DataTables, and JSON for Unity and Godot.

**Is there an Unreal, Unity or Godot plugin?** No. You import the exported files yourself.

**Can I make lots of short lines at once?** Yes. In **Production** choose **Batch** and put one line on each row. Each row becomes its own file.

## Privacy

**Are my scripts uploaded?** No. See [PRIVACY.md](PRIVACY.md).

**Can other programs use it?** There is an optional Local API that only accepts connections from your own computer, protected by a token.
