# 📦 Installation Guide

## ✅ Requirements

- Python 3.8+
- yt-dlp
- PySide6
- ffmpeg

> Windows and Linux builds include all dependencies. For source installs:

## 🔧 Manual Setup (for Developers)

```bash
git clone https://github.com/Sarwarhridoy4/youvideo-downloader.git
cd youvideo-downloader
```

# (Optional) Setup virtual environment
```python
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate (Windows)
```

# Install requirements
```bash
pip install -r requirements.txt
```

# 💡 FFmpeg Installation

| OS      | Method                                         |
|---------|-----------------------------------------------|
| Windows | Add to PATH or use `winget install Gyan.FFmpeg` |
| Linux   | `sudo apt install ffmpeg`                     |
| macOS   | `brew install ffmpeg`                         |
