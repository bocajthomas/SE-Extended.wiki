# SE Extended | Changes Compared to SnapEnhance
This fork introduces several new features, UI & UX improvements, and enhancements compared to the original repository. <br>

## New Features
Below is a summary of each feature addition and its purpose:

### 1. Logging Options | Disappearing Rate
**Description:** Sets the disappearing rate of logging toasts.                                              
**Purpose:** Allows you to control how quickly logging toasts disappear choose between 100ms or 3000ms.

### 2. Custom Theming | Reintroduced Feature
**Description:** Customize Snapchat's colors. This feature was re-added since I was the original developer (with rhunk later improving the UI). <br>
**Purpose:** Enables customization of Snapchat colors, from background to text. <br>

### 3. Icon Style
**Description:** Changes the style of material icons for features such as `Opera Download Button`, `Mark Snap As Seen Button`, `Friend Feed Menu Buttons`, `COF Experiments`, `Message Indicators`, and `Logging`. <br>
**Purpose:** Lets users switch material icon styles from the default `Rounded` to `Outline`, `Filled`, `Sharp`, or `Two Tone` for supported SE Extended features.  <br>

### 4. Custom Friend Feed Label
**Description:** Changes the page label on the friend feed. <br>
**Purpose:** Allows you to change the page label from the default `SE Extended` to any custom text. <br>

### 5. Hide UI Components | New Additions
**Description:** New Components to hide `hide_chat_camera_button`, `hide_chat_gallery_button`, `hide_snap_create_group_buttons`, `hide_explorer_token_button`, Provided by [ΞTΞRNAL](https://github.com/particle-box) via a pull request [#106](https://github.com/bocajthomas/SE-Extended/pull/106). <br>
**Purpose:** More components to customize <br>

### 6. Disable Settings Menu
**Description:** Disable the feature menu in snapchat  <br>
**Purpose:** This feature allows you to disable the feature menu when clicking on the top bar within snapchat.

## UI & UX Changes
Below are the UI & UX changes made to SE Extended and their reasons:

### 1. Rounded Icons
**What Changed:** SE Extended now uses rounded material icons for most icons within the app. <br> 
**Reason:** Updated for a more modern look and feel. <br>

### 2. Settings | Actions
**What Changed:** Added a `Disclaimer Statement` to actions. <br>
**Reason:** Ensures users are aware of the risks and accept responsibility when using SE Extended. <br>

### 3. Script Cards
**What Changed:** Script cards now shows the `author`, `version` as well as new additions `note` and `notice` <br>
**Reason:** Provide users with a richer, more immediate understanding of the card's content at a glance <br>

## Scripts

Below are new additions to the scripting engine:

### New Script Header Fields
- `note`: Share important information about the script that users should know.
- `notice`: Adds warnings about script behavior. Currently supports `unstable`, `ban_risk`, and `internal_behavior`.
- `changelogUrl`: Share a script's changelog using a file URL. The `View Changelog` option is accessible via script actions.
- `howToUseUrl`: Share a how to use guideline using a file URL. The `How To Use` option is accessible via script actions.

Example:

```
// ==SE_module==
// note: This is an example of important information about the script
// notice: unstable, ban_risk, internal_behavior
// changelogUrl: https://raw.githubusercontent.com/SE-Extended/blob/main/example-changelog.md
// howToUseUrl: https://raw.githubusercontent.com/SE-Extended/blob/main/example-howtouse.md
// ==/SE_module==
```
---

For more details, join [t.me/SE_Extended_Discussions](https://t.me/SE_Extended_Discussions)