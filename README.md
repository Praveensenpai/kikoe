<div align="center">

# kikoe

**Detects the real spoken language inside video and audio files by listening to the sound, not trusting labels.**

[![Download Latest](https://img.shields.io/badge/Download-Latest_Release-89b4fa?style=for-the-badge&logo=github&logoColor=1e1e2e)](https://github.com/Praveensenpai/kikoe/releases/latest)
[![Quick Start](https://img.shields.io/badge/Quick_Start-Install-a6e3a1?style=for-the-badge&logo=linux&logoColor=1e1e2e)](#quick-start)
[![Usage](https://img.shields.io/badge/Usage-Commands-cba6f7?style=for-the-badge&logo=gnubash&logoColor=1e1e2e)](#usage)
[![Report Issue](https://img.shields.io/badge/Support-Issues-f38ba8?style=for-the-badge&logo=github&logoColor=1e1e2e)](https://github.com/Praveensenpai/kikoe/issues)

![Release](https://img.shields.io/github/v/release/Praveensenpai/kikoe?style=flat-square&color=cba6f7)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-89b4fa?style=flat-square)

</div>

---

## <img src="https://api.iconify.design/lucide/monitor.svg?color=%23cba6f7" width="18" height="18" align="absmiddle" /> Showcase

<div align="center">
  <img src="assets/showcase.png" alt="kikoe showcase" width="820" />
</div>

---

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23cba6f7" width="18" height="18" align="absmiddle" /> Features

| | Feature | What it does |
| :---: | :--- | :--- |
| <img src="https://api.iconify.design/lucide/ear.svg?color=%2389b4fa" width="16" height="16" /> | **Listens to Real Audio** | Ignores missing or wrong language tags on multi-audio files. |
| <img src="https://api.iconify.design/lucide/globe.svg?color=%23a6e3a1" width="16" height="16" /> | **107 Languages** | Identifies Tamil, Telugu, Hindi, Malayalam, Kannada, Japanese, English, and more. |
| <img src="https://api.iconify.design/lucide/music.svg?color=%23f9e2af" width="16" height="16" /> | **Ignores Music & Silence** | Samples spoken dialogue across the movie so soundtracks do not confuse results. |
| <img src="https://api.iconify.design/lucide/zap.svg?color=%23cba6f7" width="16" height="16" /> | **Fast & Local** | Runs right on your machine in under a second per check. |
| <img src="https://api.iconify.design/lucide/braces.svg?color=%2389b4fa" width="16" height="16" /> | **Script Friendly** | Supports clean `--json` output for automation. |

---

## <img src="https://api.iconify.design/lucide/download.svg?color=%2389b4fa" width="18" height="18" align="absmiddle" /> Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/Praveensenpai/kikoe/main/install.sh | bash
```

Update anytime:

```bash
kikoe update
```

<details>
<summary>Build from source</summary>

```bash
git clone https://github.com/Praveensenpai/kikoe.git
cd kikoe && cargo build --release
install -Dm 755 target/release/kikoe ~/.local/bin/kikoe
```

</details>

---

## <img src="https://api.iconify.design/lucide/terminal.svg?color=%23a6e3a1" width="18" height="18" align="absmiddle" /> Usage

```bash
kikoe detect movie.mkv           # Identify every audio track
kikoe detect movie.mkv --track 0 # Check one track in detail
kikoe inspect movie.mkv          # List tracks without running detection
kikoe detect movie.mkv --json    # Output results as JSON
```

---

## License

MIT License · [Praveensenpai](https://github.com/Praveensenpai)
