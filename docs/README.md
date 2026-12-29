# Corgi Render · Artist guide

[Beta 2 guide](beta2.md) · Surface finishes, transmission AOVs, secondary surface IDs, Noise Inspector and local diagnostics.

[Overview](../README.md) · [Install](../INSTALL.md) · [Material recipes](materials.md) · [Beta builds](https://github.com/Buap/CorgiRender/releases)

Start with a small lit scene. Once it works, try a preset on an object with seams or bevels. A perfectly smooth sphere is useful for lighting but gives a dirt mask very little to work with.

## Your first frame in Solaris

1. Open a new scene, switch to **Solaris** and work in `/stage`. Add a **Sphere** LOP at the origin. Use a radius of 1.
2. Connect a **Light** LOP. Choose a sphere light and move it above and to one side of the object, for example to `(3, 4, 3)`. Adjust its exposure until you can read the form.
3. Add a **Camera** looking along its default negative Z axis. Set its primitive path to `/World/cam`, translate it to `(0, 0, 6)` and look through it in the viewport.
4. Choose **Corgi Render** in the viewport renderer menu. Move the light. The highlight should follow. If the image stays black, check that the final LOP has its display flag set and that the light and camera are present in the Scene Graph Tree.
5. Add a **Material Library**. Inside it, use Tab → **Corgi Render Material Builder**. Name the builder `paint`. On the OpenPBR surface choose a saturated base colour and set Specular Roughness near 0.3. Return to the stage.
6. Add **Assign Material**. Pick the sphere in the primitive field and the exported material in the material field. With the default material prefix the path is `/materials/paint`. Use the actual path in the Scene Graph Tree if you changed the prefix.
7. Add **Render Settings** downstream. Choose `/World/cam` and start at 960 × 540. On the Corgi Render tab enable the overrides you want to author. Try **Max Samples** 64 for the first frame.
8. Connect **USD Render ROP**. Choose **Corgi Render**, select the Render Settings primitive from the stage and set Output Picture to an EXR in a writable folder without spaces. Render one frame to disk. To validate a single EXR product, select the ROP and invoke **Toggle Corgi Checked EXR** before rendering. Run it again to restore the normal husk command.

SideFX references for the host nodes · [Material Library](https://www.sidefx.com/docs/houdini/nodes/lop/materiallibrary.html) · [Assign Material](https://www.sidefx.com/docs/houdini/nodes/lop/assignmaterial.html) · [Render Settings](https://www.sidefx.com/docs/houdini/nodes/lop/rendersettings.html) · [USD Render ROP](https://www.sidefx.com/docs/houdini/nodes/lop/usdrender_rop.html)

## Choosing settings

| What you see | First adjustment |
|---|---|
| Noise in a few regions | Raise **Max Samples**. Lower **Adaptive Error Threshold** if the renderer stops sampling too early. Zero disables adaptive stopping. |
| A slow viewport after every drag | Increase **Viewport Refine Delay**. This affects viewport interaction only. |
| Black regions behind several panes of glass | Check **Refraction Depth** and **Max Trace Depth**. **Transparency Depth** handles cutouts. |
| Fine highlights flickering across frames | Compare a short crop with **Denoise** off. Inspect a sequence before deciding on final sampling. |
| A large frame exhausts GPU memory | Try a **Bucket Size (Pixels)** of 512 in batch mode. Geometry and textures still need memory. |
| A changed file looks stale | Use **Reload Corgi Render Textures**. For a single image use **Reload One Corgi Render Texture**. |

## Light passes and EXR

For a raw additive composite turn off denoising. Create [Render Vars](https://www.sidefx.com/docs/houdini/nodes/lop/rendervar.html) with the following source names, using source type **Raw**. Include them in a [Render Product](https://www.sidefx.com/docs/houdini/nodes/lop/renderproduct.html) linked to your render settings. Keep colour contributions in linear light until the end.

| Source names | Use |
|---|---|
| `color` | RGBA reference Beauty |
| `emission`, `transmission` | RGB contributions from directly visible emission and transmission |
| `diffuse_direct`, `diffuse_indirect` | Direct and indirect diffuse RGB |
| `specular_direct`, `specular_indirect` | Direct and indirect specular RGB |
| `diffuse`, `specular` | Combined alternatives to the two pairs above |
| `N`, `P`, `depth`, `albedo`, `motionVector` | Technical data, excluded from the sum |

Add the six RGB contributions. Keep Beauty alpha separately. With the combined passes the equivalent expression is **emission + diffuse + specular + transmission**. Avoid double counting either pair. Light groups offer a separate way to balance the lighting. Denoised Beauty will differ from a sum of unfiltered passes.

## Reusable USD proxies

1. Select the source LOP and invoke **Corgi Proxy Export**. Pick a USD root primitive and a new folder name under an existing directory. Export a new version into a sibling folder.
2. Keep `Asset.usda`, `Geometry.usdc` and the textures together. Check external dependencies, including UDIM tiles. Nested references may still point outside the folder.
3. Choose **Corgi Proxy Loader**, select `Asset.usda` and choose a free primitive path. Match scene units and up axis. Use Bounds for layout and Render to inspect the full asset.
4. For a material variation, set **Material Override** to an existing USD material path on the loader input. To update selected loaders together use **Switch Asset Version**.

**Animated** export reads authored USD transform and fixed-topology mesh point samples. Bake procedural animation into USD samples before exporting. A static export expects static data.

## When something goes wrong

Check the [package and output path notes](../INSTALL.md). For a GPU error save the first error message, exact Houdini build, driver and scene settings. Verify the last written EXR before resuming. [Report a reproducible problem](https://github.com/Buap/CorgiRender/issues/new/choose) with private paths and client data removed.
