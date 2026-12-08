# EaseSmith

![EaseSmith](assets/preview.png)

A ScriptUI panel for [EffectCraft](https://effectcraft.dev) that copies the easing and values of keyframes and pastes them onto other keyframes, rescaling the ease to the target key spacing.

Select keys, click **Copy**, select the targets, then paste with **Ease** or **Value**. The motion keeps its shape when the keys are closer together or further apart.

![Version](https://img.shields.io/badge/version-1.0.0-2f6bdc)
![License](https://img.shields.io/badge/license-proprietary-6b7280)
![Platform](https://img.shields.io/badge/platform-EffectCraft-2f6bdc)

## Demo

![EaseSmith panel](assets/panel.png)

*The panel: Copy with the key counter and clipboard clear, Paste Ease and Value, and Pass-through.*

## Features

- **Ease and value clipboard** - copy from any selected keyframes and paste onto the same number of keys, or any multiple of it.
- **Rescaled eases** - pasted easing is scaled by the value and time distance between the target keys' neighbours.
- **Values too** - paste keyframe values, including shape keyframes.
- **Pass-through aware** - keep smooth motion pass-throughs on pasted eases when you want them.
- **Scriptable** - toolbar tools can call the exposed copy and paste functions.

## Install

Copy `EaseSmith.jsx` into the `ScriptUI Panels` folder inside EffectCraft's settings folder:

| OS | Folder |
| --- | --- |
| Windows | `%APPDATA%\EffectCraft\Scripts\ScriptUI Panels` |
| macOS | `~/Library/Application Support/EffectCraft/Scripts/ScriptUI Panels` |
| Linux | `$XDG_CONFIG_HOME/effectcraft/Scripts/ScriptUI Panels` (or `~/.config/effectcraft/Scripts/ScriptUI Panels`) |

Portable builds keep their data in `EffectCraftData` next to the executable, and `EFFECTCRAFT_CONFIG_DIR` overrides the settings location.

On Windows, from the downloaded folder:

```powershell
Copy-Item .\EaseSmith.jsx "$env:APPDATA\EffectCraft\Scripts\ScriptUI Panels\"
```

Enable **Settings → Scripting & Expressions → Allow Scripts to Write Files and Access Network** (needed for clipboard persistence and the panel icons). Restart EffectCraft if the panel is not in the **Window** menu, then open **EaseSmith** from it.

## Quick start

1. Select keyframes and click **Copy**.
2. Select the target keyframes (the same number, or a multiple of the copied keys).
3. Click **Ease** to paste the easing, or **Value** to paste the values.

## Usage

### Controls

| Control | What it does |
| --- | --- |
| Copy | Stores the easing and values of the selected keyframes |
| Ease | Applies the stored eases to the selected keys |
| Value | Applies the stored values to the selected keys |
| Pass-through | Keeps smooth motion pass-throughs on pasted eases |
| Trash | Clears the clipboard |
| ? | Opens the built-in help |

### Scripting

For toolbar and shortcut tools:

```jsx
easeSmithKbar.letsCopyKeyKB();  // copy
easeSmithKbar.pasteEaseKB();    // paste eases
easeSmithKbar.pasteValueKB();   // paste values
```

## Compatibility

- **EffectCraft 0.26.0, Windows** - tested: the panel builds its UI in the EffectCraft script engine.
- **macOS and Linux** - not tested (the install paths above come from EffectCraft's documentation).

### Limitations

- Properties must be able to interpolate. Text documents, markers, layer indexes and mask indexes cannot take eases.
- Value pasting needs matching property types between the clipboard and the targets.
- The target key count must equal, or be a multiple of, the copied key count.
- EffectCraft cannot run `.jsxbin` binaries - install the `.jsx` source.
- Widget appearance is drawn by the host application; the script cannot set colors or fonts.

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

**The panel is not in the Window menu.**
Check that the file is directly in `ScriptUI Panels` (not a subfolder), then restart EffectCraft.

**The clipboard is empty after restarting.**
Enable **Settings → Scripting & Expressions → Allow Scripts to Write Files and Access Network**.

## License

**Proprietary** - see [LICENSE.md](LICENSE.md).

Copyright (c) 2026 Just Ansh. All rights reserved. No permission is granted to copy, modify, distribute, sublicense, rent or resell this software without prior written permission from the author.

## Support

- Bugs and feature requests: [GitHub Issues](https://github.com/justanshh/EaseSmith/issues)
- Security reports: [SECURITY.md](SECURITY.md)
- Contribution guidelines: [CONTRIBUTING.md](CONTRIBUTING.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
