# Corgi Render

**GPU path tracing for Houdini Solaris** &nbsp; · &nbsp; Windows x64 &nbsp; · &nbsp; NVIDIA RTX

**Beta 2** · Free for [non-commercial use](LICENSE.txt). Choose the ZIP that matches your exact Houdini build.

[Houdini 22.0.508 · ZIP](https://github.com/Buap/CorgiRender/releases/download/v0.1.0-beta.2/CorgiRender-0.1.0-beta.2-Houdini-22.0.508-win64.zip) &nbsp; / &nbsp; [Houdini 22.0.466 · ZIP](https://github.com/Buap/CorgiRender/releases/download/v0.1.0-beta.2/CorgiRender-0.1.0-beta.2-Houdini-22.0.466-win64.zip) &nbsp; / &nbsp; [SHA-256](https://github.com/Buap/CorgiRender/releases/download/v0.1.0-beta.2/SHA256SUMS.txt) &nbsp; / &nbsp; [Manual installation](INSTALL.md)

![Evening on the river, with a timber house, a boat and sunset reflected in the water](images/evening.jpg)

*Evening on the River* · The village, trees, water and sky were built procedurally. The original 4096 × 2048 frame traces 4.66 million triangles at 256 samples per pixel.

[Release notes](https://github.com/Buap/CorgiRender/releases/tag/v0.1.0-beta.2) &nbsp; / &nbsp; **[Artist guide](docs/README.md)** &nbsp; / &nbsp; [Material recipes](docs/materials.md) &nbsp; / &nbsp; [Report an issue](https://github.com/Buap/CorgiRender/issues/new/choose)

**[New in Beta 2](docs/beta2.md)** · Layer scratches and rust over paint, pair flakes with glints, add drip marks and inspect noisy regions of a multipart EXR. New AOVs separate direct and indirect transmission and identify surfaces in reflections and behind glass. [Beta 1](https://github.com/Buap/CorgiRender/releases/tag/v0.1.0-beta.1) remains available.

## The Kitchen · a 16-second loop

[![A late-night toast at a small kitchen table, with a mouse helping itself to cheese](images/kitchen.gif)](https://github.com/Buap/CorgiRender/releases/download/v0.1.0-beta.1/Kitchen_v09_1920_Loop.mp4)

**[Download the full loop · MP4 · 1920 × 1280 · 24 fps](https://github.com/Buap/CorgiRender/releases/download/v0.1.0-beta.1/Kitchen_v09_1920_Loop.mp4)** &nbsp; · &nbsp; [Scene credits](CREDITS.md)

Watch the corkscrew curls as Mateo lifts his glass. The animation was assembled in Blender and rendered in Houdini Solaris using Corgi Render. The main pass used 128 samples per pixel. A second camera followed Mateo's head for a 512-sample hair pass, composited with Cryptomatte. All 384 frames are in the MP4. The preview above runs at 12 fps.

## Night Shift

[![A mouse leaps above the keyboard beside a sleeping Mateo, matching the jump on the CRT screen](images/night-shift.png)](https://raw.githubusercontent.com/Buap/CorgiRender/main/images/night-shift.png)

*Player One fell asleep. Player Two took over.*

[Full-size PNG · 3840 × 1676](https://raw.githubusercontent.com/Buap/CorgiRender/main/images/night-shift.png) &nbsp; · &nbsp; [Scene credits](CREDITS.md#night-shift)

Animated in Blender, lit and shaded in Houdini Solaris, and rendered with Corgi Render at 768 samples per pixel.

## Work in Solaris

Select **Corgi Render** in the Solaris viewport to light a USD stage. Adjust materials interactively, then use a USD Render ROP for the final frame. Beta 2 targets Houdini **22.0.466** and **22.0.508** on Windows. Each build has its own ZIP and Houdini package file. No installer is needed.

| Workflow | Features to try |
|---|---|
| Look development | MaterialX, Corgi Noise, curvature and occlusion masks, weathering, mask preview |
| Scene assembly | USD proxies, instancing, UDIM textures, displacement and volumes |
| Compositing | Multilayer EXR, direct and indirect lighting, emission, transmission, light groups and Cryptomatte |

## Procedural materials · Fieldwork 52

![Blue tractor on a muddy road with dust and worn paint](images/fieldwork.png)

The tractor started as 123 meshes generated in Python. Its final look combines 18 editable materials. Curvature picks out worn paint, while proximity to the road controls where mud meets the tyres.

| Paint and metal | Rear assembly |
|---|---|
| ![Paint wear around the grille and headlamp](images/paint.png) | ![Rear view of the tractor in a studio](images/rear.png) |

### Let the ground shade the tyres

![Rear tyre comparison. Dry rubber on the left and soil transferred from the road on the right](images/contact.png)

The only change between these renders is the source group on the road. **Corgi Proximity Mask** controls how far the effect reaches. **Corgi Surface Blend** samples the road material at contact. [Build the effect](docs/materials.md#mud-from-the-road).

- **Dirt and wear** — combine ambient occlusion, curvature, position and noise. Preview the mask on your model before adjusting the finish.
- **Material blending** — drive colour, roughness, metalness and normals with one mask. Height Blend lets high spots show through a partial coat.
- **Weathering** — collect dust on upward-facing surfaces, break up chipped edges or place a waterline in world space.

### Blender workflows

**Available now** · Eight Blender-style MaterialX nodes, including Mapping, Noise Texture, Voronoi Texture and Brick Texture, inside the Corgi Render Material Builder. [See the complete list](docs/materials.md#blender-nodes).

**Planned** · A Blender → Houdini converter to transfer scenes and translate supported material graphs. Automatic conversion is outside the current beta. Coverage and release timing are still open.

## Mechanical Sky

![A brass orrery on an inlaid table illuminated by a lamp](images/orrery.png)

*Mechanical Sky* · A desk-sized solar system. The brass rings and fine gear teeth put small highlights and reflections side by side in a single 4K frame.

<details>
<summary>Open the close-up</summary>

![Detail of the miniature planets and concentric brass rings](images/gears.png)

</details>

## About these images

These are Corgi Render development renders of Houdini and USD scenes. The gallery shows display versions, including tone mapping and finishing. The scenes and tooling were built with AI coding assistance. See [scene credits](CREDITS.md) for third-party contributions.

## Beta notes

- **Free for non-commercial use.** Please read the [beta terms](LICENSE.txt) before using a build. This repository distributes documentation and packaged builds. The renderer source is private.
- An experimental image signature can be enabled for final batch renders. It modifies the RGB of Beauty and lighting passes and carries no user or machine identifier. [Details and settings](INSTALL.md#image-signature).
- Rare CUDA failures have been observed on long or demanding renders. Check output before starting a long sequence. Denoising can cause flicker on small moving highlights. Experimental texture streaming is still under evaluation.
- Please include the exact Houdini build, graphics card, driver, render mode and a small reproduction in [bug reports](https://github.com/Buap/CorgiRender/issues). Remove private paths and client assets first.
