VERNIER CALIPER WEBSITE UPDATE

This update keeps the original Onshape GLB file byte-for-byte unchanged.
It does not edit the model geometry, mesh positions, dimensions, colours, textures,
scale markings, or component shapes. The moving Part 2 assembly is only attached
to the website's slider group so the existing jaw control can move it.

Changes in script.js are limited to:
- framing the original model larger when the page opens;
- allowing much closer camera zoom (buttons and pinch gesture);
- slightly adjusting scene lighting for a softer highlight without rewriting
  the model's materials.

Upload these three files to the repository root, replacing the existing files:
index.html
script.js
verniercaliper.glb

The GLB included here is the original uploaded Onshape export. Do not rename it.
The browser also needs internet access to load Three.js and the Draco decoder.
