# Manual installation

Use the ZIP matching **the entire Houdini build number** on Windows x64 with an NVIDIA RTX GPU. Look up the build in Help → About Houdini. Each archive contains one build and one matching JSON file. The two versions can share the same Houdini preferences directory.

1. Close Houdini. Get the matching package from [Releases](https://github.com/Buap/CorgiRender/releases). Choose an asset named `CorgiRender-0.1.0-beta.2-Houdini-22.0.508-win64.zip` or the corresponding 22.0.466 build. GitHub's automatic source archives contain the public documentation and gallery only.
2. Extract the folder somewhere permanent, for example `D:/Renderers/CorgiRender-22.0.508`. The folder should contain `houdini`, `plugin` and the package JSON.
3. Open `CorgiRender-22.0.508.json` in a text editor. Change **only** the value of `ABSRENDER_ROOT` to the extracted folder. Use forward slashes. Keep the quotes and the build condition.

   ```json
   { "ABSRENDER_ROOT": "D:/Renderers/CorgiRender-22.0.508" }
   ```

4. Copy the edited JSON file into your Houdini user packages folder. On a default Windows installation this is `Documents/houdini22.0/packages`. Create the `packages` directory if necessary. With custom preferences use `$HOUDINI_USER_PREF_DIR/packages`. Keep the version in the filename. For 22.0.466 use its matching file and directory throughout.
5. Start Houdini, open Solaris and select **Corgi Render** in the viewport renderer menu. Try a sphere with a ground plane, a light and a camera before loading a large stage.

See [SideFX's package guide](https://www.sidefx.com/docs/houdini/ref/plugins.html) for alternate preference locations and package diagnostics.

## Image signature

The beta includes an experimental, shared NC1 pattern. The default package leaves it off. To opt in, set `ABSR_OUTPUT_SIGNATURE` to `NC1` in the package JSON instead of `off` and restart Houdini. Switch it back to `off` to disable it.

In this mode final batch renders carry a fixed RGB variation of up to ±1% in linear light. The same factor is applied to Beauty and each lighting contribution so the mark survives a normal additive composite. Alpha, IDs, Cryptomatte, technical passes and interactive previews are excluded. The renderer also reports the scheme version in EXR metadata. NC1 does not identify a user or device. It can become visible on smooth surfaces and may disappear after processing. It cannot establish authorship.

## Rendering and troubleshooting

- For an optional local troubleshooting report, use **Corgi Render Diagnostics** in the Solaris network Tab menu before reproducing the issue. [Review the data and how to share it](https://github.com/Buap/CorgiRender/blob/main/docs/beta2.md#local-diagnostics).

- **Use an output directory without spaces for Checked EXR**, for example `D:/renders/shot01`. On Houdini 22.0.508 the prerender check failed when the output folder contained a space. The plugin itself can be installed in a folder with spaces.

- For disk output select Corgi Render on the USD Render ROP. The **Corgi Checked EXR** shelf action enables output validation for a single EXR product. It uses Houdini's bundled Python and husk. A zero exit status from plain husk alone is insufficient to confirm a good frame.
- For a raw additive composite disable denoising and add emission, diffuse direct and indirect, specular direct and indirect, and transmission in linear space. Combined diffuse and specular replace their respective pairs. Avoid adding the light groups again.
- If the renderer is missing, verify the exact build, JSON syntax, extraction path and that the file extension is `.json`. Remove duplicate Corgi or legacy ABsRender package entries for the same build. Check the Package Browser in Houdini.
- To update, close Houdini, extract the new package into a separate directory and replace the matching JSON with the new edited copy. To uninstall, close Houdini and remove that JSON. The extracted directory can then be removed. Keep your scenes and textures separately.
