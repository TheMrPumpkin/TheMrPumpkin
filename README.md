<div align="center">

# 🎨 Hyprland Rice Replication

![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?style=for-the-badge&logo=hyprland&logoColor=black)
![HyDE](https://img.shields.io/badge/HyDE-installed-89B4FA?style=for-the-badge)
![Catppuccin](https://img.shields.io/badge/Catppuccin-Mocha-CBA6F7?style=for-the-badge&logo=catppuccin&logoColor=white)

**Recreate the desktop from the reference video on top of my existing HyDE setup.**

</div>

---

> [!IMPORTANT]
> **HyDE is ALREADY installed and working on my machine.**
> Do **not** install, reinstall, update or re-run the HyDE installer (`~/HyDE/Scripts/install.sh` or anything similar). Build on top of the existing setup.

## 🎯 Goal

Make my current Hyprland desktop look like the one in the video below: **HyDE + Catppuccin Mocha** with extra customization by *Prawn Balls*.

## 🔗 References

| Resource | Link |
|---|---|
| 🎬 Video | https://www.youtube.com/watch?v=9Xy_fguGDNg |
| 🖼️ Thumbnail | https://i.ytimg.com/vi/9Xy_fguGDNg/maxresdefault.jpg |
| 📦 His dotfiles | https://github.com/PrawnBalls/dotfiles |
| 🧩 HyDE (already installed, reference only) | https://github.com/HyDE-Project/HyDE |

### 📸 Reference screenshots (download and study these first)

| Component | URL |
|---|---|
| Desktop | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Desktop.png |
| Cava + rmpc | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Cava-and-rmpc-Music-Player.png |
| Kitty + fastfetch | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Kitty-Terminal.png |
| Lockscreen | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Lockscreen.png |
| Logout menu | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Logout-shutdown-Options.png |
| Theme select | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Theme-Select.png |
| Wallpaper select | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Wallpaper-Select.png |
| Neovim / LazyVim | https://github.com/PrawnBalls/dotfiles/raw/main/screenshots/Lazyvim.png |

> I attached a screenshot of my current desktop. If any URL above can't be fetched, tell me and I'll attach the image.

## 🖥️ Current State

- **OS / WM:** Arch Linux, Hyprland, HyDE already installed
- **Bar:** Waybar with floating pill modules
  - Left: CPU / RAM, clock
  - Center: workspaces 1–4
  - Right: audio / wifi / mic / network status, tray (Steam, Discord), power button
- **Wallpaper:** Dark Souls style artwork. **Keep it.**
- **Colors:** do not yet match Catppuccin Mocha

## ✨ Target

Match the video across all of these:

- [ ] Catppuccin Mocha colors everywhere
- [ ] Waybar layout and styling (his version)
- [ ] Kitty / Alacritty
- [ ] Cava and Fastfetch
- [ ] Rofi and menus
- [ ] Lockscreen and logout menu
- [ ] *(Optional, ask me first)* Neovim / LazyVim, rmpc / ncmpcpp

## 🛠️ Workflow

1. **Back up first**
   ```bash
   cp -r ~/.config ~/.config.backup-$(date +%F)
   ```
2. **Skip all HyDE installation steps.** Start from his customization layer: clone `https://github.com/PrawnBalls/dotfiles` to `~/dotfiles`, then **read** `install.sh` and the folder structure before running anything. Tell me what it would overwrite.
3. **Do not blindly run `install.sh`.** Compare his configs with mine in `~/.config` (waybar, hypr, kitty, alacritty, cava, fastfetch, rofi, zsh/bash, gammastep, nvim). Copy only what is needed for the look, **one component at a time**.
4. **Apply the theme through HyDE's existing theme system** (theme select, `Super+Shift+T` by default) instead of hard-coding colors. Keep my wallpaper.
5. **Stay in scope.** Don't touch keybinds, monitor settings, input settings or anything outside the visual style, unless his Waybar modules need it. Tell me before installing any package.
6. **Verify visually after each component:** reload it (`hyprctl reload`, restart waybar), take a screenshot with `grim`, compare against the reference and show me before / after.
7. **Ask before anything destructive:** overwriting, deleting, installing packages.

## ✅ Definition of Done

- Desktop, bar, terminal and menus visually match the reference screenshots
- My wallpaper is unchanged
- HyDE itself was **not** reinstalled
- The backup exists
- You finish with a short summary of what changed and **how to roll back**

---

<div align="center">

*Credit: HyDE Project and Prawn Balls for the original setup.*

</div>
