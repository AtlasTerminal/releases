# AtlasTerminal Releases

Official releases for [AtlasTerminal](https://github.com/AtlasTerminal/AtlasTerminal4) - A modern SSH terminal manager.

## Download

Download the latest version for your platform from the [Releases](https://github.com/AtlasTerminal/releases/releases) page.

## Installation

### Linux

**Debian/Ubuntu (Recommended):**
```bash
# Download the .deb file from releases
sudo dpkg -i AtlasTerminal-*.deb

# If you get dependency errors:
sudo apt install -f
```

**AppImage (Universal):**
```bash
# Install FUSE dependency first (required for AppImage)
sudo apt install libfuse2

# Make executable and run
chmod +x AtlasTerminal-*.AppImage
./AtlasTerminal-*.AppImage
```

### macOS

**Intel Macs:**
```bash
# Download AtlasTerminal-*-x64.dmg
# Open the DMG and drag AtlasTerminal to Applications
```

**Apple Silicon (M1/M2/M3):**
```bash
# Download AtlasTerminal-*-arm64.dmg
# Open the DMG and drag AtlasTerminal to Applications
```

## Auto-Updates

AtlasTerminal includes built-in auto-update functionality:
- Checks for updates every 4 hours
- Shows notification when update is available
- Manual check: Settings → About → Check for Updates
- Updates are downloaded from this repository

## Package Comparison

| Feature | .deb | AppImage |
|---------|------|----------|
| Installation | System-wide | Portable |
| Dependencies | Auto-installed | Requires libfuse2 |
| Desktop Integration | Automatic | Manual |
| Auto-Updates | ✅ Yes | ✅ Yes |
| Recommended for | Debian/Ubuntu | Other distros |

## Support

For issues, feature requests, or questions, please visit the main repository:
- **Issues**: https://github.com/AtlasTerminal/AtlasTerminal4/issues
- **Discussions**: https://github.com/AtlasTerminal/AtlasTerminal4/discussions

## Note

This repository contains only built binaries for distribution. The source code is maintained in the private [AtlasTerminal4](https://github.com/AtlasTerminal/AtlasTerminal4) repository.
