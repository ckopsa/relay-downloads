# Relay downloads

Installers for **Relay**, the small app that connects your computer to your relay so your AI
assistant can use the apps on it. Your files stay on your computer.

Get the newest one for your system:

| System | Download |
| - | - |
| Windows | [Relay-Setup-Windows.exe](https://github.com/ckopsa/relay-downloads/releases/latest/download/Relay-Setup-Windows.exe) |
| Mac (Apple Silicon) | [Relay-macOS.dmg](https://github.com/ckopsa/relay-downloads/releases/latest/download/Relay-macOS.dmg) |
| Linux (x86-64) | [Relay-Linux.run](https://github.com/ckopsa/relay-downloads/releases/latest/download/Relay-Linux.run) |

Open it, and it takes you to your relay's site to pair the computer with one click.

## First-run warnings

These builds are not signed yet, so Windows and Mac warn about an unknown developer.

- **Windows:** "Windows protected your PC". Choose **More info**, then **Run anyway**.
- **Mac:** choose **Done**, then open **System Settings**, **Privacy & Security**, and choose
  **Open Anyway**.
- **Linux:** make the file executable first (its Properties, or `chmod +x Relay-Linux.run`), then
  run it.

This repository holds only the installers. They are built automatically from the Relay source.
