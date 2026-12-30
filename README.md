**English** | [日本語](./README.ja.md)

# Beatnik Plugin Manager User Guide

Ver. 0.2.1　updated: 2026-12-31

---

## About Beatnik Plugin Manager

Beatnik Plugin Manager is a desktop application for centrally managing plugins, DAWs, plugin managers, and vendor information used in computer-based music production (DTM).

Spending time managing music software takes away from making music—I wanted to devote all that time to composing and arranging. That led me to build an automated setup on my own PC, and I realized turning it into a desktop app could help other music producers as well. It brings together the features and interface I personally want as a musician.

This app is currently in **β (beta)**.  
Features and screen layouts may change in future updates.

While individual support is not provided, the app is **free** to use.

Feedback and impressions are always encouraging.  
There is no dedicated support channel at this time, so please feel free to leave a comment on note:

note/soundws/βリリース｜Beatnik Plugin Manager  
https://note.com/soundws/n/nd129078ac206

I hope this app helps make your music production life even more enjoyable.

2026-12-27 @soundws

---

## 1. What This App Can and Cannot Do

### What it can do
- **Auto-detect plugins and applications**: Scans your PC to detect installed plugins and music applications.
- **Check for updates**: Retrieves update information for your registered products.
- **Organize missing plugins**: Automatically detects plugins whose files are no longer found due to uninstallation or moving, and automatically restores them when reinstalled.
- **Check storage space and PC specs**: View your PC's specifications and remaining storage capacity.
- **Launch apps and open URLs**: Launch DAWs and plugin managers, open product web pages, and open installation folders.
- **Background scheduled execution**: Even when the app is closed, automatically runs "Update Check" and "PC Scan" on your chosen schedule and notifies you only when changes are found.

### What it cannot do
- **Install, update, or uninstall plugins and applications**  
This app handles information only. It never modifies or deletes your actual files or folders.  
Even if you erase a record inside this app, only the managed record is erased—the actual plugin on your PC is never removed.

Please perform installations, updates, and uninstallations yourself.  
The app provides quick buttons to open the relevant managers, websites, and folders to make that process easy.

---

## 2. System Requirements, Installation, Launch & Uninstallation

### System Requirements
- Windows 10 / 11 (64-bit)

### Installation & Launch
1. Download the executable file (`.exe`) from the [Downloads page (Latest)](https://github.com/soundws77/beatnik-plugin-manager-releases/releases/latest).
2. Place it in any folder and double-click to launch.

> If Windows displays "Windows protected your PC" on first launch, review the details and click **"More info" → "Run anyway"**.

### Uninstallation
This app only requires two things to run: the executable file (`.exe`) and the data folder.  
Simply deleting both completes uninstallation.

- Default data folder: `%APPDATA%\beatnik-plugin-manager\data`

---

## 3. Getting Started

Click the buttons at the bottom-left of the app:

1. **Run "PC Scan"**: Automatically detects plugins and DAWs on your PC so you can choose which items to register.
2. **Run "Update Check"**: Fetches the latest information for your registered plugins and vendors to check for available updates.
3. **Review updates**: Check the candidates listed on the Updates screen, and install or update via the official website or plugin manager as needed.

This is the **simplest** and most **everyday** workflow.  
If you enable background scheduled execution, you don't even need to run steps 1 and 2 manually.  
Whenever you receive a notification, after installing or removing software, or whenever it crosses your mind, simply open the app to jump straight into what needs doing—nothing you need to memorize.

---

## 4. Screens and Features

### Screen Overview
- **Dashboard**: Overview / total counts, pinned plugins & apps, recent updates and scan history, and remaining storage space.
- **Plugins**: Plugin list / status management via Main (with Show hidden toggle, Planned badge, and Trial tag), Trash, and Missing tabs.
- **Applications**: DAWs, plugin managers, and other applications / status management via Main (with Show hidden toggle and Planned badge), Trash, and Missing tabs.
- **Vendors**: Vendor list / official websites and URLs / status management via Main (with Show hidden toggle) and Trash tabs.
- **Updates**: List of external update information retrieved for products in Main / review and completion actions.
- **Scan History**: History of local PC changes detected by PC Scan (installations, version updates, missing files, automatic erasure from Trash, etc.).
- **PC**: PC specifications (including system language) and free storage space.
- **Settings**: Background scheduled checks, startup automation, plugin folders, retention period, data management, and reset.
- **User Guide**: Displays this guide.

### Main / Trash / Missing Tabs (and Show Hidden Toggle)
- **Main**: Contains all products you currently manage (including hidden items, manually added "Planned" items, and items tagged "Trial"). Update checks run for all items in Main.
  - **Show hidden (toggle)**: Hide legacy or rarely used items from the Main list without dropping them from scans or update checks. Turn on **"Show hidden"** in the sort bar to view them and click **"Show"** to return them anytime.
  - **Planned badge**: Shown on manually registered items that are not yet installed. Once PC Scan detects the actual file, they automatically switch to "Installed".
  - **Trial tag**: A preset tag is available to identify trial or evaluation products.
- **Missing**: Products whose actual files were not found during the latest scan automatically move here. Once reinstalled and rescanned, they automatically return to "Main". In the confirmation dialog, check only the items whose data may be erased—unchecked items stay in "Missing" for continued tracking (plugin managers with remaining linked plugins cannot be erased and remain in "Missing").
- **Trash**: Place for items you no longer want to use or want to exclude from management while leaving files on your PC. Items unchecked in the PC Scan detection modal also go here and are excluded from re-detection and update checks.
  - **Auto-erase vs. manual erase**: Items with local files are automatically erased after uninstallation is detected. Only standalone items that never had a local file or child items can be erased manually.
  - **Parent-child rules**: Vendors, plugin managers, and bundle parents with remaining child items cannot be moved to Trash alone (they can be moved together with all children after confirmation). Restoring a child from Trash automatically restores any trashed parent back to Main.

### Search Box & Sorting
Filters the displayed list by keyword in real time as you type each character, so you can quickly narrow down by partial name or related terms. Use the selector at the top-right to sort by Updated Date, Registered Date, or Rating.

### Flat List and Tree View
Use the selector at the top-right of the Plugins ("Main" tab) screen to switch between **Flat List** and **Tree View**. Tree View is helpful for grouping parent products together with their expansion libraries or bundle children.

### Adding Vendors & Auto-Fetching Official Site Info
When adding or editing a vendor, enter the vendor name and official website URL, then click **"Fetch Info"** to automatically fill in related plugin manager and download page URLs.

### Adding Scan Folders
Standard OS plugin folders and major DAW configuration folders (REAPER / Studio One・Fender Studio Pro / Cubase・Nuendo) are detected and scanned automatically. If products in custom folders or expansion libraries are not detected, add those folders under **Settings → Plugin Folders**.

### Changing Data Folder & Backups
- All registered data is stored locally in the data folder on your PC.
- You can view or change the storage location in **Settings**.
  - Default data folder: `%APPDATA%\beatnik-plugin-manager\data` (`C:\Users\<username>\AppData\Roaming\beatnik-plugin-manager\data`)

---

## 5. Privacy and Internet Communication

- **All data stays on your PC**
  - Your plugin list, serial numbers, notes, ratings, and PC environment details are stored exclusively on your own PC and are never sent to the developer or external servers.
  - No analytics or usage telemetry is collected.
- **When internet access occurs**
  - Internet connections occur only when you run **"Update Check"** or **"Fetch Info"**, during scheduled background runs when enabled, or when you open links such as **"Product Page"**.
  - Update information for major vendors is retrieved from a daily-updated public feed to keep checks fast while minimizing unnecessary load on vendor websites.

---

## 6. Frequently Asked Questions (FAQ)

### Q. Updates for some vendors are not detected automatically
Depending on a vendor's security settings or access restrictions, automatic retrieval may not be possible. For those vendors, please check directly via the **"Product Page"** button or by launching the vendor's plugin manager.

### Q. A plugin I installed does not appear in scan results
1. Check whether it has been moved to the **"Trash"** tab, or hidden in the **"Main"** tab (enable **"Show hidden"**).
2. Built-in DAW plugins, sample libraries without standalone plugin files, or expansion packs may not be automatically detected. Please add them manually (or link them under a parent plugin).

### Q. Can I migrate my data when switching to a new PC?
Yes, you can copy your data folder to the new PC. Alternatively, once you finish installing your software on the new PC, simply running **PC Scan** lets you start fresh with your current environment.

---

## 7. Disclaimer & Trademarks

- This software is provided "as is", without warranty of completeness or accuracy. The developer assumes no responsibility for any damages arising from the use of this software.
- This app is an unofficial tool unrelated to any plugin vendor or DAW manufacturer. All product names, company names, and service names mentioned (VST, Audio Units, AAX, Studio One, Waves, Native Instruments, Universal Audio, etc.) are trademarks or registered trademarks of their respective owners.
- Please follow each vendor's official terms and tools when downloading, updating, or authorizing plugins.
