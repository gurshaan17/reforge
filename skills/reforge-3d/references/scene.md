# Scene

A convincing scene comes from good source material, controlled light, and careful framing more than from effects.

## Choose the asset route honestly

Use the first route that can meet the quality bar:

1. **Supplied model, CAD, or scan** of the real product. Clean and retopologize it for the web.
2. **Licensed model or museum scan** whose terms permit the use. Verify the individual asset's licence and save the source.
3. **Procedural geometry** when the form suits it: packaging, bottles, cards, extruded marks, ribbons, tiles, simple hardware. Add accurate proportions, bevels, thickness, and seams.
4. **Pre-rendered frames or video** when the material is complex and the camera path is fixed.
5. **Layered photography** with depth, masks, and lighting when only good photos exist. This often beats a weak model, particularly for food, fabric, and people.

Do not ship assembled primitives as a realistic product. If the needed asset is unavailable, choose a concept that suits the available routes, or build a labelled stand-in and state exactly what must replace it. Never misrepresent the product's shape, colour, scale, or features.

## Choose the renderer

- Follow the project's existing choice.
- In React, use React Three Fiber when several components share scene state. Match its major version to React's.
- Use plain Three.js for one self-contained, heavily choreographed scene or a non-React site.
- Use CSS 3D or layered images for tilting cards and simple depth.
- Prefer WebGL for broad reach unless the project has verified WebGPU support and a fallback.

Check the installed library versions and their documentation before using version-sensitive APIs. Prefer one canvas per page; share it between views instead of creating a context per card.

## Build the look in a still

Work in this order and capture each stage:

1. **Silhouette:** recognizable in flat grey. Use a longer lens, about 20–35° vertical field of view, for products and portraits. Wide lenses suit spaces and speed.
2. **Light:** a large soft key, a weaker fill, and an edge light to separate the form. Reflective materials need shapes to reflect, so use an environment map or area-like panels. More point lights rarely help.
3. **Material:** believable base colour and roughness first. Break up perfect surfaces with subtle roughness or normal variation. Real edges catch light, so add small bevels.
4. **Grounding:** contact shadow or occlusion, correct scale, and background light that agrees with the object.
5. **Finish:** restrained grain, depth of field, or bloom only if the image still works without it.

| Material | What makes it convincing | Watch for |
| --- | --- | --- |
| Metal | High metalness, varied roughness, long softbox reflections | Black metal with nothing to reflect |
| Glass or liquid | Thickness, tint, edge highlights, something visible behind it | Expensive transmission on phones |
| Stone or ceramic | Broad highlights, fine colour variation, soft edges | Plastic-looking clearcoat |
| Fabric or paper | High roughness, sheen or fibre detail, real folds | Smooth, inflated surfaces |
| Food | Moist highlights, irregularity, warm translucent edges | Uniform texture and perfect symmetry |

Mark colour textures as sRGB and leave roughness, metalness, normal, and occlusion maps as linear data. Choose tone mapping deliberately: a cinematic curve can shift product colours, so compare swatches with the real item. Avoid applying tone mapping or output conversion twice when adding post-processing.

## Frame and prepare the asset

- Set the camera from the object's bounds and the available layout area, not from magic numbers for one viewport. Define separate portrait framing.
- Give moving parts sensible pivots, names, and separation in the source model.
- Bake lighting that never changes. Use normal maps for detail that does not affect the silhouette.
- Compress geometry with Meshopt or Draco. Prefer KTX2 for GPU memory on texture-heavy scenes; WebP and AVIF reduce download size but decode to full-size textures.
- Remove unused nodes, materials, animations, and hidden geometry.
- Render a matching still from the final camera for first paint and fallback, so the handoff does not jump.
