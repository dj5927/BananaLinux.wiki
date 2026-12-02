# 🍌 BananaOS Korean Edition User Guide

This is the Korean-localized and enhanced edition of BananaOS for the **Anbernic RG DS and RG DS Plus**. This guide walks you through setup, per-game options, FileHub, and more.

[한국어판](https://github.com/dj5927/BananaLinux/wiki) · [Download the stable release](https://github.com/dj5927/BananaLinux/releases/latest) · [Release history](https://github.com/dj5927/BananaLinux/releases) · [v93 test release](https://github.com/dj5927/BananaLinux/releases/tag/v0.5.3.6.93)

| I want to… | Go to |
| --- | --- |
| Install BananaOS or update over Wi-Fi | [Installation and updates](#01-installation-and-updates) |
| Install to internal eMMC or prepare a game SD card | [Install to eMMC](#09-install-to-emmc) · [SD cards and PC connections](#10-sd-cards-and-pc-connections) |
| Add ROMs and organize the library | [Supported systems and ROM folders](#02-supported-systems-and-rom-folders) · [System order](#04-system-order-and-visibility) |
| Change defaults or adjust only one game | [Emulator settings](#03-emulator-settings) |
| Download files from NAS, MYBOX, or TeraBox | [FileHub](#05-filehub) |
| Install 3DS updates or DLC | [Nintendo 3DS](#06-nintendo-3ds) |
| Look up shortcuts and handy features | [Handy features](#11-handy-features) |
| Protect saves and fix common problems | [Backups and troubleshooting](#08-backups-and-troubleshooting) |

## 01 Installation and updates

**For a fresh installation or upgrading from v81 or earlier**

1. Download the **full image** (.img.gz) for your device from the [stable Korean Edition release](https://github.com/dj5927/BananaLinux/releases/latest). Images marked `rgds` are for RG DS; `rgds-plus` is for RG DS Plus.
2. **Back up your ROMs, saves, settings, and backups from the SD card to a PC or another drive before flashing.** Flashing erases the selected SD card. Double-check the target drive in your imaging tool.
3. With the device fully off, insert the SD card and turn it on. Once the data partition is ready, set up language and Wi-Fi. To install to internal storage, see [Install to eMMC](#09-install-to-emmc) first.

**For OTA updates from v82 or later**

Connect to Wi-Fi, open **Settings → System → Updates → Check for updates**, download and install the package for your model, then reboot. OTA updates normally keep ROMs, saves, and user settings. Do not turn off the device during installation. To get a test build such as v93, select the test option under **Korean update channel** and check again. For everyday use, the stable release is recommended. For a manual update, leave your model's `.update.tar` intact, put it in `banana/updates`, and select it in the same Updates menu.

Since v83, the image includes the runtimes needed for 3DS, PSP, and Dreamcast. You do not need an internet connection to set up those runtimes on first launch. Supply your own games and BIOS files.

## 02 Supported systems and ROM folders

The paths below start at the root of the **storage that holds your games**. These are the main supported systems. Supported file formats and compatibility vary by game and core.

Systems marked **Test builds** were introduced in [v0.5.3.6.84 test](https://github.com/dj5927/BananaLinux/releases/tag/v0.5.3.6.84). They are not in stable v0.5.3.6.83 and are included in [v0.5.3.6.93 test](https://github.com/dj5927/BananaLinux/releases/tag/v0.5.3.6.93).

| Platform | Folder | Notes |
| --- | --- | --- |
| Nintendo DS | `roms/nds` | BananaDS, SuperDrastic, or DSCore. Choose what works best for each game. |
| Nintendo 3DS | `roms/3ds` | Azahar SA with dual screens. Updates and DLC in CIA format go in a separate folder. |
| GB, GBC, GBA | `roms/gb` · `roms/gbc` · `roms/gba` | Use the folder for the matching system. |
| NES, SNES, Mega Drive, N64 | `roms/nes` · `roms/snes` · `roms/megadrive` · `roms/n64` | Check each system's emulator and display settings. |
| PlayStation, PSP, Dreamcast | `roms/psx` · `roms/psp` · `roms/dreamcast` | DuckStation, PPSSPP, and Flycast-based options. |
| FinalBurn Neo, Game & Watch | `roms/fbneo` · `roms/gameandwatch` | Use the ROM set that matches the core. Game & Watch artwork goes in the `artwork` subfolder. |
| PC Engine, PC Engine CD (**Test builds**) | `roms/pcengine` · `roms/pcenginecd` | Put CD images in the CD folder. A user-supplied System Card BIOS is required and is not included. |
| WonderSwan, Neo Geo Pocket (**Test builds**) | `roms/wonderswan` · `roms/wonderswancolor` · `roms/ngp` · `roms/ngpc` | Color systems have their own folders. |
| MSX, MS-DOS, ScummVM (**Test builds**) | `roms/msx` · `roms/dos` · `roms/scummvm` | DOS and ScummVM support a touch mouse and keyboard on the lower screen. |
| Commodore 64, ZX Spectrum, PICO-8 | `roms/c64` · `roms/zxspectrum` · `roms/pico-8` | File formats vary by platform. |
| EasyRPG, MKXP, ports | `roms/easyrpg` · `roms/mkxp` · `roms/ports` | Setup and required files vary by game and engine. |

Start a folder name with an **underscore** to show it as a folder in the library. For example, `roms/nes/_액션` appears as **액션** (Action). Put `_액션.png` inside it to use the image as its icon. Games in ordinary folders are listed together. Press **SELECT** on the home screen to search across systems.

## 03 Emulator settings

| What you want to change | Where to go |
| --- | --- |
| The default emulator, renderer, or resolution for a system | **Settings → Other systems → Emulators**, then select the system. For DS, you can also use **Settings → Nintendo DS**. |
| The emulator or settings for one game | Highlight the game in the library and press **X**. Available options depend on the system and emulator. |
| Save, load, or adjust the display while playing | In a supported emulator, press **F** (the function button), then choose **Quick settings**, Save, or Load. Follow the shortcuts shown on screen. |

Choose the option to follow the default in per-game settings to use the emulator's defaults again. Some 3DS games enforce settings for compatibility; you cannot change those options. If a game runs slowly, try lowering the internal resolution and turning off demanding filters. Before testing a different emulator, **save using the game's own save feature**. Save states are not guaranteed to work across emulators.

## 04 System order and visibility

Go to **Settings → Display & sound → Shown systems → Reorder systems**. Press **A** to pick up a system, move it with **Up/Down**, press **A** to place it, then press **START** to save. Use **L/R** to jump between pages, or drag a row on the touchscreen. Going back without saving discards your changes. **Favorite systems still appear first** on the home screen, regardless of the manual order.

If a system is missing, check that it is not set to `Hidden` under **Shown systems**. Choose `Always` to show it even when it has no games.

## 05 FileHub

1. From Home, select **Files** and press **X** to open FileHub. The **upper screen** shows folders on the device; the **lower screen** shows external storage such as NAS, MYBOX, and TeraBox. Use **L/R** to switch which screen you control, or use touch on the lower screen.
2. For NAS, use your server's **SMB, SFTP, or FTP-based** connection from the Files/Servers menu. Enter the address, port, shared folder, and account that match your server. For cloud storage, add the provider in FileHub.
3. To avoid typing tokens on the device, save the following UTF-8 text files, each with one line, in `/data/banana/filehub-keys/` on the active data storage. Open the provider's add or sign-in screen, then press **START** to confirm.

| File | What to put on the line |
| --- | --- |
| `naver.txt` | Your MYBOX PAT |
| `terabox.txt` | Your TeraBox NDUS value, or `ndus=value` |

> If the boot SD provides `/data`, the relative path on that card is `banana/filehub-keys`. **If you boot from eMMC, use `/data` on eMMC**, not the game SD card. Token files contain plain text. Do not share them or attach them to bug reports.

Check the destination drive and folder before downloading. Use **Download history** to review completed jobs and their files. Clearing history removes completed records, not the downloaded files. To read a long filename, leave the selection on it briefly and the name will scroll.

### How to find your TeraBox NDUS token

1. In Chrome on your PC, sign in to [TeraBox](https://www.terabox.com/) with **your own account**.
2. Open **F12 → Application → Storage → Cookies**, then select the TeraBox site. Find the cookie named `ndus` and copy only its **Value**. [Chrome's guide to viewing cookies](https://developer.chrome.com/docs/devtools/application/cookies#open)
3. Save just that value on one UTF-8 line in `/data/banana/filehub-keys/terabox.txt` on BananaOS. Create the folder if it is missing. Then open **Files → X (FileHub) → Add TeraBox → START (Save)**. You can also enter the value directly on the device.

> NDUS is a sign-in token. Treat it like a password. Do not share the plain-text key file or screenshots that show the token.

## 06 Nintendo 3DS

> **Per-game installation of updates and DLC was added in the [v93 test release](https://github.com/dj5927/BananaLinux/releases/tag/v0.5.3.6.93).** This menu does not appear in stable v83 or in v92.

1. Update to v93 and reboot. Put ROMs in `roms/3ds` and **supported CIA files** in the automatically created `roms/3ds/updata_dlc` folder. Note the exact spelling: `updata_dlc`. Files in this folder do not appear in the game list.
2. In the **Nintendo 3DS** library, highlight the game, press **X**, and select **Update & DLC**. The installer matches the **title ID**, not the filename, and only offers packages for the matching regional version.
3. When the content is ready to install, press **A**. The same screen shows what's installed, progress, completion, or the reason for failure. Launch the game afterward to verify the update or DLC.

Already installed versions are generally skipped. The original CIA, ROM, saves, and settings are kept. Encrypted CIAs, packages for other regions, installation during gameplay, and device-wide bulk installation are not supported. This menu is for **Nintendo 3DS** (Azahar SA), not the separate **3DS_NATIVE (Pocket Native)** entry.

## 07 Display and controls

- **Dual screens:** DS and 3DS use both panels. Other games can use the lower screen for BananaOS controls when supported.
- **Vertical arcade games:** For FBNeo games that offer vertical layouts, compare the single-screen and dual-screen options. Using both screens hides the lower menu and can be more demanding in some games.
- **DOS and ScummVM:** Choose **Mouse** or **Keyboard** on the lower screen. DOSZ and ZIP are convenient for DOS. For ScummVM, put a `GameName.scummvm` file in the game data folder. If more than one game is detected there, put the relevant game ID on the first line.
- **Gamepad and sticks:** Use **Settings → System → Gamepad Test** to check buttons and sticks. For calibration, release the sticks to measure the center, sweep through the full range including diagonals, adjust the deadzones, and save. An emulator may apply its own deadzone as well.

## 08 Backups and troubleshooting

- **Back up settings:** Use **Back up settings to SD** and **Restore settings from SD** in the System menu. Backing up settings is separate from copying ROMs and saves. Before formatting or reinstalling, copy anything you want to keep to another drive. [Backup coverage and restore steps](https://github.com/dj5927/BananaLinux/blob/v0.5.3.6.93/docs/USERDATA-BACKUP.md)
- **A game is missing:** Check the system folder, file extension, storage connection, and **Shown systems** settings. It is normal for 3DS update and DLC CIA files not to appear in the library.
- **An OTA update is missing:** Check the installed version, Wi-Fi connection, and model. If you are on v81 or earlier, first install a stable full image. If downloading fails, check free space. For manual packages, verify the model and SHA-256 checksum.
- **A 3DS update is not detected:** Check the exact folder spelling, the region of the game and CIA, and that you are on v93 or later. Similar filenames do not matter if the title IDs differ. For diagnostics, check `/run/banana/nintendo-3ds-cia.log`.
- **Reporting a problem:** Include the model, firmware version, emulator, steps to reproduce, and error text. Do not post ROMs, BIOS files, account tokens, or Wi-Fi passwords.

## 09 Install to eMMC

eMMC is the device's **internal storage**. You can keep running BananaOS from SD, or install it to eMMC and use the SD card just for games.

| Situation | What to select | Effect on your data |
| --- | --- | --- |
| Boot from SD to install to eMMC for the first time or rebuild an existing eMMC installation | **Settings → System → Install to eMMC** | **Erases the existing OS and all data on eMMC.** The new A/B system slots are 512 MiB each. |
| Already booted from eMMC and want to reinstall only the current OS version | On the same **Install to eMMC** screen, press **X** and choose **Reinstall OS** | Writes the current version to the other system slot. Keeps user data but overwrites the previous OS in the other slot. Does not resize partitions. |
| Want a newer version without reinstalling | **Settings → System → Updates** | Updates the OS. There is no need to reinstall the entire internal drive. |

### Install to eMMC while booted from SD

1. **Back up your internal data and important SD files to a PC or another drive**, and make sure the battery is sufficiently charged. If coming from v81 or earlier, start with the new full image for your model.
2. Boot from the **BananaOS system SD**. Go to **Settings → System → Install to eMMC**, verify that the target is the internal eMMC, and read both warnings before confirming.
3. Do not power off or remove the SD card until installation is complete. Shut down normally, **remove the BananaOS system SD**, and power on to verify internal boot. Leaving the bootable SD inserted may cause the device to boot from SD again.
4. After confirming internal boot, power off, insert your **game SD**, and turn the device back on. If an existing game SD is recognized, you do not need to format it. Only missing standard folders are created.

**Where are my files saved?** When booting from eMMC, the OS, accounts, and emulator settings stay on internal storage. When a game SD is connected, ROMs, BIOS files, saves, save states, screenshots, and Store data generally use that card. **Back up settings to SD** backs up settings and user themes; it does not make a second copy of games or saves already on the SD card.

More details: [Installing to eMMC](https://github.com/dj5927/BananaLinux/blob/v0.5.3.6.93/docs/EMMC-INSTALL.md) · [Reinstalling the current OS](https://github.com/dj5927/BananaLinux/blob/v0.5.3.6.93/docs/EMMC-REINSTALL.md) · [What settings backup includes](https://github.com/dj5927/BananaLinux/blob/v0.5.3.6.93/docs/USERDATA-BACKUP.md)

## 10 SD cards and PC connections

- **Format an SD card:** Boot from internal eMMC, then open **Settings → System → Format SD card** and choose FAT32, exFAT, or NTFS. **This erases the entire selected SD card and its existing partitions.** For individual files over 4 GiB, use exFAT or NTFS instead of FAT32. Standard game folders are created after formatting. [NTFS game SD guide](https://github.com/dj5927/BananaLinux/blob/v0.5.3.6.93/docs/NTFS-SD.md)
- **Copy files from a PC:** Connect both devices to the same local network and use **Settings → Network → File sharing**. For SFTP, enable **Settings → Network → SSH / SFTP** and secure the account. Sending files to the handheld from a PC is separate from connecting to a NAS from FileHub.
- **Send photos or small files:** Install **Bshare** from the App Store and use it with a LocalSend-compatible device on the same local network. Do not remove the SD card while files are being transferred or saved.

## 11 Handy features

- **Check DSCore speed:** Press **F + L1** to toggle the speed display. **100%** means normal emulation speed; it is not the game's own frame rate. If the picture looks rough or performance drops, try adjusting the internal resolution, integer scaling, or shader one at a time.
- **3DS save slots:** In **test releases from v90 onward**, a successful save-state or load-state operation returns you straight to the game. The menu stays open if a slot is empty or the operation fails. In-game saves are separate from emulator save states.
- **Ports:** Install **PortMaster** from the App Store. When available, highlight a game in the port library and press **X → Graphics driver** to select Panfrost or Mali for that game. Changes apply on the next launch.
- **Run first-time setup again:** Use **Settings → System → First-time setup** to revisit language, Wi-Fi, and other initial choices. Use **Display & sound** for themes, brightness, and colors, and **Sleep & power** for lid and sleep behavior.
- **Go back one version:** **Settings → System → Previous version** boots the previous OS if it remains in the other system slot. This does not restore ROM or save backups.

---

Original project: [JorreFog/BananaLinux](https://github.com/JorreFog/BananaLinux) · [Korean Edition releases and changelog](https://github.com/dj5927/BananaLinux/releases)
