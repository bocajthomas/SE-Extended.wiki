# Table of Context
- [Cant Add, Remove, Block Friends | Manage Music | Change Names](#cant-add-remove-block-friends--manage-music--change-names)
- [Fix "App Not Installed" (Conflicting Package Error)](#fix-app-not-installed-conflicting-package-error)
 

## Cant Add, Remove, Block Friends | Manage Music | Change Names 
This is due to the `Anti detection` methods added by upstream commits [rhunk/SnapEnhance](https://github.com/rhunk/SnapEnhance)
  
### Rooted Devices
1. Open `LSPosed`
2. Press `Modules` page
3. Press `SE Extended`
4. Disable `SE Extended`
5. Then `Force Stop` then open Snapchat
6. Now add, remove, block friends | manage music | change names 
7. Open `LSPosed`
8. Press `Modules` page
9. Press `SE Extended`
10. Enable `SE Extended`
11. Then `Force Stop` & Open Snapchat 

### Unrooted Devices
1. Open `NPatch`
2. Press the `Manage` page
3. Press `Snapchat`
4. Press `Module Scope`
5. Unselect `SE Extended` (Make sure SE Extended is not ticked)
6. Force Stop `Snapchat`, Then Open Snapchat
7. Now add, remove, block friends | manage music | change names 
8. Now open `NPatch`
9. Press the `Manage` page
10. Press `Snapchat`
11. Press `Module Scope`
12. Unselect `SE Extended` (Make sure SE Extended is not ticked)
13. Force Stop `Snapchat`, Then open `Snapchat`

## Fix "App Not Installed" (Conflicting Package Error)
Written and submitted by [Feet Licker](https://github.com/jizzmaster420)

This is caused by ether having snapchat on a work profile or you may have accidently clicked `Keep app data` when uninstalling snapchat

### Requirements
- Android 11 or higher (Which is required for wireless debugging without a PC).
- A Wi-Fi Connection
- Terminal App: Use [ADB Shell](https://play.google.com/store/apps/details?id=com.github.standardadb) or [Termux](https://github.com/termux/termux-app/releases/)

### Both Rooted & Unrooted

**Step 1: Terminal Setup**:
- ADB Shell: Open App → Terminal tab → Local Terminal.
- Termux: Type `pkg install android-tools` and press Enter.

**Step 2: Split-Screen Pairing**
1. Open Settings and your Terminal in split-screen (Hold the app icon in the switcher and drag).
2. In Settings, go to Developer Options (tap `Build Number` 7 times to enable).
3. Enable Wireless Debugging and tap the text to enter its menu.
4. Tap `Pair device with pairing code.`
5. In Terminal, type `adb pair [IPADDRESS]:[PORT]` (Use the IP and Port shown on the pairing popup).
6. Enter the 6-digit pairing code when prompted. It should say `Successfully paired.`

**Step 3: Establishing Connection**
1. Close the pairing popup. Look at the main Wireless Debugging screen for the "IP address & Port." (The port number usually changes after pairing).
2. In Terminal, type `adb connect [IPADDRESS]:[PORT]`
3. Type `adb devices` to verify. You should see `[IP]:[PORT] device.`

**Step 4: Force Uninstalling the Conflict**
1. Run the uninstall command `adb uninstall com.snapchat.android`
2. You can now install `Snapchat`.
