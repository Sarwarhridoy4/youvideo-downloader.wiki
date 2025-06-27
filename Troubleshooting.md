# 🛠 Troubleshooting

## ❗ App Doesn't Launch

- Make sure Python 3.8+ is installed
- Run with `python main.py` in the terminal to see errors

## ❌ FFmpeg Not Found

If ffmpeg is not found:
- Try installing it manually using:
```bash
# Ubuntu/Debian
sudo apt install ffmpeg

# Windows
winget install --id=Gyan.FFmpeg -e

# macOS
brew install ffmpeg
```


# 🐛 Common Issues


| Issue                       | Solution                                  |
|----------------------------|-------------------------------------------|
| `Permission denied` (Linux) | Run with `chmod +x` or `sudo` if needed   |
| Download fails              | Make sure yt-dlp is up-to-date            |
| Playlist doesn't load       | Check range syntax and ensure it's public |


