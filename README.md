# BruteClear

A minimalist terminal cleaner written in **Lua** (executable via Shell).

## Utilities
* **Bottom-anchored prompt:** Keeps your typing line at the bottom of the screen, right above the virtual keyboard on mobile devices (ideal for **Termux** and **Kali NetHunter**).
* **Universal compatibility:** Works across any terminal emulator or SSH session.
* **Lightweight:** Zero external libraries and instant execution.

## Requirements
You only need the **Lua** interpreter installed on your system:

* **Termux:**
  ```bash
  pkg install lua54
  ```
* **Kali Linux / NetHunter / Ubuntu / Debian:**
  ```bash
  sudo apt update && sudo apt install lua5.4
  ```

## Installation

### On Termux (Android)
```bash
curl -sL https://raw.githubusercontent.com/magnesiumv2/Terminal-cmds-Kali-Linux-termux-Nethunter-/refs/heads/main/bruteclear -o \(PREFIX/bin/bruteclear && chmod +x\)PREFIX/bin/bruteclear
```

### On Kali Linux / NetHunter / Ubuntu / Debian
```bash
sudo curl -sL https://raw.githubusercontent.com/magnesiumv2/Terminal-cmds-Kali-Linux-termux-Nethunter-/refs/heads/main/bruteclear -o /usr/local/bin/bruteclear && sudo chmod +x /usr/local/bin/bruteclear
```

### Direct Download Only
```bash
curl -O https://raw.githubusercontent.com/magnesiumv2/Terminal-cmds-Kali-Linux-termux-Nethunter-/refs/heads/main/bruteclear
```

## Usage
```bash
bruteclear
```
