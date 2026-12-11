# CraftyAvatar — A Minecraft Skin Template Pack

CraftyAvatar is a Minecraft skin template built as a clean, editable 64x64 SVG texture that follows the standard Minecraft skin UV layout, including head, hat overlay, body, arms, legs, and all overlay regions. Every face of the model (top, bottom, right, front, left, back) is laid out at the exact pixel positions Minecraft expects, with each skin pixel represented by one SVG unit, so the template stays crisp and pixel-perfect at any export scale. It ships with a color-blocked example design (teal shirt, red accents, purple and green overlay layers) that you can recolor directly in the SVG source or after exporting to PNG, making it a fast starting point for custom player skins in Java Edition.

## Install

1. Download or clone this repository, or purchase and download the pack from the EnderDevelopment marketplace.
2. Locate the template file at `assets/skins/skin_template_64.svg`.
3. Open the SVG in any editor that supports SVG (Inkscape, Adobe Illustrator, Figma, or a plain text editor to edit the hex color values directly).
4. Recolor the rectangles to design your own skin, keeping every rectangle's x, y, width, and height unchanged so the UV mapping stays valid.
5. Export the finished artwork as a PNG at exactly 64x64 pixels (exporting at 640x640 and downscaling to 64x64 with nearest-neighbor also works).
6. Rename the exported file to any name you like, for example `myskin.png`.

## Use

1. Launch Minecraft Java Edition and open the launcher.
2. Go to the Skins tab (or visit minecraft.net and open your profile's skin section).
3. Click New Skin, choose the Classic (64x64) model, and select your exported PNG file.
4. Save and apply the skin, then start the game.
5. In-game, verify the skin by pressing F5 to cycle camera views.
6. To iterate, edit the SVG, re-export the 64x64 PNG, and re-upload — the layout regions never need to change.

---

More Minecraft texture projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/2bff9f22-c71d-4f55-bf49-aae5ce0384c8?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=2bff9f22-c71d-4f55-bf49-aae5ce0384c8
