# Treasure Editor

The Treasure Editor lets you modify the four large treasure graphics displayed at the end of each level.

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/341e4ce7-f076-4b2f-8163-d26eff47d564" />

## Opening the Treasure Editor

From the main window, select **Editors → Edit Treasures**

## Interface Overview

The editor displays:

1. **Top Bar** - Treasure selector, palette selector, close button
2. **Info Panel** - Description of current treasure
3. **Display Area** - Large preview (44x44 pixels at 10x zoom)
4. **Status Bar** - Instructions

## Treasure Selection

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/48025851-e679-49aa-9d08-4695a1163cec" />

Use the **Treasure** dropdown to select treasures:

* Treasure 1 (Map)
* Treasure 2 (Genie Lamp)
* Treasure 3 (Treasure Chest)
* Treasure 4 (Tut Mask)

## The Four Treasures

### Treasure 1: Map

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/341e4ce7-f076-4b2f-8163-d26eff47d564" />

* **Size:** 44x44 pixels
* **ROM:** c9.9i offset 0x0000
* **Theme:** Scroll or ancient map
* **Level:** Displayed after Map 1

### Treasure 2: Genie Lamp

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/a1031507-dcc7-42bd-ae30-ba2888cc69ab" />

* **Size:** 44x44 pixels
* **ROM:** c9.9i offset 0x03DE
* **Theme:** Magic lamp
* **Level:** Displayed after Map 2

### Treasure 3: Treasure Chest

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/fe3349cc-3ac6-41c5-ab55-54cb3c4f0d87" />

* **Size:** 44x44 pixels
* **ROM:** c9.9i offset 0x07BC
* **Theme:** Jeweled chest
* **Level:** Displayed after Map 3

### Treasure 4: Tut Mask

<img width="804" height="930" alt="image" src="https://github.com/user-attachments/assets/955f4efe-2d54-400f-b37a-8364631e5d57" />

* **Size:** 44x44 pixels
* **ROM:** c9.9i offset 0x0B9A
* **Theme:** Death mask of Tutankhamun
* **Level:** Displayed after Map 4 (final treasure)

## Palette Selection

Change palettes to preview treasures with different colors. Treasures typically use the "Title Screen" or "High Score" palettes.

## Editing Treasures

### Opening the Pixel Editor

Click the displayed treasure to open the pixel editor.

<img width="1244" height="1010" alt="image" src="https://github.com/user-attachments/assets/462c2dc9-3ee8-4d14-911d-12a92dd94cff" />

The pixel editor shows:

* **Large canvas** - 44x44 graphic at 10x zoom (440x440 pixels)
* **Color palette** - 15 colors + background
* **Scroll support** - Canvas may require scrolling

### Canvas Controls

* **Left Click** - Draw with selected color
* **Left Drag** - Paint continuously
* **Right Click** - Erase to background
* **Grid overlay** - Shows pixel boundaries

### Color Selection

1. Click any color (0-14) to select
2. Selected color shows in preview box
3. Paint on canvas with selected color

### Large Canvas

At 10x zoom, the 44x44 canvas is quite large (440x440 pixels). Use scrolling to access all areas.

### Real-Time Preview

Changes update immediately on canvas.

### Auto-Save

Treasure changes **auto-save** to ROM cache immediately.

**Remember:** Use **File → Save ROMs** to write to disk!

## Next Steps

* [[High Score Editor]] - Customize score displays
* [[Palette Editor]] - Create custom color schemes
* [[UI Graphics Editor]] - Edit other UI elements
* [[Tips and Tricks]] - Advanced treasure design techniques