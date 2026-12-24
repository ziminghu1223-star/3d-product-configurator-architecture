# CAD to glTF Web Pipeline Checklist

Engineering manufacturers typically start from STEP, IGES, SolidWorks, or Rhino CAD assemblies that are far too dense for direct browser rendering.

## 1. Geometry & Scene Preparation

- **Separate moving / swappable assemblies**: Split configurable modules, fasteners, and replaceable parts into named sub-nodes before export so runtime code can toggle visibility or swap meshes cleanly.
- **Remove invisible internal geometry**: Strip concealed screws, internal ribs, and sealed cavity surfaces unless an [interactive 3D manual exploded view](https://www.3dintr.com/en/services/interactive-3d-product-manual/) explicitly reveals them.
- **Tessellate purposefully**: Use chord-height / angular tolerance tuned per part scale — curved housings and chrome edges need tighter normals than flat structural brackets.
- **Use mesh instancing**: Repeated components (bolts, feet, brackets, slats) should share geometry buffers rather than duplicating vertices.

## 2. Materials & Lighting Budget

- **Standardize PBR channels**: Target `glTF 2.0` (`KHR_materials_pbrSpecularGlossiness` avoided in favor of core metallic-roughness + `KHR_materials_clearcoat` / `sheen` where needed for automotive paint, coatings, or upholstery).
- **Bake ambient occlusion**: Bake subtle contact/crevice AO maps for static sub-assemblies instead of relying on expensive screen-space post-processing on mobile GPUs.
- **Normalize texture resolutions**: Resize diffuse/normal/roughness maps to power-of-two dimensions (`512`, `1024`, `2048`) and transcode with WebP or KTX2/Basis Universal when VRAM constraints apply.
- **Lock environment lighting**: Pair material presets with an HDRI environment map tuned for neutral color fidelity when building a [3D product color selector](https://www.3dintr.com/en/services/3d-product-color-selector/).

## 3. Delivery & Runtime Hygiene

- **Draco / Meshopt compression**: Compress geometry buffers (`KHR_draco_mesh_compression` or `EXT_meshopt_compression`) and serve assets over HTTP/2+ with immutable cache headers.
- **Progressive loading**: Load a base frame + low-overhead initial variant first, then lazy-fetch optional modules or secondary finish textures on demand.
- **Dispose GPU resources**: On unmount or variant replacement in single-page storefronts, explicitly dispose unused geometries, materials, and textures to avoid mobile Safari / WebView memory pressure.

## 4. Coordinate Normalization & Rule-Engine Handoff

- **Standardize units and axes**: Follow the `glTF 2.0` right-handed Y-up convention (`+X` width/right, `+Y` height/up, `+Z` depth/front, 1 scene unit = 1 meter) at export time, while recording display/engineering dimensions in explicit units (`mm` or `in`) inside the configuration schema (`docs/configurator-state-schema.json`).
- **Author deterministic mount sockets**: Export named empty nodes (mount points / attachment slots) for structural assemblies so `assemblyRules` and transform offsets map reliably without hardcoding arbitrary world coordinates.
- **Keep spatial validation deterministic**: Translate CAD clearance and envelope constraints into explicit `spatialInterferenceRules` and precomputed bounding tables rather than running live CAD B-Rep or arbitrary mesh-boolean interference analysis in the browser.

---

For project examples and custom engineering scope, see [INTR 3D Product Configurator Services](https://www.3dintr.com/en/services/3d-product-configurator/).
