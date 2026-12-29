# Material recipes

[Artist guide](README.md) · [Gallery](../README.md) · [Installation](../INSTALL.md)

**Beta 2** · Try [Scratches, Flakes, Glints, Rust and Leaks](beta2.md#five-surface-masks). For worn metal, connect Corgi Rust to the mask on Corgi Material Blender, then feed Corgi Scratches into the Rust node's Input Mask to confine oxidation to damaged paint.

Inside a Solaris **Material Library**, use Tab and search for **Corgi Render Material Builder**. The builder starts with an OpenPBR surface. For a faster start, create one of the prepared materials directly in the Material Library, assign it to a mesh and open the resulting graph.

| Start with | What to look for |
|---|---|
| Corgi Dirt Material | Dark residue around bolts and in seams |
| Corgi Edge Wear Material | Exposed edges on painted metal |
| Corgi Dust Material | Dust collecting on upward-facing surfaces |
| Corgi Weathered Paint Material | A worn finish on one object |
| Corgi Layered Paint Material | A connected example with several masks |

## Blend two finishes

![Worn paint, lamp and grille on the tractor](../images/paint.png)

**Corgi Material Blender** takes a lower and an upper set of surface properties. Black keeps the lower finish. White shows the upper finish. Grey blends them. It mixes base colour, specular roughness, metalness and normals before one OpenPBR surface. Arbitrary BSDF closures cannot be plugged into these property inputs.

1. Make the lower layer painted metal with a blue colour, roughness 0.3 and metalness 0. Make the upper layer dark brown, roughness 0.8 and metalness 0.
2. Connect the blender's `base_color`, `specular_roughness` and `base_metalness` outputs to the matching OpenPBR inputs. If using the normal output, supply both normals in the same space.
3. Set **Mask** to 0 and 1 in turn. Confirm that colour and highlight width both change. Now connect a mask such as **Corgi AO Dirt**.

## Break up dirt in seams

**Corgi AO Dirt → Corgi Mask Mixer → Corgi Material Blender → OpenPBR**

- Feed **Corgi AO Dirt** into **Base Mask**. Start with **Probe Radius** close to the width of the recess. The value is in scene units. A radius sized for a doorway will cover a small bolt.
- Feed **Corgi Noise** into **Layer Mask**. Start with Flake and choose **Multiply** on the mixer. Reduce **Layer Opacity** to restore more continuous dirt. Try **Subtract** for missing patches or **Max** to combine two masks.
- Use **Corgi Position Mask** to limit the effect to the lower panels. **Corgi Curvature Wear** targets curved edges. For exposed steel, feed its result into a second blender with a metallic upper layer.
- For a quick check, select a connected float-output node and invoke **Toggle Corgi Mask Preview**. Pick the output if prompted. This creates a temporary emission preview branch. Toggle again to return to the original branch. The display transform affects the on-screen greys.

The simpler **Corgi Dirt**, **Corgi Dust** and **Corgi Edge Wear** nodes accept external visibility or curvature information. For an automatic setup use the presets or the probe nodes above.

## Let relief influence a transition

Insert **Corgi Height Blend** before the blender. Connect the existing mask to **Coverage**. Supply **Lower Height** and **Upper Height** in the 0–1 range with white representing the high points. Begin with **Height Influence** at 0, then raise it. With mud over stone, higher parts of the lower layer can push through the transition. Full black and white stay fixed. This changes shading weights without displacing geometry.

## Mud from the road

![Dry rubber on the left. The same tyre sampling the road surface on the right](../images/contact.png)

In the Fieldwork test the road supplies the soil and the tyre receives it. Only the road's source group changes between these two renders.

1. On the road mesh author a **constant integer** USD primvar named `primvars:corgi:surfaceGroup` with value 1. Leave water, stones and rims outside that group.
2. On the tyre add **Corgi Proximity Mask**. Set **Source Group** to 1 and **World Direction** to `(0, -1, 0)` in a Y-up scene. Start with **Max Distance** near the intended mud height. Use **Penetration Allowance** for slight overlap at contact.
3. Preview the mask. If it is empty, check the tag on the actual mesh, the direction and the scale of the scene. The probe is directional. A nearby surface behind the probe will not contribute.
4. For a manually chosen mud finish use that mask on **Corgi Material Blender**. For the actual road material use **Corgi Surface Blend** instead. Set the same source group, put the rubber properties in **Lower**, and feed the proximity mask into **Amount**. Connect the resulting colour, roughness and metalness to OpenPBR.
5. To break the horizontal band, vary the blend distance with noise. Move the wheel away from the surface to check the falloff. This effect is evaluated at the current position. It does not record where the wheel has been.

## Weather, dust and procedural patterns

**Corgi Weathering** combines Cavity Dirt, Edge Wear and Settled Dust into one mask. Isolate one control at a time. Set Probe Distance and Edge Radius for the size of the feature, then bring up Breakup. Use Input Mask to restrict the area.

**Corgi Environment Mask** covers snow, rain, wind, sun and waterline effects in a Y-up scene. For a damp wall set Water Level Y in world space and soften the boundary with Shore Width. For wind or sun use a nonzero direction pointing toward the source. Shelter accounts for occlusion along that direction.

**Corgi Noise** produces a scalar pattern. Choose Object space to keep marks attached to a moving object, World for a shared field across objects, or UV or Custom for authored coordinates.

| Try these patterns | Starting point |
|---|---|
| Grain, Flake | Fine surface variation and chipped paint |
| Strata, Seep, Wisps | Layering, streaks and broken edges |
| fBm, Turbulence | Broad variation and irregular patches |
| Cells, Voronoi, Sparse Convolution | Cell boundaries and scattered detail |

## Blender nodes

Search for **Blender** inside the Corgi builder. These eight nodes ship in the beta and can be added manually.

| Node | Practical use |
|---|---|
| Blender Mapping | Transform texture coordinates. Rotation is in degrees. |
| Blender Image Texture | Sample an image |
| Blender Noise Texture | Add continuous variation |
| Blender Voronoi Texture | Form cells and boundaries |
| Blender White Noise Texture | Generate discrete random values |
| Blender Wave Texture | Make bands and rings |
| Blender Magic Texture | Try an interwoven colour pattern |
| Blender Brick Texture | Lay out repeating brickwork |

**Planned · Blender → Houdini conversion.** The goal is to transfer Blender scenes and translate supported material graphs into editable Houdini networks. The current release provides nodes for manual look development. It does not import a .blend file or promise a pixel match with Cycles.
