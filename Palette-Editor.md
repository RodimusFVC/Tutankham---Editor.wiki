# Palette Editor

Edit the 7 color palettes used throughout the game.

<img width="784" height="1070" alt="image" src="https://github.com/user-attachments/assets/503ace7f-e350-4694-a20c-5a2fb8812608" />

## Opening the Palette Editor

From the main window, select **Editors → Palette**

## Interface

* **7 Palette Rows** - One for each palette
* **15 Color Swatches** - Colors 0-14 per palette
* **Reset Button** - Restore factory defaults

## The Seven Palettes

[SCREENSHOT: All 7 palettes]

* **Map 1** - First level colors
* **Map 2** - Second level colors
* **Map 3** - Third level colors
* **Map 4** - Fourth level colors
* **High Score** - High score screen
* **Title Screen** - Title/attract mode
* **Player Start** - Start screen

## Editing Colors

### Opening Color Editor

Click any color swatch to edit it.

<img width="354" height="430" alt="image" src="https://github.com/user-attachments/assets/80c148e2-bb93-4f3f-82fb-389f6b0ffbd0" />

### RGB Sliders

[SCREENSHOT: RGB sliders]

Adjust three sliders:
* **Red** - 0 to 7 (3-bit)
* **Green** - 0 to 7 (3-bit)
* **Blue** - 0 to 3 (2-bit)

**Note:** Limited color depth due to hardware constraints.

### Preview

The preview box shows your color in real-time as you adjust sliders.

### Apply Changes

Click **Apply** to save the color.

## Color 15 (Black)

**Color 15 is always black** and stored as 0x00. The hardware ignores its palette value.

## Reset to Defaults

<img width="295" height="140" alt="image" src="https://github.com/user-attachments/assets/cd02668c-596e-445d-ac1e-487e5bc94de5" />

Click **Reset to Defaults** to restore original Konami colors.

## Tips

* **Test everywhere** - Colors affect multiple game elements
* **Contrast matters** - Ensure text is readable
* **Theme consistency** - Related palettes should feel cohesive
* **Color 0 is background** - Usually black or dark

## Next Steps

* [[Map Editor]] - See palette changes in maps
* [[Tile Editor]] - Preview tiles with new colors