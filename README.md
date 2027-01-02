# Dotfiles

<p align="center">
  <strong>My personal Arch Linux setup, installation scripts, and desktop configurations.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-Arch%20Linux-1793D1?style=flat-square&logo=arch-linux&logoColor=white" alt="Arch Linux">
  <img src="https://img.shields.io/badge/Wayland-Niri-7B68EE?style=flat-square" alt="Niri">
  <img src="https://img.shields.io/badge/Shell-Zsh-89E051?style=flat-square&logo=gnubash&logoColor=white" alt="Zsh">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

---

## Overview

This repository contains my personal Arch Linux dotfiles and an automated post-installation script designed to recreate my desktop environment.

The goal is a clean, minimal, and functional Wayland desktop with a focus on:

- Minimal resource consumption.
- A consistent desktop appearance.
- Efficient keyboard-driven workflows.
- Automated package installation and configuration.
- A customized Niri desktop environment.

These configurations reflect my personal preferences and hardware setup.

## Desktop Environment

| Component | Software |
|---|---|
| Operating System | Arch Linux |
| Window Manager | Niri |
| Display Protocol | Wayland |
| X11 Compatibility | XWayland Satellite |
| Shell | Zsh |
| Terminal | Kitty |
| Application Launcher | Rofi |
| Status Bar | Waybar / Dux Shell |
| Notifications | Mako |
| Screen Locker | Swaylock |
| Wallpaper | Awww |
| Theming | Matugen |
| Greeter | DMS Greeter |
| File Manager | Thunar |

## Features

- **Niri:** Scrollable tiling window management with custom window rules.
- **Dynamic theming:** Matugen-based color configuration.
- **Blur effects:** Background blur and transparency.
- **Custom shell:** Choice between Dux Shell and Waybar.
- **Custom fonts and icons:** Nerd Fonts, Papirus icons, and Bibata cursor.
- **Terminal customization:** Kitty configuration.
- **Application launcher:** Customized Rofi configuration.
- **Automated installation:** Package installation and system configuration through a Bash script.

## Repository Structure

```text
Dotfiles/
├── Home/
│   ├── .config/
│   │   ├── niri/
│   │   ├── waybar/
│   │   ├── kitty/
│   │   ├── rofi/
│   │   ├── mako/
│   │   └── ...
│   ├── .local/
│   ├── .zprofile
│   ├── .zshrc
│   ├── .bashrc
│   └── .vimrc
│
├── setup
├── LICENSE
└── README.md
```

*The configuration directory contains the desktop and application settings. The installer deploys the contents of `Home/` into your home directory.*

## Installation

**Requirements**

- A working Arch Linux installation.
- Internet connection.
- Git.
- `base-devel` for building AUR packages.
- A regular user account with sudo privileges.

### 1. Clone the repository

```bash
git clone https://github.com/faustpx/Dotfiles.git
cd Dotfiles
```

### 2. Run the installer

```bash
chmod +x setup
./setup
```

### 3. Choose your desktop shell

The installer provides two options:

| Option | Desktop |
|---|---|
| 1 | Dux Shell |
| 2 | Waybar |

The installer will then install the required packages, configure system settings, deploy dotfiles, and configure the login manager.

### 4. Reboot

Once installation finishes:

```bash
reboot
```

Your desktop environment should be ready after reboot.

## What the Installer Does

The `setup` script automates several parts of the installation process:

1. Installs `yay` if it is not already available.
2. Installs packages from official Arch repositories.
3. Installs additional packages from the AUR.
4. Installs the selected desktop shell.
5. Configures keyboard layouts (French and Arabic).
6. Configures system environment variables.
7. Sets up the Papirus icon theme.
8. Rebuilds the font cache.
9. Enables the UFW firewall.
10. Configures CPU boost settings.
11. Sets Zsh as the default shell.
12. Configures the login manager.
13. Copies personal dotfiles into the home directory.

## Important Notes

> **This is my personal configuration, not a universal Arch Linux installer.**

Before running the installation script, keep the following in mind:

- Back up your existing configuration files.
- The installer uses `sudo` for system-level changes.
- Existing files in your home directory may be overwritten by the dotfiles.
- The installer enables UFW and configures Greetd.
- CPU boost is disabled by the installation script.
- Zsh is configured as the default shell.
- Keyboard settings are configured for French and Arabic layouts.
- Review the `setup` script before running it, especially if you have a customized system.

Run the installer as your normal user, **not with `sudo`**.

## Customization

Feel free to explore, modify, and adapt these configurations to your own workflow.

You can selectively copy configurations from `Home/.config/` instead of running the complete installer.

## License

This project is licensed under the [MIT License](LICENSE).

Feel free to use, modify, and adapt these dotfiles.

---

<p align="center">
  <strong>Built and maintained by Faust.</strong>
  <br>
  <a href="https://github.com/faustpx">GitHub Profile</a>
</p>
