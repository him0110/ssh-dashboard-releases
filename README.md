# 💻 SSH Dashboard

**Modern, Secure, Local-First SSH Client for Power Users.**

A modern, **local-first SSH desktop client** built with Electron.  
Designed for developers who want secure, fast, and distraction-free SSH access.


> 🔐 **Your SSH credentials never leave your machine.**  This repository contains **only release binaries**. Source code lives in a private repository.

**Download** the latest version for your platform from the [Releases Page](https://github.com/him0110/ssh-dashboard-releases/releases).

<img width="1861" height="1076" alt="dashboard-overview" src="https://github.com/user-attachments/assets/41d0a1a6-9680-48fd-9b21-0a131ee07e39" />

## 🚀 Key Features

### 🔒 Local-First Security
- **Vault Encryption**: All sensitive data (passwords, keys) is encrypted locally using **AES-256-GCM**.
- **No Cloud Sync**: Your data never leaves your machine. 
- **Secure Storage**: Credentials are stored in an encrypted SQLite database.

### ⚡ High-Performance Terminal
- **WebGL Rendering**: GPU-accelerated terminal rendering for smooth performance at high frame rates.
- **Zero-Latency Typing**: Implements **Speculative Local Echo** (similar to MOSH) to give you instant feedback, even on high-latency connections.
- **Draggable Tabs**: Organize your sessions with a modern, chrome-like tab interface. Drag and drop to reorder.
- **Native Shell Integration**: Open local terminal instances alongside your remote SSH sessions.

<img width="1857" height="1073" alt="terminal-session" src="https://github.com/user-attachments/assets/98de584a-338e-4ca1-91dc-3cf2539eda0c" />
  


### 🖥️ Advanced Host Management
- **Real-Time Stats**: View CPU, RAM, Disk, and Network usage for connected hosts directly on the dashboard cards.
- **Smart Filtering**: Organize hosts with tags and use the powerful search to find servers instantly.
- **Grid & List Views**: Toggle between a visual grid layout and a compact list view for managing large fleets.
- **Import/Export**: detailed JSON backup/restore with encryption support for easy migration.

### 🛠️ Developer Tools
- **Snippet Manager**: Save frequently used commands, supporting variable injection (e.g., `${container_id}`) for dynamic execution.
- **Port Forwarding**: (Coming Soon) Visual Tunnel Manager for establishing local and remote port forwards with one click.
- **SFTP Integration**: (Coming Soon) seamless file transfer capabilities.

## 📥 Download

Go to the **Releases** page to download the latest version:

👉 https://github.com/him0110/ssh-dashboard-releases/releases

| Platform | Format |
|----------|--------|
| **Linux** | `.AppImage`, `.deb` |
| **Windows**| `.exe` |
| **macOS** | `.dmg` (Coming Soon) |

## 📦 Installation

### Linux (Debian/Ubuntu)
```bash
sudo dpkg -i ssh-dashboard_x.x.x_amd64.deb
```

### Linux (AppImage)
```bash
chmod +x SSH-Dashboard-x.x.x.AppImage
./SSH-Dashboard-x.x.x.AppImage
```
