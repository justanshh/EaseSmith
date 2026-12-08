# EaseSmith

![EaseSmith preview](assets/preview.png)

**A keyframe ease and value clipboard for EffectCraft.**

Copy the easing or the values from one set of keyframes, select another set, and paste. EaseSmith rescales the ease to the target key spacing, so the motion keeps its shape when keys are closer together or further apart.

![version](https://img.shields.io/badge/version-1.0.0-blue)
![license](https://img.shields.io/badge/license-Proprietary-lightgrey)
![platform](https://img.shields.io/badge/platform-EffectCraft-black)

## Demo

![EaseSmith panel](assets/panel.png)

*The EaseSmith panel, rendered from its real ScriptUI layout.*

## Features

- **Copy once, paste many times.** One copied set of keys can be applied to the same number of target keys, or any multiple of it.
- **Eases that fit the target.** Pasted easing is rescaled by the value and time distance between neighbouring keys.
- **Values too.** Paste keyframe values, including shape keyframes.
- **Pass-through aware.** Keep smooth motion pass-throughs when you want them.
- **Scriptable.** Toolbar and shortcut tools can call `easeSmithKbar.letsCopyKeyKB()`, `pasteEaseKB()` and `pasteValueKB()`.

## Install

EaseSmith is one file: `EaseSmith.jsx`.

### EffectCraft

Copy `EaseSmith.jsx` into the ScriptUI Panels folder:

| OS | Folder |
| --- | --- |
| Windows | `%APPDATA%\EffectCraft\Scripts\ScriptUI Panels` |
| macOS | `~/Library/Application Support/EffectCraft/Scripts/ScriptUI Panels` |
| Linux | `$XDG_CONFIG_HOME/effectcraft/Scripts/ScriptUI Panels` (or `~/.config/effectcraft/...`) |

Windows, from the repository folder:

```powershell
Copy-Item .\EaseSmith.jsx "$env:APPDATA\EffectCraft\Scripts\ScriptUI Panels\"
```

Then:

1. Enable **Settings â†’ Scripting & Expressions â†’ Allow Scripts to Write Files and Access Network** (needed for clipboard persistence and the panel icons).
2. Restart EffectCraft.
3. Open **EaseSmith** from the **Window** menu and dock it.

> EffectCraft cannot run `.jsxbin` binaries, so install the `.jsx` source.

## Quick start

1. Select keyframes and click **Copy**.
2. Select the target keyframes.
3. Click **Ease** to paste the easing, or **Value** to paste the values.

## Usage

| Control | What it does |
| --- | --- |
| **Copy** | Stores the easing and values of the selected keyframes |
| **Ease** | Applies the stored eases to the selected keys |
| **Value** | Applies the stored values to the selected keys |
| **Pass-through** | Keeps smooth motion pass-throughs on pasted eases |
| **Trash** | Clears the clipboard |
| **?** | Opens the built-in help |

The number of target keys must be equal to, or a multiple of, the number of copied keys.

For toolbar integration, the script exposes:

```jsx
easeSmithKbar.letsCopyKeyKB();  // copy
easeSmithKbar.pasteEaseKB();    // paste eases
easeSmithKbar.pasteValueKB();   // paste values
```

## Compatibility

| Host | Status |
| --- | --- |
| EffectCraft 0.26.0 (Windows) | Tested: the panel loads and builds its UI |
| Other EffectCraft versions | Not tested |

Limitations:

- Properties must be able to interpolate. Text documents, markers, layer indexes and mask indexes cannot take eases.
- For value pasting, the target property types must match the clipboard's.
- Spatial properties keep their spatial tangents and roving state where the host supports them.

## Roadmap

- **Done:** v1.0.0 panel with copy, paste ease, paste value and pass-through.
- **Planned:** nothing announced yet. Open an issue to request a feature.

## FAQ

**"Please copy a key first."**
The clipboard is empty. Select keyframes and click Copy.

**"Select at least one keyframe first."**
Nothing is selected in the timeline.

**"Your project is empty... I don't work like that."**
Open or create a project with at least one composition.

**"If you're copying and pasting multiple eases, you must select the same number or a multiple of the number of copied keys."**
Select 1x, 2x, 3x ... the number of copied keys.

**"Properties must be able to interpolate. They cannot be text, mask index, or layer index."**
This property type cannot take an ease.

**"For pasting values, all target properties must match the property types of your clipboard keys."**
Value pasting needs matching types: paste position onto position, colour onto colour, and so on.

**The panel is missing from the Window menu.**
Check the install folder, then restart the host.

**Nothing is saved between runs.**
Enable **Settings â†’ Scripting & Expressions â†’ Allow Scripts to Write Files and Access Network**.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Credits

Made by [Just Ansh](https://github.com/justanshh).

## License

Proprietary. Copyright Â© 2026 Just Ansh. All rights reserved.

No permission is granted to copy, modify, distribute, sublicense, rent or resell this software without prior written permission from the author. See [LICENSE](LICENSE.md) for the full terms.

## Support

- Bugs and feature requests: [GitHub Issues](https://github.com/justanshh/EaseSmith/issues)
- Security reports: see [SECURITY.md](SECURITY.md)
