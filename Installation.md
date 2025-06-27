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


# For Normal Users

Here is a more professional and polished version of your **Download & Install** section in Markdown format:

````markdown
## 🖥️ Download & Install

Easily download **YouVideo Downloader** for your operating system below.

---

### 🪟 Windows

Download the latest Windows installer:

<p align="center">
  <a href="https://github.com/Sarwarhridoy4/youvideo-downloader/releases/download/1.5/YouVideo_Downloader_setup.exe">
    <img src="https://img.shields.io/badge/Download-YouVideo_Downloader-blue?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows">
  </a>
</p>

**Steps:**
1. Click the button above to download the `.exe` installer.
2. Double-click to run the setup.
3. Follow the installation instructions.
4. Launch the app and start downloading videos!

---

### 🐧 Linux

#### 🔹 AppImage (Portable)

Download the portable AppImage version:

<p align="center">
  <a href="https://github.com/Sarwarhridoy4/youvideo-downloader/releases/download/1.0/YouVideoDownloader-x86_64.AppImage">
    <img src="https://img.shields.io/badge/Download-AppImage-blue?style=for-the-badge&logo=linux&logoColor=orange" alt="Download AppImage">
  </a>
</p>

**Steps:**
1. Download the `.AppImage` file.
2. Make it executable:
   ```bash
   chmod +x YouVideoDownloader-x86_64.AppImage
````

3. Run the AppImage:

   ```bash
   ./YouVideoDownloader-x86_64.AppImage
   ```

#### 🔹 Debian (.deb)

For Debian-based distributions:

<p align="center">
  <a href="https://github.com/Sarwarhridoy4/youvideo-downloader/releases/download/1.5/youvideo-downloader_1.5.0_amd64.deb">
    <img src="https://img.shields.io/badge/Download-DEB%20Package-blue?style=for-the-badge&logo=linux&logoColor=orange" alt="Download DEB Package">
  </a>
</p>

**Steps:**

1. Download the `.deb` file.
2. Install it using:

   ```bash
   sudo dpkg -i youvideo-downloader_1.5.0_amd64.deb
   sudo apt-get install -f  # Fix dependencies if needed
   ```
3. Launch the app from your application menu.

---

✨ You're now ready to enjoy fast and smooth video downloads across all platforms!

```
```
 
