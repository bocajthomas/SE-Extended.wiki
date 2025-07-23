# SE Extended | Changes Compared to SnapEnhance

This fork introduces several new features, UI & UX improvements, and enhancements compared to the original repository.

## New Features

Below is a summary of each feature addition and its purpose:

### 1. Logging Options | Disappearing Rate
**Description:** Sets the disappearing rate of logging toasts.  
**Purpose:** Allows you to control how quickly logging toasts disappear—choose between fast or slow disappearance.

### 2. Custom Theming | Reintroduced Feature
**Description:** Customize Snapchat's colors. This feature was re-added since I was the original developer (with rhunk later improving the UI).  
**Purpose:** Enables customization of Snapchat colors, from background to text.

### 3. Icon Style
**Description:** Changes the style of material icons for features such as `Opera Download Button`, `Mark Snap As Seen Button`, `Friend Feed Menu Buttons`, `COF Experiments`, `Message Indicators`, and `Logging`.  
**Purpose:** Lets users switch material icon styles from the default `Rounded` to `Outline`, `Filled`, `Sharp`, or `Two Tone` for supported SE Extended features.

### 4. Custom Friend Feed Label
**Description:** Changes the page label on the friend feed.  
**Purpose:** Allows you to change the page label from the default `SE Extended` to any custom text.

## UI & UX Changes

Below are the UI & UX changes made to SE Extended and their reasons:

### 1. Rounded Icons
**What Changed:** SE Extended now uses rounded material icons for most icons within the app.  
**Reason:** Updated for a more modern look and feel.

### 2. Settings | Actions
**What Changed:** Added a `Disclaimer Statement` to actions.  
**Reason:** Ensures users are aware of the risks and accept responsibility when using SE Extended.

## Scripts

Below are new additions to the scripting engine:

### New Script Header Fields
- `note`: Share important information about the script that users should know.
- `notice`: Adds warnings about script behavior. Currently supports `unstable`, `ban_risk`, and `internal_behavior`.
- `changelogUrl`: Share a script's changelog using a file URL. The `View ChangeLog` option is accessible via script actions.

Example:

```js
// ==SE_module==
// note: This is an example of important information about the script
// notice: unstable, ban_risk, internal_behavior
// changelogUrl: https://raw.githubusercontent.com/SE-Extended/blob/main/example-changelog.md
// ==/SE_module==
```
---

For more details, join [t.me/SE_Extended_Discussions](https://t.me/SE_Extended_Discussions)