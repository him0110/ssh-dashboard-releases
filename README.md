# SSH Dashboard

A modern, **local-first SSH desktop client** built with Electron.  
Designed for developers who want secure, fast, and distraction-free SSH access.

> 🔐 **Your SSH credentials never leave your machine.**  
> This repository contains **only release binaries**. Source code lives in a private repository.

---

## 🚀 Downloads

Go to the **Releases** page to download the latest version:

👉 https://github.com/him0110/ssh-dashboard-releases/releases

### Available Builds
- **Linux**
  - `.deb` (Ubuntu / Debian)
  - `.AppImage` (Universal)
- **Windows**
  - `.exe` installer

> macOS builds are planned.

---

## ✨ Features

- **Local-first Security**
  - All data stored locally (SQLite)
  - Secrets encrypted using **AES-256-GCM**
- **SSH Client**
  - Manage and connect to multiple hosts
  - Fast, reliable connections
- **Modern UI**
  - Built with **React + TailwindCSS**
- **Offline by Design**
  - No cloud sync
  - No telemetry
  - No external servers

---

## 🧱 Architecture Overview

- **Electron Main Process**
  - SSH connections (`ssh2`)
  - Encryption & secure storage
  - File system access
- **Renderer**
  - React-based UI
  - Secure IPC via `contextBridge`
- **Security Defaults**
  - `nodeIntegration: false`
  - `contextIsolation: true`
  - Secrets are never exposed to the UI in plain text

---

## 🔐 Security Model

- Credentials are encrypted **at rest**
- Encryption keys never leave the local machine
- App runs completely offline after installation
- No background services or network calls outside SSH

---

## 🛠 Installation Notes

### Linux (.deb)
```bash
sudo dpkg -i ssh-dashboard_*.deb
