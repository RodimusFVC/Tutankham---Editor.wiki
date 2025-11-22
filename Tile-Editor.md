# Tile Editor

The Tile Editor lets you view and modify all 160 game tiles (16x16 pixels each).

<img width="1804" height="1030" alt="image" src="https://github.com/user-attachments/assets/11d5f567-1af3-41c8-a806-d70b023a299b" />

## Opening the Tile Editor

From the main window, select **Editors → Edit Tiles**

## Interface Overview

The Tile Editor displays:

1. **Top Bar** - Palette selector and close button
2. **Main Grid** - All 160 tiles in a 20x8 grid
3. **Status Bar** - Instructions and feedback

## Palette Selection

<img width="1804" height="1030" alt="image" src="https://github.com/user-attachments/assets/3a1acea5-cf72-4a86-9efb-0fe437ae5d9c" />

Use the **Palette** dropdown to preview tiles with different color schemes:

* Map 1 - Default palette
* Map 2 - Alternative colors
* Map 3 - Different tones
* Map 4 - Unique scheme
* High Score - High score screen colors
* Title Screen - Title/attract mode colors
* Player Start - Start screen colors

**Note:** Changing palettes only affects the preview. Tile pixel data is palette-independent.

## Tile Grid Layout

Tiles are organized by ROM file (32 tiles per ROM):

* **Tiles 0x00-0x1F** - c1.1i (walls, spawners, keyholes)
* **Tiles 0x20-0x3F** - c2.2i (player, boxes, enemies)
* **Tiles 0x40-0x5F** - c3.3i (enemies, keys, effects)
* **Tiles 0x60-0x7F** - c4.4i (crowns, teleports, doors)
* **Tiles 0x80-0x9F** - c5.5i (treasures, large enemies)

## Tile Information

Each tile shows:

<img width="89" height="101" alt="image" src="https://github.com/user-attachments/assets/f3a37c43-9dd9-4e55-9fa7-b72c32fdca88" />

* **Hex ID** (e.g., 0x26) - Tile identifier
* **3x Preview** - Tile graphic at 3x zoom
* **Clickable** - Click to edit

## Editing a Tile

### Opening the Pixel Editor

Click any tile to open the pixel editor.

<img width="684" height="855" alt="image" src="https://github.com/user-attachments/assets/21c4f99f-ea49-48d8-a603-6980fc409eca" />

The pixel editor shows:

* **Left** - Editing canvas with grid
* **Right** - Color palette (15 colors + background)
* **Top** - Tile name and info

### Canvas Controls

<img width="370" height="700" alt="image" src="https://github.com/user-attachments/assets/9bf67c54-7b68-43a3-82eb-edd58566056e" />

* **Left Click** - Draw with selected color
* **Left Drag** - Paint continuously
* **Right Click** - Erase to background (color 0)
* **Right Drag** - Erase continuously

### Color Selection

<img width="299" height="697" alt="image" src="https://github.com/user-attachments/assets/f6b6e1cc-dbd5-4415-b92c-49adc3e99345" />

1. Click any color swatch (0-14) to select it
2. Selected color shows in the "Selected Color" box
3. Draw on canvas to use that color

**Note:** Color 15 (black) is always background and cannot be selected.

### Palette Switching in Editor

<img width="684" height="855" alt="image" src="https://github.com/user-attachments/assets/cebdecc5-ccc2-43fb-b458-68aac7a68cab" />

Change palettes while editing to preview your tile with different colors. This helps ensure your tile looks good on all maps.

### Real-Time Preview

Changes appear instantly:

* Canvas updates as you draw
* Grid overlay helps with pixel precision
* Zoom level is fixed at 20x for comfortable editing

### Saving Changes

Tiles **auto-save** as you edit. Changes are immediately written to ROM cache.

**Important:** Still need to use **File → Save ROMs** to write to disk!

## Common Tile Types

### Walkable Tiles

<img width="87" height="99" alt="image" src="https://github.com/user-attachments/assets/56cb593f-c1f4-4d8c-b0f4-0ea222c9e305" />

Tile **0x26** is the standard empty path. Most custom tiles should contrast with this.

### Wall Tiles

<img width="1339" height="102" alt="image" src="https://github.com/user-attachments/assets/a5bdd0d4-9eda-497e-ae6d-422a6802c1e3" />

Decorative wall tiles (0x00-0x0E, etc.) block player movement. Use varying patterns for visual interest.

### Item Boxes

<img width="175" height="97" alt="image" src="https://github.com/user-attachments/assets/ca2dc3eb-7b96-4d29-be59-4e364b1cdcde" />
<img width="168" height="95" alt="image" src="https://github.com/user-attachments/assets/8db0be7b-ee21-4ec5-94e1-10f816055d41" />


Item boxes come in pairs:
* **Empty** - 0x21 (ring), 0x22 (key), 0x4A (crown)
* **Filled** - 0x6F (ring), 0x70 (key), 0x62 (crown)

### Enemy Tiles

<img width="708" height="101" alt="image" src="https://github.com/user-attachments/assets/ae8792a1-27e8-4e57-9889-a6b2c49f3ec5" />

Enemies use multiple tiles for animation:
* **Cobra** - 0x36-0x39, 0x46-0x49
* **Vulture** - 0x3E-0x45
* **Bat** - 0x32-0x