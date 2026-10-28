# Installing and Playing

Midway Verdant is a libretro core: it runs inside a libretro frontend. The easiest is Emutastic for Linux, which has it built in; RetroArch works too, from the download to a game with a working controller below.

## Emutastic for Linux (the easiest way)

[Emutastic for Linux](https://github.com/codingncaffeine/Emutastic-For-Linux) has the original Xbox built in, running this core (from version 1.9.4).

1. Install Emutastic: from its [releases page](https://github.com/codingncaffeine/Emutastic-For-Linux/releases/latest) (a tarball or a `.deb`), or from the AUR as `emutastic-bin`.
2. *Preferences → System Files*: add your MCPX boot ROM and BIOS under Xbox. The EEPROM and the hard disk are made on the first start.
3. Import your Xbox disc images and play.

The core ships with Emutastic, and is also a downloadable core in *Preferences → Cores* (and in *Download All Recommended*): new versions of Midway Verdant arrive there as updates. Every core option is in *Preferences → Core Options → Midway Verdant*, and the internal resolution and anisotropic filtering are in the in-game overlay too.

## What you need

| | |
|---|---|
| The core | `midway_verdant_libretro-linux-x86_64.zip` from the [releases page](https://github.com/codingncaffeine/Midway-Verdant/releases/latest). One self-contained file; it runs on any x86-64 distribution with glibc 2.27 or newer (2018 on). Nothing else to install. |
| Your console's firmware | The 512-byte MCPX boot ROM and the flash BIOS (256 KiB, 512 KiB or 1 MiB), dumped from your own console. They are found by size, whatever they are named. |
| Games | Disc images: XISO or full dumps (Redump layout), also FAT32 copies split into `NAME.1.iso`, `NAME.2.iso`, ... |
| The PC | An x86-64 CPU with hardware virtualization (Intel VT-x or AMD-V), switched on in the firmware setup; a GPU with a Vulkan 1.1 driver (any current graphics driver). |

Everything else is made on the first start: the EEPROM is generated from the BIOS's own kernel and saved as `eeprom.bin`, and a blank retail-layout hard disk is created as `xbox_hdd.raw` (sparse: almost no space until games write to it). A hard-disk image of your own can be used instead: a raw image of 8 GB or more in the same folder (convert a qcow2 one with `qemu-img convert -O raw xbox_hdd.qcow2 xbox_hdd.raw`).

## RetroArch, step by step

1. **Install the core.** *Main Menu → Load Core → Install or Restore a Core*, pick `midway_verdant_libretro.so` from the unzipped download. Copy `midway_verdant_libretro.info` into RetroArch's core-info folder (*Settings → Directory → Core Info*) so the core shows its name and firmware list.
2. **Add the firmware.** Make a folder named `midway-verdant` inside RetroArch's System folder (*Settings → Directory → System/BIOS*) and put the MCPX ROM and the BIOS in it.
3. **Video driver: Vulkan.** *Settings → Drivers → Video* → `vulkan`, restart RetroArch. The core always draws with Vulkan; with RetroArch on Vulkan as well, each frame is handed over on the GPU. Under another driver it still runs, but every frame is copied back through the CPU, which costs speed at the higher internal resolutions.
4. **Play.** *Load Content*, pick a disc image, choose *Midway Verdant*. The console's boot animation plays first, then the game.
5. **Settings.** *Quick Menu → Core Options*: the internal resolution (1x to 6x, changed while the game runs), the audio mode, anisotropic filtering, and the rest below.
6. **A playlist (optional).** RetroArch's *Scan Directory* needs its game databases and cannot tell Xbox disc images apart by them. Use *Import Content → Manual Scan*: your games folder as the *Content Directory*, *System Name* "Microsoft - Xbox", *Default Core* "Midway Verdant", then *Start Scan*.

The usual folders:

| RetroArch from | Cores | Core info | System (BIOS) |
|---|---|---|---|
| your distribution's package, the AUR, or your own build | `~/.config/retroarch/cores` | `~/.config/retroarch/cores` or `/usr/share/libretro/info` | `~/.config/retroarch/system` |
| Flatpak | `~/.var/app/org.libretro.RetroArch/config/retroarch/cores` | the same folder | `~/.var/app/org.libretro.RetroArch/config/retroarch/system` |

## Controllers

The core gives the console a gamepad on each port, by position: the face buttons as they sit on your pad (the bottom one is the Xbox A), L and R as the White and Black buttons, L2 and R2 as the triggers, Select as Back, both sticks with their clicks.

RetroArch maps a pad by itself only when it has a profile for that model. If your pad does nothing:
- *Main Menu → Online Updater → Update Controller Profiles*, then restart; or bind it once: *Settings → Input → RetroPad Binds → Port 1 Controls → Set All Controls*.
- On a Wayland desktop (KDE Plasma, GNOME): *Settings → Drivers → Input* → `wayland` and *Controller* → `sdl2`, then restart. RetroArch's default pair (`x` and `udev`) can leave a pad detected but deaf; `sdl2` reads it as an Xbox controller.

## Core options

| Option | Values |
|---|---|
| CPU | fast (hardware virtualization) · accurate (the reference interpreter; not play speed) |
| Internal resolution | 1x (native) · 2x · 4x · 6x |
| Audio | console (the console's DSP effects, such as reverb) · direct mix (every voice straight to stereo) |
| Shader compiling | in the background (no stutter; a new effect can appear a frame late) · in the frame |
| Anisotropic filtering | off · 2x · 4x · 8x · 16x |
| Disc loading | fast (8x the console's drive) · console speed |
| Run the next frame while the frontend shows this one | enabled (faster, up to a frame more input lag) · disabled |
| Controllers plugged in | 1 to 4 |
| Hard drive | Drive 1 · Drive 2 · Drive 3 (separate `xbox_hdd.raw`, `xbox_hdd_2.raw`, `xbox_hdd_3.raw`) |

## If it does not start

| The core says | What to do |
|---|---|
| hardware virtualization is off or missing (no /dev/kvm) | Switch on Intel VT-x or AMD-V in your PC's firmware setup (often called SVM on AMD boards, and off by default on many), then restart. |
| no permission to use /dev/kvm | Your system keeps `/dev/kvm` to a group: `sudo usermod -aG kvm $USER`, then log out and back in. Current distributions open it to every user, so this is rare. |
| No MCPX boot ROM (a 512-byte file) / No flash image | The firmware is not in `system/midway-verdant/` (check the System folder in *Settings → Directory*). |

The first start of each game compiles its shaders: a stutter or two the first time a scene appears. They are kept in `system/midway-verdant/shader-cache` for the next time.

## Tested

- RetroArch 1.22.2 on Arch Linux (KDE Plasma on Wayland): installed from the menu, first start from an empty folder, picture, sound and a controller (on `sdl2`).
- The release core booted from a first start in containers of Arch, Debian 13, Fedora 44, openSUSE Tumbleweed, Ubuntu 20.04 and Ubuntu 24.04. On Debian 12 and Ubuntu 22.04 it starts, but their software Vulkan driver stalls; not yet tried there with a hardware GPU driver.
- RetroArch from Steam runs cores inside Steam's container, which may not pass `/dev/kvm` through: not tested.

Windows: a build with a hypervisor backend (Windows Hypervisor Platform) is in progress. macOS: not yet.
