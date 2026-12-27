# Compatibility

For version 1.9.9.6.

## Audio

| | Formats |
| --- | --- |
| **Export** | WAV (16-bit, 24 kHz mono), MP3 (192 kbit/s), FLAC |
| **Reference recordings** | WAV, FLAC, MP3, OGG |
| **Audio editor** | WAV, FLAC |

## Languages

English, Chinese, Japanese, Korean, German, French, Russian, Portuguese, Spanish and Italian. The app's own text is in English.

## Game engines and editors

| Tool | How it works today |
| --- | --- |
| **Unreal Engine, Unity, Godot** | Export clips and a data file, then import them. Unreal Engine gets a DataTable CSV with a matching C++ header. Unity and Godot get JSON. There is no plugin or direct connection, and the files have not been tested in every engine version |
| **Video and audio editors** | Export WAV or FLAC and import |
| **Your own tools** | The optional Local API returns speech over HTTP, on the same computer only |

| Dialogue data | Formats |
| --- | --- |
| **Subtitles** | SRT, WebVTT |
| **Lines, timing and choices** | CSV, JSON |

## Voice Studio files

| File | Holds |
| --- | --- |
| `.ivsvoice` | A saved voice and its recordings. Share only with permission |
| `.ivsproject` | A production job with its script, voices and clips. Treat as private |

## Windows

Windows 11, 64-bit. Windows 10 may work but is not supported. macOS, Linux and Windows on Arm are not supported.
