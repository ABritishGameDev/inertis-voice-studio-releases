# System requirements

For version 1.9.9.6.

| | Minimum | Recommended |
| --- | --- | --- |
| **Operating system** | Windows 11, 64-bit | Windows 11, 64-bit |
| **Memory** | 16 GB | 32 GB if you have no supported graphics card |
| **Graphics card** | None | NVIDIA with 8 GB or more of video memory |
| **Free disk space** | 30 GB | 45 GB on an SSD |
| **Internet** | For setup | |

## What is downloaded, and when

| Item | Size | When |
| --- | --- | --- |
| Setup file | Under 1 MB | You download it |
| Python, PyTorch and other packages | Several GB, more with NVIDIA support | During setup |
| Speech models for voice design and saved voices | 9.1 GB | During setup |
| Speech recognition model | About 0.5 GB | During setup, if chosen |
| Nine official voices | About 4.5 GB | If chosen |

A normal setup downloads **10 GB or more**: 9.1 GB of speech models, plus the software that runs them. Setup asks for more free space than that because files are unpacked, and generated audio needs room.

You do not need to install Python, PyTorch, FFmpeg or CUDA yourself.

## How the hardware is used

| Hardware | Status |
| --- | --- |
| **NVIDIA**, 8 GB or more | Best supported and fastest |
| **Processor only** | Works. Checked with real speech on Windows and Linux. Slow |
| **AMD Radeon** (recent cards, Windows 11) | Experimental. Not yet tested by us on real hardware |
| **Intel Arc** | Experimental. Not yet tested by us on real hardware |

If a graphics card cannot be used, Voice Studio falls back to the processor by itself.

### What "slow" means

We measured one computer with no graphics card, using four threads of a server processor. A line lasting 4.9 seconds took 36 seconds to generate, once the model had loaded. Loading adds more time to the first clip. Your computer will be different.
