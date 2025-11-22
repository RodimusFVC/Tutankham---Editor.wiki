# Map Editor

The Map Editor lets you design and modify all 4 game maps across 4 difficulty levels.

<img width="2409" height="910" alt="image" src="https://github.com/user-attachments/assets/33e4063e-3f3a-457b-b7a3-f7c84dd5a820" />

## Opening the Map Editor

From the main window, select **Editors → Edit Maps**

## Interface Overview

The Map Editor has three main sections:

1. **Left Panel** - Map selection, configuration, and counters
2. **Center** - Visual map display with zoom/scroll
3. **Bottom** - Tile palette for selecting tiles

## Map Selection

### Selecting Maps

Click map buttons (Map 1-4) to switch between maps.

<img width="2409" height="910" alt="image" src="https://github.com/user-attachments/assets/9ef9f48f-beed-41b3-b33e-324c627488d5" />

### Difficulty Levels

Each map has 4 difficulty levels. Click the numbered buttons (1-4) next to each map.

<img width="2409" height="910" alt="image" src="https://github.com/user-attachments/assets/0e6cbffe-2ec4-4d20-a97d-4ea626b69fad" />

**Important:** Map structure can only be edited in Difficulty 1. Higher difficulties only allow object placement (items, spawns, etc.).

## Map Configuration

### Time Limit

Set the completion time in seconds.

<img width="308" height="77" alt="image" src="https://github.com/user-attachments/assets/1c160a30-e012-4f61-b16d-76e64e03b21a" />

**Range:** 0-255 seconds
**Typical values:** 60s (Map 1), 90s (Map 2), 140s (Maps 3-4)

### Spawn Rate

Controls enemy spawn frequency.

<img width="305" height="32" alt="image" src="https://github.com/user-attachments/assets/9ac80bb6-100a-46cc-a8bc-a4e220862455" />

**Range:** 1-14 (game uses 5-8; higher values may crash)
**Note:** Lower numbers = faster spawning

### Map Width

Drag the slider to set map width (16, 32, 48, or 64 tiles).

<img width="307" height="32" alt="image" src="https://github.com/user-attachments/assets/a5258476-f672-4422-89bf-46422a37218f" />

**Important:** Changing width automatically moves the exit door to the correct position.

## Tile Palette

<img width="2094" height="237" alt="image" src="https://github.com/user-attachments/assets/452eb11c-de8d-45d2-b536-d04abf8806ea" />

Tiles are organized in groups:

* **Walkable Path** - Empty space (tile 0x26)
* **Treasures** - Ring/key/crown boxes and keyholes
* **Decorative Walls** - Visual-only wall tiles
* **Enemy Spawn Walls** - Spawner decoration tiles
* **Teleport Pillars** - Left/right teleporter tiles

### Selecting Tiles

Click any tile in the palette to select it. The selected tile shows in the preview box.

<img width="302" height="64" alt="image" src="https://github.com/user-attachments/assets/eb51d27c-d59f-4905-b399-162b88740b86" />

### Placing Tiles

1. Select a tile from the palette
2. Click on the map to place it
3. Click and drag to paint multiple tiles

**Note:** Only works in Difficulty 1. Higher difficulties are locked for structure editing.

## Object Markers

<img width="270" height="95" alt="image" src="https://github.com/user-attachments/assets/5225b20e-da03-4c56-8889-9e2c7cdbbd93" />

Use object markers to place game elements:

* **Player Respawn** (orange) - Where player respawns after death
* **Enemy Spawn** (red) - Where enemies appear
* **Teleporter** (magenta) - Teleport column placement

### Placing Object Markers

1. Click an object marker in the palette
2. Click on the map to place (must be on empty path tile 0x26)
3. Right-click existing markers to delete them

### Player Start

The player start position (lime) is always present. To move it:

1. Click the lime marker on the map
2. Drag it to a new location
3. Release to place

<img width="2409" height="910" alt="image" src="https://github.com/user-attachments/assets/d540d450-09a6-498b-b1c6-8ce9fb196db3" />

## Items (Difficulty-Specific)

Items (rings, keys, crowns, keyholes) are **per-difficulty**. Each difficulty can have different item placements.

### Placing Items

1. Switch to the desired difficulty (1-4)
2. Select the filled item tile (0x6F, 0x70, 0x62, or 0x72)
3. Click on an **existing empty box** of the correct type

<img width="61" height="54" alt="image" src="https://github.com/user-attachments/assets/7cdc7727-1870-4f62-9e92-1eeb7f634edd" />

**Important:** The empty box must already exist in Difficulty 1 structure.

### Item Limits (Per Difficulty)

* **Rings** - Maximum 4
* **Keys** - Maximum 4
* **Keyholes** - Maximum 4
* **Crowns** - Maximum 2

<img width="303" height="188" alt="image" src="https://github.com/user-attachments/assets/985eae50-c5a2-4914-84e1-f7738e6e555e" />

## Teleporters

Teleporters are **vertical columns** that transport the player between two rows in the same column.

<img width="91" height="274" alt="image" src="https://github.com/user-attachments/assets/ad3e5624-ade6-4e82-97a8-11e3dc842d55" />

### Placing Teleporters

1. Select the **Teleporter** object marker
2. Click the **bottom** endpoint (on empty path tile)
3. Click the **top** endpoint (same column, different row)
4. Press ESC to cancel if needed

**Rules:**
* Both endpoints must be in the **same column**
* Both must be on **empty path tiles** (0x26)
* Maximum 6 teleporter pairs per map
* Only one pair per column

### Deleting Teleporters

Right-click either endpoint to delete the entire pair.

## Object Counters

<img width="303" height="188" alt="image" src="https://github.com/user-attachments/assets/985eae50-c5a2-4914-84e1-f7738e6e555e" />

The counters show current usage vs limits:

* **Player Start** - Always present (checkmark)
* **Respawns** - 0-3 respawn points
* **Enemy Spawns** - 0-7 spawn locations
* **Teleports** - 0-6 teleporter pairs
* **Items** - Detailed breakdown by type

### Validation

The editor validates your map:

<img width="312" height="107" alt="image" src="https://github.com/user-attachments/assets/b01b3412-ed10-4331-b50c-329faa3b5b6c" />

* **Warning:** More keyholes than keys (player can't complete map)

## Display Options

<img width="298" height="151" alt="image" src="https://github.com/user-attachments/assets/7a2c263d-f4d9-430b-8fb5-a44a0c47fd88" />

* **Show Grid** - Overlays 16x16 tile grid
* **Show Objects** - Shows/hides object overlays

## Zoom Controls

<img width="298" height="151" alt="image" src="https://github.com/user-attachments/assets/65362e88-78fe-4f91-9a27-26403dc77f3e" />

Use + and - buttons to zoom in/out (1x to 8x).

**Tip:** Use 3x-4x zoom for comfortable editing.

## Object Overlay Colors

When "Show Objects" is enabled:

* **Lime** - Player start
* **Orange** - Respawn points
* **Red** - Enemy spawns
* **Green** - Items (rings/keys/crowns)
* **Magenta** - Keyholes and teleporters

## Map Width and the Door

The exit door position is **fixed** based on map width:

* **Width 0** (16 tiles) - Door at column 11
* **Width 1** (32 tiles) - Door at column 27
* **Width 2** (48 tiles) - Door at column 43
* **Width 3** (64 tiles) - Door at column 59

**Note:** Door is 3x3 tiles and cannot be manually placed or deleted.

## Tips

* **Start with Difficulty 1** to build map structure
* **Copy empty boxes** to all locations where you might want items
* **Place teleporters** on long vertical paths for faster travel
* **Test limits** - The editor prevents invalid placements
* **Use respawns** strategically to avoid long walks after death

## Common Mistakes

* **Editing structure in D2-D4** - Only D1 allows tile changes
* **Forgetting keyholes** - Player needs keys to open them
* **Teleporter in wrong column** - Both endpoints must align vertically
* **Items on wrong boxes** - Key boxes need keys, ring boxes need rings, etc.

## Next Steps

* [[Tile Editor]] - Customize tile graphics
* [[Palette Editor]] - Change map colors
* [[Tips and Tricks]] - Advanced mapping techniques