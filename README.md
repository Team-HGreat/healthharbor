# HGreat's HealthHarbor

Keeps your Windows PC healthy – updates, cleanup and optimisation in one place, and optionally updates for your Linux server too.
User interface in English, German, Spanish, French and Italian.

*Formerly UpdateHarbor. Version 2.0 merges UpdateHarbor and CleanHarbor – your settings, servers and SSH key are taken over automatically.*

- **Cockpit** – health score 0–100 with four part scores (security, performance, storage, hardware), the three steps that help most and how many points each brings, score history
- **Updates** – programs via winget, Windows Update including firmware/BIOS, a separate drivers card (new and installed drivers with version and date; NVIDIA, AMD and Intel drivers directly from the manufacturer; update tools of many brands such as MSI, Corsair, Logitech or Razer), all Harbor apps (new ones appear by themselves), problem devices; hide entries you don't want to update
- **Server (optional)** – over SSH: system packages (apt, security updates marked, `omv-upgrade` on OpenMediaVault), Docker containers, firmware via fwupd, reboot needed
- **Quick clean** – temporary files, Recycle Bin, browser caches, thumbnails, crash reports – without administrator rights
- **Junk files** – also Windows Update leftovers, Delivery Optimization, system logs, Windows.old, old components (DISM); optional restore point first
- **Large files, old downloads, duplicates** – found by content, moved to the Recycle Bin only
- **Registry** – only entries whose program or file is verifiably missing; every key is backed up as `.reg` first and can be restored
- **Programs** – search and sort, see which ones you haven't used for months, uninstall with the vendor's uninstaller; startup items on/off; remove preinstalled Store apps
- **Optimisation** – power plan, TRIM, hibernation, Game Mode, GPU scheduling, Storage Sense, antivirus, monitor refresh rate, RAM speed (XMP/EXPO) and channels, drive health, full hardware details (copy as text)
- **BIOS / UEFI** – read only: XMP/EXPO, Resizable BAR, Secure Boot, TPM, CSM, virtualisation, BIOS version – with step-by-step instructions for your motherboard vendor and a "Restart into BIOS" button
- **Security** – firewall, drive encryption, User Account Control, Remote Desktop, virus scan with Microsoft Defender at the push of a button, browser extensions that can read all websites
- **Repair** – check system files (DISM/SFC), check the drive, rebuild icons – plus crashes of the last 30 days with the likely cause
- **Tips & tricks** – 20 performance tips, those that fit your PC first, and six popular myths that do not help
- **Privacy** – ads, suggestions and telemetry switches
- **Drivers & boot** – boot time history, what slows down boot, old unused driver packages
- **History and reminder** – how much was freed per month; optional reminder after N days (only above 300 MB)
- **Start animation** – a heart rises from the harbour and becomes the logo, with sound; both can be switched off in the settings
- Nothing is ever installed or deleted automatically – you always see the list first and confirm.

Part of the Harbor family: [TuneHarbor](https://github.com/Team-HGreat/tuneharbor) · [RiffHarbor](https://github.com/Team-HGreat/riffharbor) · [ShellHarbor](https://github.com/Team-HGreat/shellharbor) · [DataHarbor](https://github.com/Team-HGreat/dataharbor) · [DokuHarbor](https://github.com/Team-HGreat/dokuharbor) · [MediaHarbor](https://github.com/Team-HGreat/mediaharbor) · [SensorHarbor](https://github.com/Team-HGreat/sensorharbor)

## Download

Windows 10/11: [Releases](https://github.com/Team-HGreat/healthharbor/releases) – `HealthHarbor-Setup-x.y.z.exe` (updates itself automatically, replaces an installed UpdateHarbor) or `HealthHarbor-Portable-x.y.z.exe`.

The setup is not signed yet, so Windows SmartScreen may warn the first time ("More info" › "Run anyway").

## Server check

*Settings › Server*: add your server, create the key and transfer it once with your password (the password is never stored). Actions that need root ask for the `sudo` password each time – it is passed for that one command only.

## Disclaimer

Provided "as is", without warranty. Driver, firmware and BIOS updates, server updates, deleting files, registry entries, drivers and programs, and changing Windows or BIOS settings can damage your system or destroy data – make a backup first. Contains AI-generated elements. For private, non-commercial use only.

Like it? [Donate via PayPal](https://paypal.me/TeamHGreat) ♥

© 2026 Team HGreat
