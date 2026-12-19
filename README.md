
🎯 PUBG Mortar / Distance Calculator

A web tool for measuring distance and aiming the mortar in PUBG.
Pure HTML+JS, serverless — ideal for GitHub Pages.

Features

• Map selection on the side
• Mouse wheel zoom (toward the cursor position) + panning/dragging (RMB / middle mouse button)
• − / 100% / + buttons at the bottom (clicking the percentage fits the map to the screen)
• Two LMB (left-click) points → distance in meters
• 100 m grid with on/off toggle (bold lines = 1 km)
• Kilometer labels (on/off)
• "Open in window" button — an always-on-top mini-window (even over the game in "Fullscreen (Borderless/Windowed)" mode) with map selection inside. Works in Chrome / Edge / Opera 116+ (Document Picture-in-Picture API)

How to Add Maps

Place HD map images (square, e.g., 4096×4096 PNG) into the maps/ folder:
maps/erangel.png, maps/miramar.png, maps/taego.png, maps/deston.png,
maps/rondo.png, maps/vikendi.png, maps/sanhok.png, maps/paramo.png,
maps/karakin.png, maps/haven.png
Official maps: pubg.com

Tiled Maps (Erangel, Miramar, Vikendi, Sanhok, Paramo)

Sliced from official 8192×8192 PUBG maps (https://github.com, Assets/Maps/*_Main_High_Res.png) into 1×1 km squares: maps/<id>/preview.jpg (2048 px, the entire island) + maps/<id>/<row>_<column>.jpg.
When zooming in, only visible squares are loaded. In the MAPS array, such maps are marked with tiles:true.
Paramo is taken from the 2022-11 version of api-assets (commit ec97a270fd): in Update 31.2 (2024), the towns of Capaco, Atahul, Helipad, and Makalpa were removed from the map, whereas in the 2022 version they are built up and labeled — just like on pubg.com.
Map sizes are already defined in index.html (the MAPS array, size field in meters).
To add or remove a map, simply edit this array.

Publishing on GitHub Pages

1. Create a repository (or use an existing one).
2. Upload index.html, README.md, and the maps/ folder with images.
3. Go to Settings → Pages → Source: main / root → Save.
4. Within a minute, the site will be live at https://YOUR_USERNAME.github.io/REPO_NAME/.
5. Paste this link into your Steam guide.
made by horsse — improved build