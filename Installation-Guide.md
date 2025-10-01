> [!Warning]
> Its recommended you use snapchat [v12.33.1.19](https://www.apkmirror.com/apk/snap-inc/snapchat/snapchat-12-33-1-19-release/) or below <br>
> Do **NOT** login until you have followed the `Login Guide (Anti Detection)`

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
## Requirements
- Download the NPatch release from [7723mod/NPatch](https://github.com/7723mod/NPatch/actions/runs/17649643761) then unzip & install the release apk (Thanks to [t.me/Hry_pvt](https://t.me/Hry_pvt) for APK Version)
- Download Snapchat [v12.33.1.19](https://www.apkmirror.com/apk/snap-inc/snapchat/snapchat-12-33-1-19-release/) or below 
- Download & Install the SE Extended APK from either the [Actions](https://github.com/bocajthomas/SE-Extended/actions/workflows/debug.yml) or our [CI Builds](https://t.me/SE_Extended_CI) channel on telegram

## Installation Guide
### NPatch Setup Guide
1. Open `NPatch`
2. Press The `Manage` page
3. Press The `+` Button
4. You should now see a popup saying `Select storage directory`
5. Press `OK`
6. Go to your root directory
8. Make a folder called `Patched Apks`
9. Go into the folder called `Patched Apks`
10. Press `USE THIS FOLDER`
11. Press `ALLOW`

### Patching Guide (Local Mode ONLY)
1. Open `NPatch` (It Should Say Shizuku Is Not Running This Is Fine)
2. Press the `Manage` tab
3. Press the `+` button
4. Press the `Select apk(s) from storage` option
5. Find the `Snapchat.apk (com.snapchat.android...)` file in your downloads folder.
6. You should now see `New Patch`  
7. Press the `Local` option
8. Press `Start Patch`
9. Now Head over to your `Patched Apks` folder (you should now see com.snapchat.android..-lspacthed.apk)
10. Tap & Install the `Patched APK file`
11. You are now all set up, please follow the `Login (Anti Detection) Guide`

### Login Guide (Anti Detection)
To Login into Snapchat there are a few steps required to successfully bypass detection's, follow each step carefully
1. Open `NPatch`
2. Press the `Manage` page
3. Press Snapchat (it should say `Local`)
4. Press `Module Scope` 
5. Make Sure `SE Extended` is not `Ticked`
6. Open `Snapchat` then close `Snapchat` (From recents apps too)
7. Hold down on `Snapchat` then press (i) 
8. You should now be in `App info` page for `Snapchat` 
9. Press `Force Stop`
10. Now open `Snapchat` & Login (Only When you have logged into snapchat follow step `11., 12., etc`)
11. Open `NPatch` 
12. Press the `Manage` page
13. Press `Snapchat` (it should say `Local`)
14. Press `Module Scope` 
15. Make Sure `SE Extended` is `Ticked`
16. Now `Force Stop` snapchat
17. Done, Read [Cant Add, Remove, Block Friends | Manage Music | Change Names](https://github.com/bocajthomas/SE-Extended/wiki/Troubleshooting/#cant-add-remove-block-friends--manage-music--change-names) for the fix