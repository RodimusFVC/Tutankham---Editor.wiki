# UI Graphics Editor

The UI Graphics Editor lets you modify interface elements like the timer banner, copyright notice, and stage indicators.

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/21f26d13-7298-46f2-af69-493fc88ea241" />

## Opening the UI Graphics Editor

From the main window, select **Editors → Edit UI Graphics**

## Interface Overview

The editor displays:

1. **Top Bar** - Graphic selector, palette selector, close button
2. **Info Panel** - Description of current graphic
3. **Display Area** - Large preview of selected graphic
4. **Status Bar** - Instructions

## Graphic Selection

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/8a472acc-59ce-4094-b2f0-635ac764475b" />

Use the **Graphic** dropdown to select UI elements:

* Copyright Notice
* Timer Banner
* Player Counter
* Smart Bomb Counter
* Stage Banner
* Title Letters (T, u, t, a, n, k, h, m)

## UI Graphics

### Copyright Notice

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/21f26d13-7298-46f2-af69-493fc88ea241" />

* **Size:** 102x16 pixels
* **Location:** Title screen
* **ROM:** j6.6h
* **Notes:** Contains © symbol and game credits

**Konami Version:** "© 1982 KONAMI"
**Stern Version:** "© 1982 KONAMI / STERN ELECTRONICS"
**Bootleg Version:** "1982" (© removed)

### Timer Banner

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/46a28ce2-7d47-4627-b90e-e2bef0eb4021" />

* **Size:** 32x39 pixels
* **Location:** Top of screen during gameplay
* **ROM:** j6.6h
* **Notes:** Background for countdown timer

### Player Counter

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/592692a1-8b35-466d-8a5e-e69756720ae1" />

* **Size:** 8x8 pixels
* **Location:** Bottom HUD
* **ROM:** j6.6h
* **Notes:** Shows remaining lives

### Smart Bomb Counter

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/824f17b7-14bd-485a-980b-a32e174d679a" />

* **Size:** 16x14 pixels
* **Location:** Bottom HUD
* **ROM:** j6.6h
* **Notes:** Shows remaining smart bombs (genie lamps)

### Stage Banner

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/c965983d-5e3f-4787-8b8f-63013b8ea9c8" />

* **Size:** 30x32 pixels
* **Location:** Between levels
* **ROM:** j6.6h
* **Notes:** Background for stage number display

### Title Letters

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/cfbd2e11-8b6b-4d34-9e37-d0c224b42846" />

The game title "TUTANKHAM" uses individual letter graphics:

* **T** - 30x25 pixels (ROM: c8.8i)
* **u** - 20x20 pixels (ROM: c8.8i)
* **t** - 26x14 pixels (ROM: c8.8i)
* **a** - 20x20 pixels (ROM: c6.6i)
* **n** - 20x20 pixels (ROM: c7.7i)
* **k** - 30x20 pixels (ROM: c6.6i)
* **h** - 30x20 pixels (ROM: c7.7i)
* **m** - 20x26 pixels (ROM: c8.8i)

## Palette Selection

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/b943b91e-bc4e-42c3-ae13-026e1e9c24f2" />

Change palettes to preview graphics with different colors. UI elements use various palettes depending on context.

## Editing UI Graphics

### Opening the Pixel Editor

Click the displayed graphic to open the pixel editor.

<img width="864" height="855" alt="image" src="https://github.com/user-attachments/assets/3e5a599e-5cd2-4965-a5fd-1dcbf3fc37b5" />

The pixel editor shows:

* **Large canvas** - Graphic at high zoom (varies by size)
* **Color palette** - 15 colors + background
* **Dimensions** - Pixel width x height

### Canvas Controls

* **Left Click** - Draw with selected color
* **Left Drag** - Paint continuously
* **Right Click** - Erase to background
* **Grid** - Auto-displayed for precision

### Color Selection

<img width="297" height="709" alt="image" src="https://github.com/user-attachments/assets/51ea0ab8-75a6-4870-80bd-c8940baa4240" />

1. Click any color (0-14) to select
2. Selected color shows in preview box
3. Paint on canvas

### Real-Time Preview

Changes appear instantly on the canvas.

### Auto-Save

UI graphic changes **auto-save** to ROM cache.

**Remember:** Use **File → Save ROMs** to write to disk!

## Tips

* **Study originals** - Understand design intent
* **Test early** - Preview changes in-game
* **Keep backups** - Save originals before major edits
* **Consistent theme** - Match overall game aesthetic
* **Less is more** - Simple designs work best at small sizes

## Next Steps

* [[Treasure Editor]] - Edit end-level treasure graphics
* [[Font Editor]] - Customize text appearance
* [[Palette Editor]] - Create color schemes
* [[Tips and Tricks]] - Advanced UI design