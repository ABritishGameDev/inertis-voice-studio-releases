# Inertis Voice Studio — downloads

Local AI text-to-speech, voice design and authorised voice copying for Windows 11, by Inertis Studios Ltd. Speech is generated on your own computer. No account, subscription or API key is needed. Voice Studio is free; you can support development with **Donate to Inertis** in the app (https://ko-fi.com/inertisstudios).

## Download

Open the newest release under **Releases** on the right and download `Inertis_Voice_Studio_Setup_v<version>.exe`. The `.sha256` file next to it holds the checksum, if you want to verify the download.

These are **development pre-releases**. They are not yet certified against the Inertis Software Standard.

## System requirements

- Windows 11, 64-bit.
- 16 GB of RAM or more recommended.
- About 30–45 GB of free disk space. The setup file itself is under 1 MB; on first run it downloads its own Python runtime, PyTorch and the speech models.
- An internet connection for the first run. After that, speech generation works offline.
- An NVIDIA GPU with 8 GB or more of video memory gives the fastest speech. AMD and Intel GPUs are experimental, and every computer can fall back to the CPU, which is slower.

## "Windows protected your PC" / unknown publisher

The setup file is not code-signed yet, so Windows SmartScreen may warn about an unknown publisher. To continue, choose **More info**, then **Run anyway**. Only do this for files downloaded from this page, and check the `.sha256` checksum if you are unsure.

## Updates

Voice Studio checks this page when you choose **Help > Check for updates**. It never updates itself in the background.
