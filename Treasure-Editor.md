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

## Design Guidelines

### Egyptian Theme

All treasures should fit the ancient Egyptian adventure theme:

* **Historical accuracy** (optional but nice)
* **Golden colors** - Use yellows and oranges
* **Ornate details** - Jewels, hieroglyphs, patterns
* **Symmetry** - Egyptian art often symmetric

### Visual Impact

Treasures are rewards—make them impressive:

* **High contrast** - Stand out against background
* **Bright colors** - Gold, jewels, vibrant hues
* **Detailed** - Use the 44x44 space fully
* **Centered** - Balanced composition

### Color Palette

Effective color strategies:

* **Gold base** - Yellow/orange for metal
* **Jewel accents** - Red, blue, green gems
* **Dark outlines** - Define shapes clearly
* **Highlights** - Add shine and depth

### Level Progression

Treasures should increase in impressiveness:

1. **Map** - Simplest, paper/parchment
2. **Lamp** - Magical, moderate detail
3. **Chest** - Valuable, highly detailed
4. **Mask** - Ultimate prize, most ornate

## Treasure-Specific Guidelines

### Treasure 1: Map

* **Parchment appearance** - Aged paper texture
* **Rolled edges** - Scroll design
* **Simple markings** - Basic lines or symbols
* **Earth tones** - Brown, tan, beige

### Treasure 2: Genie Lamp

* **Classic lamp shape** - Aladdin-style
* **Metallic sheen** - Gold or brass appearance
* **Ornate details** - Patterns and engravings
* **Magical glow** - Optional highlight effects

### Treasure 3: Treasure Chest

* **Wooden structure** - Brown base
* **Metal bands** - Gold or iron bindings
* **Jewels visible** - Gems spilling out or embedded
* **Ornate lock** - Detailed hardware

### Treasure 4: Tut Mask

* **Iconic shape** - Recognizable pharaoh silhouette
* **Gold primary** - Yellow/gold dominant color
* **Blue stripes** - Traditional nemes headdress
* **Facial features** - Eyes, nose, mouth clearly defined
* **Maximum detail** - This is the ultimate treasure

## Common Modifications

### Replacement Treasures

Replace treasures with different objects:

* **Medieval theme** - Sword, shield, crown, grail
* **Pirate theme** - Coins, pearls, map, skull
* **Space theme** - Crystals, artifacts, tech
* **Fantasy theme** - Gems, staffs, books, amulets

### Style Changes

Modify artistic style:

* **Pixel art** - Chunky, retro style
* **Detailed realism** - More gradients and shading
* **Cartoon style** - Bold outlines, flat colors
* **Minimalist** - Simple, iconic designs

### Themed Sets

Create treasure sets with consistent themes:

* **Egyptian gods** - Anubis, Ra, Horus, Osiris
* **Archaeology** - Tools, artifacts, relics
* **Mythology** - Greek, Norse, Egyptian items

## Advanced Techniques

### Shading and Depth
Add dimension to treasures:

* **Light source** - Choose consistent direction
* **Highlights** - Brightest points on surfaces
* **Shadows** - Darker areas away from light
* **Mid-tones** - Gradual transitions

### Metallic Effects

Create convincing gold/metal appearance:

* **Bright highlights** - Pure white or lightest yellow
* **Warm mid-tones** - Golden yellows
* **Dark edges** - Brown or dark orange outlines
* **Reflective spots** - Small bright accents

### Gemstone Effects

Make jewels sparkle:

* **Facets** - Angular light reflections
* **Core color** - Main gem color (red, blue, green)
* **Highlights** - White or light accent points
* **Dark areas** - Shadows within the gem

### Texture Details

Add surface interest:

* **Wood grain** - Flowing lines for wooden chests
* **Metal engravings** - Patterns on gold surfaces
* **Fabric weave** - Texture on cloth elements
* **Stone texture** - Rough surfaces on masks

### Symmetry Tools

For symmetric treasures like the mask:

1. Design one half carefully
2. Mirror to other side
3. Adjust center details
4. Add asymmetric accents sparingly

## Testing Treasures

### In-Editor Preview

Use palette selector to test with various color schemes. Treasures typically look best with Title Screen or High Score palettes.

### In-Game Context

Test in MAME to see treasures in their actual context:

* End-of-level presentation
* Background color interaction
* Animation timing
* Overall visual impact

## Size Reference

Treasures are **44x44 pixels**—quite large compared to:

* **Tiles** - 16x16 pixels
* **Fonts** - 8x8 pixels
* **Player sprite** - 16x16 pixels

This large size allows for significant detail.

## Common Issues

### Too Much Detail

* **Problem:** Too many colors or small details
* **Solution:** Simplify, use larger shapes
* **Reason:** Visual clarity is more important than detail

### Low Contrast

* **Problem:** Treasure blends into background
* **Solution:** Use darker outlines, brighter highlights
* **Reason:** Treasures must stand out as rewards

### Wrong Theme

* **Problem:** Treasure doesn't fit game aesthetic
* **Solution:** Study original art style
* **Reason:** Consistency maintains immersion

### Asymmetric Issues

* **Problem:** Treasure appears off-center or unbalanced
* **Solution:** Use grid to center design
* **Reason:** Treasures should appear as crafted objects

## Color Recommendations

### Gold/Brass

Colors that work well for metal:
* Base: Color 6-7 (yellows)
* Highlights: Color 14 (white/bright yellow)
* Shadows: Color 4-5 (orange/brown)
* Outlines: Color 1-2 (dark brown)

### Gemstones

Colors for jewels:
* **Ruby:** Colors 8-9 (reds)
* **Sapphire:** Colors 11-12 (blues)
* **Emerald:** Colors 9-10 (greens)
* Highlights: Color 14 (white)

### Background

Always use **Color 0** (black) for background/transparency.

## Progressive Complexity

Design treasures with increasing complexity:

1. **Map** (Simplest)
   - 3-4 colors
   - Minimal detail
   - Flat appearance

2. **Lamp** (Simple)
   - 4-5 colors
   - Some shading
   - Basic 3D form

3. **Chest** (Moderate)
   - 6-8 colors
   - Multiple materials
   - More complex shapes

4. **Mask** (Most Complex)
   - 8-10 colors
   - Maximum detail
   - Intricate patterns

## Alternative Themes

### Sci-Fi Treasures

Replace with futuristic items:
* Data crystal
* Energy core
* Alien artifact
* Advanced technology

### Horror Treasures

Create spooky alternatives:
* Cursed tome
* Dark amulet
* Skull chalice
* Evil crown

### Fantasy Treasures

Use magical items:
* Spell scroll
* Magic wand
* Dragon egg
* Enchanted sword

### Modern Treasures

Contemporary objects:
* Trophy
* Medal
* Championship belt
* Prize money

## Tips

* **Start with outlines** - Define shape first, fill later
* **Use reference images** - Study real objects
* **Test with multiple palettes** - Ensure it works in various colors
* **Save versions** - Keep backup before major changes
* **Less is more** - Don't overcrowd the design
* **Consider animation** - Some treasure displays may animate
* **Match progression** - Each treasure should feel more valuable

## Historical Accuracy (Optional)

For those interested in authentic Egyptian artifacts:

* **Real Tut mask** - Study photos of actual death mask
* **Canopic jars** - Authentic Egyptian vessels
* **Ankh symbols** - Traditional life symbols
* **Hieroglyphs** - Research actual hieroglyphs
* **Color schemes** - Gold, lapis lazuli blue, turquoise

**Note:** Historical accuracy is optional—gameplay and visual appeal matter more!

## Next Steps

* [[High Score Editor]] - Customize score displays
* [[Palette Editor]] - Create custom color schemes
* [[UI Graphics Editor]] - Edit other UI elements
* [[Tips and Tricks]] - Advanced treasure design techniques