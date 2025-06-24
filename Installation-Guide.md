# 🛠️ SE-Extended Installation Guide



## 1\. Important Info to Know (Read First\!)

  * **Follow this guide exactly.** Don't skip any steps.
  * **Precaution:** ⚠️ **DO NOT ADD/ACCEPT ANY FRIENDS THROUGH THE APP** once you have SE-Extended installed and set up with Snapchat. Adding friends through the Snapchat app may result in a ban as per several reports. A workaround: Open Snapchat web on your browser and then click on the three dots menu on the top right corner and select "Desktop Site". Now login and add friends **only through the web**.
  * If you want to create a new account, create it on stock Snapchat (Play Store version) and then login with it on the patched version.
  * **Snapchat v12.33.1.19:** Newer Snapchat versions have security features that can lead to bans with SE-Extended. We'll use `v12.33.1.19` in this guide.
  * **Snap Integrity Fix (SIF):** A bypass for newer Snapchat security exists but is still in testing and not yet publicly released.


-----

## 2\. Installation Guides

### For Non-Rooted Devices

1.  **Uninstall everything:** Remove any existing SE-Extended, Snapchat, and Lspatch.

2.  **Download and install Lspatch (manager.apk):** [Link](https://github.com/JingMatrix/LSPatch/releases/)

3.  **Download and set up Shizuku:** Get it from the [Play Store](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api). Open it and follow its in-app instructions to set it up.

4.  **Authorize Lspatch in Shizuku:** In the Shizuku app, go to "Authorized (0) Applications" and authorize Lspatch.

5.  **Download Snapchat v12.33.1.19 APK:** [Link](https://www.apkmirror.com/apk/snap-inc/snapchat/snapchat-12-33-1-19-release/snapchat-12-33-1-19-2-android-apk-download/) **DO NOT INSTALL IT YET.**

6.  **Check your device's architecture (ARMv8 or ARMv7):** Download "Inware" from the [Play Store](https://play.google.com/store/apps/details?id=com.evo.inware). Open it, go to the "Hardware" tab, and check "Supported ABIs." If it shows `ARMv8` (or both), download the ARMv8 version in the next step. If it only shows `ARMv7`, download the ARMv7 version.

7.  **Download SE-Extended APK:** Get the correct ARMv8 or ARMv7 ZIP file [here](https://nightly.link/bocajthomas/SE-Extended/actions/runs/13379459049). Extract the APK. **DO NOT INSTALL IT YET.**

8.  Open Lspatch. You should see "Shizuku service connected" on the home screen.

9.  Go to "Manage Apps" (the apps icon) in Lspatch.

10. Tap the Plus (+) icon.

11. Choose where to save your patched APK.

12. A "New Patch..." dialog will appear. Select "Patch APK(s) from Storage."

13. Choose the Snapchat `v12.33.1.19` APK you downloaded earlier.

14. Select "Integrated mode."

15. Choose "embed modules" and select the SE-Extended APK.

16. Tap "Start patch."

17. Install the Snapchat APK when prompted. **DO NOT OPEN IT YET.**

18. Install the SE-Extended APK.

19. Open SE-Extended and set it up.

20. During setup, select "I don't want to use this solution" (refer to Last point of Important Info).

21. After setup, open Snapchat and try to log in.

22. **Login Error Fix (If needed):** If you see "Your account has been temporarily disabled...", do this exactly:

      * Do not press back.
      * Close Snapchat completely (remove from recents).
      * Go to Snapchat's App Info and Force Stop it.
      * Open Snapchat again and try to log in. It should work.
-----

### ⚠️ Please note:

1. **Snapchat v12.33.1.19 Bug:** Bitmoji and Search icons might not open directly. Go to the "Camera" or "Maps" section first, then open Bitmoji or Search.

2. Since this is an older Snapchat version, some SE-Extended features (especially under "Native hooks") can cause crashes. Dark mode will not work unfortunately. **Do NOT enable any features under Native hooks.** If you want to enable any features, do it one by one and check if Snapchat still works. Turn off any feature that causes crashes.

3. After successful login, you can uninstall Shizuku and Lspatch. You only need SE-Extended.


-----

### For Rooted Devices

1.  **Uninstall everything:** Remove any existing SE-Extended, Snapchat, and Lsposed.
2.  **Flash Zygisk Next (or enable Zygisk in Magisk) and reboot:** [Link](https://github.com/Dr-TSNG/ZygiskNext/releases/)
3.  **Flash this Lsposed module in your root app (Magisk, KSU, etc.) and reboot:** [Link](https://github.com/JingMatrix/LSPosed/releases/)
4.  **Download and install Snapchat APK:** [Link](https://www.apkmirror.com/apk/snap-inc/snapchat/snapchat-12-33-1-19-release/snapchat-12-33-1-19-2-android-apk-download/) **DO NOT OPEN IT YET.**
5.  **Download SE-Extended APK:** Get the correct ARMv8 or ARMv7 ZIP file (refer to Non-Rooted Guide Step 6 to check your architecture) from this [link](https://nightly.link/bocajthomas/SE-Extended/actions/runs/13379459049). Extract the APK and install it. **DO NOT OPEN IT YET.**
6.  Go to Lsposed and enable SE-Extended.
7.  Restart your phone.
8.  After restarting, open SE-Extended and set it up.
9.  During setup, select "I don't want to use this solution" (refer to Last point of Important Info).
10. After setup, open Snapchat and try to log in.
11. **Login Error Fix:** If you see "Your account has been temporarily disabled...", follow Step 22 from the Non-Rooted Guide to fix it.

-----

### ⚠️ Please Note:

1. **Snapchat v12.33.1.19 Bug:** Bitmoji and Search icons might not open directly. Go to the "Camera" or "Maps" section first, then open Bitmoji or Search.
2. Some SE-Extended features (especially under "Native hooks") can cause crashes on this older Snapchat version. Dark mode will not work unfortunately. **Do NOT enable any features under Native hooks.** If you want to enable any feature, do it one by one and check if Snapchat still works. Turn off any feature that causes crashes.
3. **Prevent Auto-Updates (Recommended):** Snapchat can auto-update even if Play Store auto-updates are off for rooted users, which can lock your account. To prevent this, flash the [Zygisk Detach](https://github.com/j-hc/zygisk-detach/releases/) module in your root app and detach Snapchat from the Play Store. This will hide Snapchat from the Play Store.

-----

## 3\. Update SE-Extended

(Same steps for both non-rooted and rooted users)

1.  When a SE-Extended update is available, you'll see a notification on the SE-Extended homepage.
2.  Tap the download button. You'll see options like `armv8`, `armv7`, `core`, and `manager`. Focus on `armv8` and `armv7`.
3.  Remember which APK you used (`armv8` or `armv7`). If you don't remember, check your device architecture using Step 6 of the Non-Rooted Guide.
4.  Download the correct ZIP file (`armv8` or `armv7`).
5.  Extract the ZIP file and install (update) the APK.
6.  Open SE-Extended and let it regenerate mappings.
7.  You're updated\! Repeat this process for future updates.


Enjoy using SE-Extended :)\!

-----