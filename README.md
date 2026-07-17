# qBittorrent Enhanced Edition - macOS Build Guide

## Overview
This repository documents the build process for qBittorrent Enhanced Edition on macOS.

- **Version Built:** 5.2.1.10
- **Build Date:** 2026-07-17
- **Source:** https://github.com/c0re100/qBittorrent-Enhanced-Edition
- **Archive:** `~/Archives/qBittorrent-Enhanced-Edition-5_2_x.tar.gz`

## Dependencies

Install via Homebrew:

```bash
brew install boost libtorrent-rasterbar qt@6 zlib cmake openssl@3
```

### Version Requirements
- Boost >= 1.76
- libtorrent-rasterbar 1.2.19+ or 2.0.10+
- Qt 6.6.0+
- zlib >= 1.2.11
- CMake >= 3.16
- OpenSSL >= 3.0.2

## Build Instructions

### 1. Clone the Repository

```bash
cd ~/Downloads/Github
git clone https://github.com/c0re100/qBittorrent-Enhanced-Edition.git
cd qBittorrent-Enhanced-Edition
```

### 2. Configure with CMake

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$(brew --prefix qt@6)"
```

### 3. Compile

```bash
cmake --build build -j$(sysctl -n hw.ncpu)
```

### 4. Install to Applications

```bash
cp -R build/qbittorrent.app /Applications/
```

### 5. Bundle Qt Frameworks

```bash
$(brew --prefix qt@6)/bin/macdeployqt /Applications/qbittorrent.app
```

### 6. Sign the Application

```bash
codesign --force --deep --sign - /Applications/qbittorrent.app
```

### 7. Launch

```bash
open /Applications/qbittorrent.app
```

## Troubleshooting

### "Could not find the Qt platform plugin cocoa"
Run `macdeployqt` to bundle Qt frameworks into the app bundle.

### "invalid signature" or Exit Code 137
Re-sign the app with `codesign --force --deep --sign -`.

### Build Errors
Ensure all dependencies are installed and up to date:
```bash
brew update && brew upgrade boost libtorrent-rasterbar qt@6 zlib cmake openssl@3
```

## Update Process

1. Download/clone the new release
2. Follow build steps 2-7
3. Archive the old source if needed

## Notes

- The Enhanced Edition includes additional features like auto-ban, peer filtering, and enhanced privacy options
- Build artifacts are not committed; only documentation is tracked
