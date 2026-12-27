# Installing Voice Studio

Current version: **1.9.9.6** (27 December 2026), Windows 11, 64-bit.

## Before you start

- Download only from this repository or [the official website](https://inertisstudios.co.uk/software/voice-studio).
- **The installer is not code-signed yet.** Windows SmartScreen may say "Windows protected your PC" and name an unknown publisher. That message means Windows does not recognise the publisher. It does not mean malware was found.
- Leave your antivirus and Windows security switched on. If a security tool blocks the file, do not work around it: [tell us](https://github.com/ABritishGameDev/inertis-voice-studio-releases/issues/new?template=bug-report.yml) which tool and what it said.

- **Free space:** 30 to 45 GB on a local drive. Setup shows an estimate for the parts you choose and stops if there is not enough.
- **Internet:** 10 GB or more is downloaded. On a 50 Mbit/s connection that is at least half an hour.
- You do **not** need to install Python, PyTorch or FFmpeg yourself.

## Install

1. Download [`Inertis_Voice_Studio_Setup_v1.9.9.6.exe`](https://github.com/ABritishGameDev/inertis-voice-studio-releases/releases/download/v1.9.9.6/Inertis_Voice_Studio_Setup_v1.9.9.6.exe).
2. Check the file if you like (see below).
3. Run it. If SmartScreen appears and you downloaded the file from this page, choose **More info**, then **Run anyway**.
4. Choose an installation folder. It must be on a local drive, and not the drive's top level.
5. Choose the optional parts:

| Part | Adds | Needed? |
| --- | --- | --- |
| Core speech, voice design, voice copying, editor and production | The main download | Always installed |
| Speech recognition and conversation | About 0.5 GB | Useful for transcripts and conversation |
| Nine official Qwen voices | About 4.5 GB | Optional |
| Experimental fine-tuning | Extra tools | Only for NVIDIA cards, and for people who want to experiment |

6. Choose **Install / continue** and leave it running. The model files are checked against known SHA-256 values.
7. Open **Inertis Voice Studio** from the Start menu.

If the connection drops, setup tries again by itself. If it still stops, run it again and pick the same folder. Finished downloads are reused. You can add or remove the optional parts later under **Settings > Installed components**.

## Check the download

The published SHA-256 of `Inertis_Voice_Studio_Setup_v1.9.9.6.exe` is:

```
0e55dd0389f9ced3a0b140faebb8257ca59030b7b28d9bbcb9d503c94ca1666f
```

In PowerShell, in the folder that holds the download:

```powershell
Get-FileHash .\Inertis_Voice_Studio_Setup_v1.9.9.6.exe -Algorithm SHA256
```

The two values must match (upper or lower case does not matter). The same value is in `Inertis_Voice_Studio_Setup_v1.9.9.6.exe.sha256` on the [release page](https://github.com/ABritishGameDev/inertis-voice-studio-releases/releases/tag/v1.9.9.6). A matching checksum proves you have the file we published. It is not a substitute for a code signature.

## Update

In the app, open **Help and support** and choose **Check for updates**. Voice Studio backs up your settings and voices, downloads the new setup file and checks its SHA-256.

You can also download a newer setup file from this page, run it, and **select your existing installation folder**. Your voices, projects, clips, settings and models are kept, so the big download is not repeated.

## Uninstall

Choose **Settings > Uninstall Voice Studio**, or use **Settings > Apps > Installed apps** in Windows. You can choose whether to remove the downloaded models. Your voices, projects and clips stay in the `data` folder inside the installation folder. Delete that folder yourself if you want them gone.

Having trouble? See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
