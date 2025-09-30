> [!Warning]
> Its recommended you use snapchat [v12.33.1.19](https://www.apkmirror.com/apk/snap-inc/snapchat/snapchat-12-33-1-19-release/) or below 

# Rooted Devices
## Requirements
- Rooted Using [Magisk](https://github.com/topjohnwu/Magisk) Or [KernelSU](https://github.com/tiann/KernelSU).
- [JingMatrix/LSPosed](https://github.com/JingMatrix/LSPosed) installed and fully functional.
- An `arm64-v8a` or `armeabi-v7a` device.

## Installation Guide
1. Install the SE Extended APK from either the [Actions](https://github.com/bocajthomas/SE-Extended/actions/workflows/debug.yml) or our [CI Builds](https://t.me/SE_Extended_CI)  channel on telegram
2. Make sure snapchat is **NOT** in scope
3. Open Snapchat & Login (After login follow step 4)
4. Turn on the module in LSPosed and make sure Snapchat is in scope.
5. Force Stop Snapchat.

# Unrooted Devices
### Installation Guide
1. Install the SE Extended APK from either the [Actions](https://github.com/bocajthomas/SE-Extended/actions/workflows/debug.yml) or our [CI Builds](https://t.me/SE_Extended_CI) channel on telegram
2. Install The Snapchat PrePatch APK from ether the [PrePatch Repository](https://github.com/SE-Extended/PrePatch/releases) or our [PrePatch](https://t.me/SE_Extended_PrePatch) channel on telegram
3. Open SE Extended & Go to settings via the home page
4. Turn on `Test Mode` found in settings then debug (ONLY for v12.33.1.19 or below, enabling this on versions higher will cause Temp locks & Bans)
5. Login into Snapchat
6. After login you MUST disable Test Mode.

<details closed>
  <summary> Alternative: Manual Patching</summary>

### Requirements
- Install The latest debug Manager APK from [JingMatrix/LSPatch](https://github.com/JingMatrix/LSPatch/actions)
- Download [v12.33.1.19](https://www.apkmirror.com/apk/snap-inc/snapchat/snapchat-12-33-1-19-release/) or below 
- Install the SE Extended APK from either the [Actions](https://github.com/bocajthomas/SE-Extended/actions/workflows/debug.yml) or our [CI Builds](https://t.me/SE_Extended_CI) channel on telegram

### LSPatch Setup Guide
1. Open `LSPatch`
2. Press The `Manage` Tab
3. Press The `+` Button
4. You should now see a popup saying `Select storage directory`
5. Press `OK`
6. Go to your root directory
8. Make a folder called `Patched Apks`
9. Go into the folder called `Patched Apks`
10. Press `USE THIS FOLDER`
11. Press `ALLOW`

You are now all set up and ready to start patching.

### Patching Guide
1. Open `LSPatch` (It Should Say Shizuku Is Not Running This Is Fine)
2. Press the `Manage` tab
3. Press the `+` button
4. Press the `Select apk(s) from storage` option
5. Find the `Snapchat.apk (com.snapchat.android...)` file in your downloads folder.
6. You should now see `New Patch`  
7. Press the `Integrated` option
8. Press `Embed Modules`
9. Press the `Select an installed app` option
10. Find and press `SE Extended`
11. Press the bigger `✓` button
12. Press `Start Patch`
13. Once `LSPatch` has patched snapchat, Open your main files app
14. Go into the folder named `Patched Apks`
15. Press the newly patched snapchat Apk file
16. Press `Install`
</details>