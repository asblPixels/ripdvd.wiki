
# Welcome to the ripdvd wiki!

## Overview
ripdvd is a **one‑click DVD ripper** for Linux and Windows.  
It detects the DVD, selects the longest title, and converts it to an **MKV** container with **H.264** video, **chapter markers**, and **multi‑language audio & subtitles**.

- **Linux** – GTK4 / libadwaita GUI (Fedora, Arch, Ubuntu, Debian)  
- **Windows** – tkinter GUI  
- Backend – **HandBrakeCLI** (wrapped by the script)

## Installation

### Linux
```bash
# Debian/Ubuntu
sudo apt update
sudo apt install HandBrake HandBrake-cli zenity libdvdcss2

# Fedora
sudo dnf install HandBrake HandBrake-cli zenity libdvdcss

# Arch
sudo pacman -S handbrake zenity libdvdcss
```

### Windows
1. Download the latest **HandBrakeCLI** binary from the official site or via **Chocolatey**:  
   `choco install handbrakecli`
2. Ensure the `HandBrakeCLI.exe` is in your `PATH`.

## Usage

### From the command line (script `ripdvd.sh`)
```bash
chmod +x ripdvd.sh          # make it executable
./ripdvd.sh                 # launch the GUI
```
The script will:
1. Detect the DVD device (`/dev/sr0` by default).  
2. Scan titles and pick the longest one.  
3. Ask you for an output file name (default: `DVD_YYYYMMDD_HHMMSS.mkv`).  
4. Encode with **Fast 480p30** preset, H.264 quality 20, copy audio, include all subtitle tracks, and preserve chapters.  
5. Show a progress bar and notify when finished.

### GUI features
- **Automatic DVD detection** – no manual device selection.  
- **Title picker** – shows the detected title and its duration.  
- **Custom output name** – you can edit the default name.  
- **Safety check** – warns if the output file already exists.  
- **Progress bar** – live encoding progress.  
- **Finish notification** – size and ready‑to‑play message.

## Configuration (optional)

| Variable | Description | Default |
|----------|-------------|---------|
| `DVD_DEV` | DVD device file (e.g., `/dev/sr0` or `E:` on Windows) | `/dev/sr0` |
| `OUT_DIR` | Directory where the MKV will be saved | `~/Vidéos/Rips` |
| `PRESET` | HandBrake preset (e.g., `Fast 480p30`, `Universal`) | `Fast 480p30` |
| `QUALITY` | x264 quality (0‑51, lower = higher quality) | `20` |
| `AUDIO_TRACKS` | Audio tracks to keep (comma‑separated) | `1` (first track) |
| `SUBTITLE_TRACKS` | Subtitle tracks to keep (comma‑separated) | `1,2,3,4,5,6,7,8,9,10` (all) |

You can edit these variables directly in the script or export them before running.

## Features Summary

- **One‑click** operation via GUI.  
- **Automatic title selection** (longest title).  
- **MKV container** with **H.264** video.  
- **Chapter markers** preserved from the DVD.  
- **All audio tracks** (default) or custom selection.  
- **All subtitle tracks** (default) or custom selection.  
- **Cross‑platform** (Linux GTK4, Windows tkinter).  
- **No extra GUI libraries** beyond HandBrakeCLI and standard system utilities.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| “HandBrakeCLI introuvable” | HandBrakeCLI not installed or not in PATH | Install HandBrakeCLI (see Installation) |
| “Aucun lecteur DVD détecté” | No DVD inserted or wrong device path | Insert a DVD, verify `/dev/sr0` (Linux) or correct drive letter (Windows) |
| Output file is empty / missing | HandBrakeCLI returned error | Check the error message shown in the final zenity dialog; ensure libdvdcss is installed for encrypted DVDs |
| Poor video quality | Preset or quality setting too low | Use a higher quality preset (`Slow 1080p30`) or lower the quality value (e.g., 15) |

## Contributing

1. Fork the repository.  
2. Create a new branch for your feature/bugfix.  
3. Follow the existing coding style (bash, simple functions).  
4. Test on both Linux and Windows.  
5. Submit a Pull Request with a clear description.

## License

ripdvd is released under the **MIT License** – see the `LICENSE` file for details.

## Related projects

- **HandBrakeCLI** – the core encoding engine.  
- **GTK4 / libadwaita** – Linux GUI toolkit.  
- **tkinter** – Windows GUI toolkit.  

---

*Created by asblPixels – 2026*  
*For any questions, contact infos@asblpixels.be*