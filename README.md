# EaseSmith

A keyframe ease & value clipboard for **Adobe After Effects** and **EffectCraft**.

Copy the easing (or the values) from one set of keyframes and paste them onto another. Pasted eases are rescaled to the target key spacing, so the motion keeps its shape even when the keys are further apart or closer together.

## Features

- Copy eases and values from any selected keyframes
- Paste eases with automatic speed / influence rescaling
- Paste values, including shape keyframes
- Optional pass-through preservation
- Runs as a ScriptUI panel in both After Effects and EffectCraft

## Install

### After Effects

1. Copy `EaseSmith.jsx` to:
   `...\Adobe After Effects <version>\Support Files\Scripts\ScriptUI Panels`
   (macOS: `Applications/Adobe After Effects <version>/Scripts/ScriptUI Panels`)
2. Restart After Effects.
3. Open it from the **Window** menu and dock it wherever you like.

### EffectCraft

1. Copy `EaseSmith.jsx` to `%APPDATA%\EffectCraft\Scripts\ScriptUI Panels`
2. Enable **Settings → Scripting & Expressions → Allow Scripts to Write Files and Access Network** (used for clipboard persistence and the panel icons).
3. Restart EffectCraft and open it from the **Window** menu.

## Usage

1. Select one or more keyframes and press **Copy**.
2. Select the target keyframes (the same number, or a multiple of the copied keys).
3. Press **Ease** to paste the easing, or **Value** to paste the values.
4. Enable **Pass-through** if you want to keep smooth motion pass-throughs.

The trash button clears the clipboard.

## Compatibility

- After Effects: ExtendScript (JSX)
- EffectCraft: the same script runs through its After Effects-compatible scripting and ScriptUI host

## Credit

© Just Ansh
