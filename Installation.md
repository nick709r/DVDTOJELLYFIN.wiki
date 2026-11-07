# Installation

This guide covers installing AutoDisc on a supported Linux system.

---

# Supported Platforms

Officially supported:

- Ubuntu
- Debian
- Lubuntu
- Linux Mint

AutoDisc is designed to run as a native Linux service managed through systemd.

---

# Prerequisites

Recommended:

- Dedicated media server
- Optical disc drive
- Jellyfin server
- Writable media storage
- Internet access for metadata lookups

---

# Install AutoDisc

Run:

```bash
sudo apt-get update && sudo apt-get install -y curl ca-certificates

curl --fail \
     --silent \
     --show-error \
     --location \
     https://github.com/nick709r/DVDTOJELLYFIN/archive/refs/heads/main.tar.gz \
     --output autodisc.tar.gz

tar xzf autodisc.tar.gz

cd DVDTOJELLYFIN-main

sudo ./scripts/install.sh
```

---

# What The Installer Does

The installer:

- Installs Node.js
- Installs FFmpeg
- Installs optical media tools
- Builds AutoDisc
- Creates the AutoDisc service
- Configures required folders
- Enables automatic startup

---

# Optional Components

## MakeMKV

Required for DVD processing.

Audio CD support works without MakeMKV.

Install MakeMKV separately and ensure:

```bash
makemkvcon
```

is available on the system PATH.

---

# Verify Installation

Check service status:

```bash
sudo systemctl status autodisc.service
```

View logs:

```bash
sudo journalctl -u autodisc.service -f
```

---

# Accessing The Dashboard

Default address:

```text
http://SERVER-IP:8787
```

Example:

```text
http://192.168.0.100:8787
```

---

# First Launch

On first startup:

1. Open the dashboard
2. Create an administrator account
3. Configure storage locations
4. Configure metadata providers
5. Insert a disc