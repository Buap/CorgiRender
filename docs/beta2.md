# Corgi Render Beta 2

[Installation](../INSTALL.md) · [Artist guide](README.md) · [Material recipes](materials.md)

## Five surface masks

Inside a Corgi material builder, press Tab and search for the names below. Each node outputs a float from zero to one. Connect it to **Mask** on Corgi Material Blender or use it to mix two roughness values. Preview the mask before tuning the colours. **Input Mask** limits each effect to a painted or procedural region.

| Node | Starting point |
|---|---|
| Corgi Scratches | Use UV coordinates and rotate Angle along the brushing direction. Mix roughness from 0.18 to 0.48. Increase Cut Width if subpixel lines flicker. |
| Corgi Flakes | Mix a painted surface and a brighter metallic layer. Lower Size for finer grains. Check the effect at delivery resolution. |
| Corgi Glints | Match the Flakes coordinates, Size, Seed, Coverage and Irregularity. Use the glint mask to lower roughness inside the flakes. Angular Spread changes how many glints appear as the camera moves. |
| Corgi Rust | Blend metal into a rough oxide layer. Connect AO visibility, where white means open, to bias corrosion toward cavities. Adjust Amount and Pitting together. |
| Corgi Leaks | In UV space select Y up, Source Height 0.85 and Maximum Length 0.8. The streaks run down from that line. In object space adjust the height and length in object units. |

Object space follows rigid animation. World space anchors the pattern in the scene. For deforming geometry use UVs or feed a rest position into Custom Position with Coordinates set to Custom. Glints is a view-dependent mask. It does not simulate a separate microfacet scattering model.

## Light paths and IDs

Create raw RenderVars with matching names and source names. Add them to the render product. Use float32 for the diagnostic planes and preserve integer IDs. Turn off denoising when comparing a linear additive composite with Beauty.

| Name | Type | Meaning |
|---|---|---|
| `transmission_direct` | color3f | Light sampled through the first transmission event or reached on its next segment |
| `transmission_indirect` | color3f | Light arriving after additional scattering, including a second glass interface |
| `reflectionPrimId` | int | Surface hit on the first glossy reflection |
| `refractionPrimId` | int | First different primitive along a path of transmission events. The exit of the same glass prim is skipped. |
| `corgiMaterialId` | int | Local material index at the camera surface |
| `noiseStdError` | float | Estimated standard error of the raw pixel's mean luminance, before denoising |
| `sampleCount` | float | Samples accumulated at this pixel |

Add the two transmission passes **in place of** the combined `transmission` pass. Keep the existing diffuse, specular and emission terms. The two additional LPE aliases are `C<T.>L` and `C<T.>.+L`.

The ID passes follow a single sampled path. An environment miss or an unsampled branch has no surface ID. A rough reflector can produce different IDs on adjacent pixels. Use these passes to diagnose the scene. For coverage mattes use Cryptomatte. IDs may change when the scene is reloaded.

## Noise Inspector

1. Save a multipart EXR with `noiseStdError` and `sampleCount`. Add `corgiMaterialId`, `primId`, the lighting passes and any light groups named `LightGroup_NAME` for context.
2. In the Solaris network Tab menu choose **Corgi Noise Inspector** and select one finished EXR.
3. Enter X and Y from the top left of the data window, then width and height in pixels. Start with a 256 × 256 patch around a noisy reflection. The limit is 1,048,576 pixels.
4. Compare the median and 95th percentile of the estimated error. Pixels below two samples are excluded when sample counts are present. A zero value at one sample means insufficient data.

The tool ranks IDs and light contributions at pixels with positive error at or above the 90th percentile. A bright pass may be clean. To check a suspected light, isolate it and render again with another seed. The estimate uses raw sample moments and can be affected by adaptive sampling and rare paths.

## Local diagnostics

Diagnostics are off by default. In the Solaris network use **Tab → Corgi Render Diagnostics**. Enable logging before starting a fresh render, reproduce the issue, then turn logging off. For a separate batch process set `CORGI_DIAGNOSTICS=1` in its launch environment.

Open the folder from the same tool or visit `%LOCALAPPDATA%/CorgiRender/Diagnostics`. Review the newest `Corgi-*.jsonl` in a text editor. It contains checkpoints, build and GPU information, render settings, memory figures and error categories. The CUDA API compatibility number is distinct from the installed driver version. The last checkpoint may be all that survives a crash.

Nothing is uploaded automatically. To report an issue, share only the reviewed report and reproduction details you are comfortable making public. Include the graphics driver version separately. Remove local reports when no longer needed. After a fatal CUDA error restart the affected render process and verify output frames before continuing.
