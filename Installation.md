# 🚀 Installation Guide

Complete guide to install and run Liora WhatsApp Bot on various platforms.

## Quick Start

### One-Line Installation (Recommended)

```bash
curl -sSL https://raw.githubusercontent.com/naruyaizumi/liora/main/service.sh | bash
```

This will automatically:
- Detect your OS and install dependencies
- Download and setup Liora
- Configure systemd service (if available)
- Start the bot

## Supported Operating Systems

- ✅ Ubuntu 24.04 LTS (Noble)
- ✅ Debian 12 (Bookworm)
- ✅ Red Hat Enterprise Linux 9
- ✅ Arch Linux (latest)
- ✅ Other systemd-based distributions

## Manual Installation

### Prerequisites

1. **System Dependencies**:
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install -y curl git ffmpeg build-essential python3 g++ cmake
   
   # RHEL/CentOS/Fedora
   sudo dnf install -y curl git ffmpeg gcc-c++ python3 cmake
   
   # Arch Linux
   sudo pacman -S curl git ffmpeg base-devel python cmake
   ```

2. **Install Bun**:
   ```bash
   curl -fsSL https://bun.sh/install | bash
   source ~/.bashrc  # or ~/.zshrc
   ```

### Installation Steps

1. **Clone Repository**:
   ```bash
   git clone https://github.com/naruyaizumi/liora.git
   cd liora
   ```

2. **Install Dependencies**:
   ```bash
   bun install
   ```

3. **Build Native Modules**:
   ```bash
   bun run build
   ```

4. **Start Bot**:
   ```bash
   bun run src/index.js
   ```

## Running as Service

### systemd Service (Ubuntu/Debian/RHEL)

1. Create service file:
   ```bash
   sudo nano /etc/systemd/system/liora.service
   ```

2. Add configuration:
   ```ini
   [Unit]
   Description=Liora WhatsApp Bot
   After=network.target
   
   [Service]
   Type=simple
   User=liora
   WorkingDirectory=/opt/liora
   ExecStart=/root/.bun/bin/bun run src/index.js
   Restart=always
   RestartSec=10
   StandardOutput=journal
   StandardError=journal
   
   [Install]
   WantedBy=multi-user.target
   ```

3. Enable and start:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable liora
   sudo systemctl start liora
   ```

### Check Status

```bash
sudo systemctl status liora
sudo journalctl -u liora -f
```

## Configuration

Edit `src/config.js` to customize:
- Bot prefix
- Owner number
- Feature toggles
- API keys

## Troubleshooting

### Bot Not Starting

1. Check logs:
   ```bash
   sudo journalctl -u liora -n 50
   ```

2. Verify dependencies:
   ```bash
   bun --version
   node --version
   ```

3. Check permissions:
   ```bash
   ls -la /opt/liora
   ```

### Connection Issues

1. Check firewall:
   ```bash
   sudo ufw status
   ```

2. Verify network:
   ```bash
   ping -c 4 github.com
   ```

## Updating

```bash
cd /opt/liora
git pull origin main
bun install
bun run build
sudo systemctl restart liora
```

## Uninstallation

```bash
sudo systemctl stop liora
sudo systemctl disable liora
sudo rm /etc/systemd/system/liora.service
sudo rm -rf /opt/liora
```

---

For more help, visit [GitHub Issues](https://github.com/naruyaizumi/liora/issues)
