# Known limitations

For version 1.9.9.6, a development pre-release.

## Speech

- Results vary. The same text and description can sound different each time.
- Expression and accents follow your description loosely.
- Very short lines, unusual names, numbers and abbreviations can be misread. [Pronunciations](features.md#pronunciations) help.
- Up to 2,000 characters at a time. Use Production for longer scripts.
- The time left is an estimate. Speech length depends on the voice and the text.

## Dialogue

- The preview is a stand-in for a game's dialogue box. Your engine will have its own timing on top.
- Engine files are for importing by hand. They have not been tested in every version of Unreal Engine, Unity or Godot.
- A saved voice keeps the delivery of its recording. Written direction is kept as a note and exported, but does not change how a saved voice speaks.

## Hardware

- Processor-only generation is slow and needs several gigabytes of free memory.
- AMD and Intel graphics cards are experimental and have not been tested by us on real hardware.
- Fine-tuning is experimental and needs an NVIDIA card.

## Setup

- A large first download, which some work and school networks block.
- Not code-signed yet, so Windows shows an unknown publisher warning.
- The app labels itself "development". It is a public preview, not a finished release.

## Testing so far

- Automated tests run on Windows build machines for every version. Real speech has been checked with an NVIDIA card and with a processor only.
- Not yet tested on a wide range of real PCs or with screen readers.
