# Known limitations

For version 1.9.9.5, a development pre-release.

## Speech

- Results vary. The same text and description can sound different each time.
- Expression and accents follow your description loosely.
- Very short lines, unusual names, numbers and abbreviations can be misread. [Pronunciations](features.md#pronunciations) help.
- Up to 2,000 characters at a time. Use Production for longer scripts.
- A single generation cannot be stopped halfway. Production jobs can be paused between lines.

## Dialogue

- One gap setting for the whole scene. You cannot set the pause for one line, or test when a player can answer. This is [being worked on](../ROADMAP.md).
- No timeline, subtitles, branching or data export yet.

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
