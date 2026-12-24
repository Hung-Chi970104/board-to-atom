# Board to atom: the prompt

One zoom from a circuit board down to the atoms inside its chip, 50 million times closer. This is the prompt that makes it.

**How to use it:** copy the whole block below into an AI that can write and run code on your computer, such as Claude Code. You need a real graphics card. Yours won't come out identical: it's the same trip, with your AI's own details.

```text
Make a photoreal 26-second vertical video (1080 x 1920, 30 fps, silent): one unbroken camera move from a circuit board on a desk down to the atoms inside its chip, 50 million times closer, then a fast snap back to the first frame so it loops. No stock footage, no image or video models. Build the whole world in code and render it yourself on my graphics card.

Work on your own until it's finished. Look at your own frames often and fix whatever looks fake before you show me.

HOW TO BUILD IT
- One HTML page with a WebGL2 fragment shader that ray marches signed distance fields and path traces everything: several light bounces, soft shadows, real depth of field, motion blur. Give every sample its own moment inside the exposure, or the snap back shows ghost rings. Average many samples per frame, then denoise (Intel Open Image Denoise, which also ships inside Blender; otherwise use more samples).
- Drive it from a script with headless Chrome on the real graphics card (on Windows, try --use-angle=vulkan). Print the renderer's name and stop if it says SwiftShader or an integrated chip. Save every frame as an image, resume where it stopped, then join them with ffmpeg.
- The zoom covers almost 8 powers of ten, more than a 32-bit float can hold. Put one atom at the exact origin and always aim at it. Use two scenes that share that origin: one in millimetres (board, package, die), one in nanometres (wiring, transistors, atoms). Swap between them at about 2.6 mm away.
- At the swap both must look the same. Draw the die's surface and the top four wiring layers with the same code in both, and use the same lights, set as directions infinitely far away. Render that moment in both and compare: under 1% difference.

THE CAMERA
- Distance goes from 7.2 cm to 1.45 nm. Move at a steady rate in log10(distance), never in distance itself.
- 20.6 s going in, 3.4 s still on the atoms, 1.7 s snapping back, 0.3 s of rest. Ease the start and the stop. Slow down a little around 4 mm, 40 µm, 110 nm and 16 nm.
- The lens sees 35 degrees from top to bottom. Start about 57 degrees off straight down, flatten to about 40 over the die, and end almost side-on at 85 degrees. Turn slowly the whole way, about 65 degrees in all. Add a tiny sway that ends where it began.

WHAT WE PASS, TO SCALE
1. A green circuit board: solder mask over copper traces, tiny brown and black parts, silver cans, a little dust. In the middle, a dark ceramic chip package about 22 mm wide with its lid off, a gold frame, gold legs, and rows of thin gold bond wires going down to the silicon.
2. The die, about 8 mm wide: a patchwork of rectangles in muted green, violet and tan, with the faint rainbow a real die has under a lamp. These colours are only a tint on the top wiring, block by block. The block the camera falls into is copper-tan, so it turns into plain copper with no change of colour.
3. Copper wiring: ten layers of straight bars, each layer at right angles to the one below. The finest repeats every 28 nm and each layer up is twice as big. Small posts join the layers. Cut a square opening through them, stepped like an upside-down pyramid: in each layer the hole is about four bar spacings wide, so the camera never hits a wall and the next finer layer always shows inside. A few soft blue pulses run along the wires, on about one wire in fifteen. Leave them off the top two layers and the bottom two.
4. Transistors: silicon fins 28 nm apart, about 6 nm wide at the top and 50 nm tall, passing through a dark metal gate, with a thin gold-coloured insulating layer round each fin. Cut the fins off flat just in front of one gate, so we look at their ends: a row of tall thin posts in front of a dark wall.
5. Atoms: the fins are made of them. Use silicon's real crystal, the diamond lattice with a 0.5431 nm cell, so neighbours sit 0.235 nm apart. Turn it 45 degrees, so looking at the end of a fin shows open six-sided rings. Steel-blue balls about 0.15 nm across, joined by bonds about 0.07 nm thick that melt smoothly into the balls and look like polished copper, not plastic, with a faint warm glow from inside. Our atom sits on the end face of a fin, 4 nm below its top. End with it in the middle of the frame.

THE LOOK
- A product photographer's studio: one big soft light, a cool strip behind, a low warm light from the side. Shallow focus at every scale, as if through a macro lens. Fine scratches and small unevenness on every metal, nothing perfectly clean. No neon, no lens flare, no sci-fi screens.
- Metal mirrors the big light, so keep the highlights on copper copper-coloured, never white. If one exposure can't serve every scale, let it drift slowly, like a camera on auto.

THE RULE THAT MATTERS MOST
Nothing may appear. Every wire, fin and atom exists from the first frame and only gets bigger. Never fade, grow or switch on a thing because the camera got close.
- The one exception is a pattern too fine for the picture. When it gets down to about 3 to 1.5 pixels, draw a flat surface in its average colour, picked at random per sample so no line shows.
- Don't guess that colour. Render the same spot both ways from the real camera angle, compare, and correct the flat one until they match within 2%. Do it for the copper and for the fins made of atoms, and again whenever you change a light or a material.

THE WORDS
White, extra bold Inter, centred, soft black shadow, no boxes or outlines. One text 15% down from the top, one 66% down.
- Top, first 2.6 s: "Keep zooming into a chip till you hit atoms". After that, a live number such as "460x": the starting distance divided by the current one, two figures only.
- Below: "Copper wiring", "The switches", "Atoms", each only while it's on screen.

CHECK BEFORE YOU SHOW ME
- Render 12 small test frames across the zoom, look at every one, and fix the worst first. Do this at least three times before the full render.
- Time a full-size frame and tell me how long the whole render will take. If it's more than two hours, use fewer samples and lean on the denoiser: 16 samples a frame is enough.
- After the render, plot the average colour of every frame. Any sudden step on the way in is a bug: find it and fix it.
- The last frame must match the first.
```

Made by [@hungchi0104](https://www.instagram.com/hungchi0104/)
