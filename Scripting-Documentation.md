Here’s a breakdown of the additions and changes made to the SE Extended Scripting Engine. <br/>
This is meant to build on top of the [SnapEnhance/scripting-docs](https://github.com/SnapEnhance/scripting-docs), so make sure to check there for the standard Scripting Engine basics.


### New Script Header Fields
- `note`: Share important information about the script that users should know.
- `notice`: Adds warnings about script behavior. Currently supports `unstable`, `ban_risk`, and `internal_behavior`.
- `changelogUrl`: Share a script's changelog using a file URL.
- `howToUseUrl`: Share a how to use guideline using a file URL. 
- `scriptCoverUrl`: Share an image URL to be used as the visual cover for the script's card, Its Recommended to use `1200px x 600px`

> [!NOTE]
> Both `changelogUrl` & `howToUseUrl` option is accessible via script actions.

Example:

```
// ==SE_module==
// note: This is an example of important information about the script
// notice: unstable, ban_risk, internal_behavior
// changelogUrl: https://raw.githubusercontent.com/SE-Extended/blob/main/example-changelog.md
// howToUseUrl: https://raw.githubusercontent.com/SE-Extended/blob/main/example-howtouse.md
// scriptCoverUrl: https://raw.githubusercontent.com/SE-Extended/blob/main/example-image.png
// ==/SE_module==
```