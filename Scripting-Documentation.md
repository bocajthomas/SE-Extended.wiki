# SE Extended | Scripting Documentation
This documentation talks through the additions and changes made to the scripting API
Please always refure to the original documentation, [SnapEnhance/scripting-docs](https://github.com/SnapEnhance/scripting-docs)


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