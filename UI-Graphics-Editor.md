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

## Design Guidelines

### Copyright Notice

* **Keep it readable** - Small text must be clear
* **Legal accuracy** - Match your ROM variant
* **Centered layout** - Balanced appearance
* **High contrast** - Dark background, bright text

**Bootleg Note:** If creating a bootleg-style hack, you can remove © and change text to just "1982".

### Timer Banner

* **Frame design** - Should frame countdown numbers
* **Not too busy** - Numbers must be readable
* **Contrasting colors** - Background distinct from numbers
* **Symmetrical** - Centered design works best

### Counter Icons

* **Instantly recognizable** - Clear at small size
* **High contrast** - Stand out against HUD
* **Simple shapes** - Don't overcomplicate
* **Consistent style** - Match game art

### Stage Banner

* **Decorative frame** - Egyptian/adventure theme
* **Number space** - Leave room for stage number
* **Eye-catching** - Celebrates level completion
* **Thematic** - Fits game aesthetic

### Title Letters

* **Bold and clear** - Readable from distance
* **Consistent style** - All letters match
* **Proper spacing** - Letters connect properly
* **Thematic design** - Adventure/Egyptian motif

## Common Modifications

### Custom Copyright

Change text to personalize your hack:
* Add your name
* Change year
* Add "Modified by..."
* Custom credits

### Themed Borders

Redesign banners to match a new theme:
* Space theme
* Horror theme
* Pixel art style
* Minimalist design

### Custom Icons

Replace icons with alternatives:
* Different player sprite
* Custom bomb design
* Themed icons

### Title Redesign

Create a completely new title:
* Different font style
* New letter shapes
* Alternative logo
* Subtitle addition

## Advanced Techniques

### Multi-Element Themes

Design all UI elements with a consistent theme:

1. Choose color scheme
2. Design one element
3. Apply style to others
4. Test together in-game

## Testing UI Graphics

### In-Editor Preview

Use palette selector to test with various color schemes.

### In-Game Context

Test in MAME to see:
* Title screen display
* HUD elements during play
* Stage transition screens
* Copyright notice timing

## Common Issues

### Text Unreadable

* **Too thin** - Use thicker strokes
* **Low contrast** - Choose distinct colors
* **Too small** - Simplify letter forms

### Graphic Cut Off

* **Wrong dimensions** - Respect original size limits
* **Positioning** - Design for actual display area

### Color Issues

* **Wrong palette** - Verify correct palette selection
* **Color 0 confusion** - Background must be color 0

### File Size

* **ROM overflow** - Stay within original byte limits
* **Compression** - Game doesn't compress graphics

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