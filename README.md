# Interactive 3D Product Configurator Architecture

Reference architecture notes, CAD-to-glTF optimization checklists, and decoupled variant state patterns for browser-based B2B 3D product configurators, interactive 3D manuals, and finish selectors.

Maintained by **[INTR](https://www.3dintr.com/)** — Custom Interactive 3D Web Experiences for manufacturers (Chongqing, China).

---

## 1. Choosing the Right Browser 3D Format

Before building WebGL/Three.js scenes or exporting CAD assemblies, match the interaction model to the buyer workflow:

| Experience Type | Core Buyer Task | Reference Guide |
|---|---|---|
| **3D Product Configurator** | Assemble modules, switch parts, enforce SKU constraints, output BOM / quote / cart state | [How to build a 3D product configurator](https://www.3dintr.com/en/how-to-build-3d-product-configurator/) |
| **Interactive 3D Product Manual** | Inspect assemblies via exploded views, callouts, and guided assembly/service steps | [How to create interactive product documentation](https://www.3dintr.com/en/how-to-create-interactive-product-documentation/) |
| **3D Product Color Selector** | Compare surface coatings, metallic/matte finishes, and textures under consistent lighting | [3D Color Selector overview](https://www.3dintr.com/en/services/3d-product-color-selector/) |
| **Viewer vs Configurator** | Decide whether buyers only need orbit/zoom inspection or rule-driven variant logic | [3D product viewer vs configurator](https://www.3dintr.com/en/3d-product-viewer-vs-configurator/) |

---

## 2. Three-Layer Runtime Separation

A maintainable production configurator separates product rules from rendering internals:

```
+-------------------------------------------------------------------+
| 1. UI & Commerce Integration Layer                                |
|    - Variant controls, dimension readouts, quote / Shopify / ERP  |
+-------------------------------------------------------------------+
                                  |  typed state dispatch / selectors
                                  v
+-------------------------------------------------------------------+
| 2. Configuration Rules & BOM Engine (pure TypeScript / JSON)      |
|    - Valid combinations, mutually exclusive parts, SKU mapping    |
|    - See: docs/configurator-state-schema.json                     |
+-------------------------------------------------------------------+
                                  |  resolved scene directives
                                  v
+-------------------------------------------------------------------+
| 3. WebGL / Three.js Scene Runtime                                 |
|    - glTF/GLB instancing, PBR material swaps, camera presets      |
|    - Asset pipeline: docs/cad-to-gltf-pipeline.md                 |
+-------------------------------------------------------------------+
```

Keeping layer 2 completely independent of Three.js allows the exact same SKU validation and pricing/quote rules to run on both the browser client and backend order endpoints.

---

## 3. Case Study References

- **Modular E-Commerce Configuration**: [Outer — Shopify 3D Outdoor Furniture Configurator](https://www.3dintr.com/en/cases/outer-shopify-product-configurator/)
- **Interactive Technical Documentation**: [AP Technologies — Interactive 3D Catheter Product Manual](https://www.3dintr.com/en/cases/interactive-3d-catheter-product-manual/)
- **C2M Vehicle Customization**: [ZONSEN — C2M Interactive 3D Motorcycle Configurator](https://www.3dintr.com/en/cases/c2m-motorcycle-customization/)

---

## 4. Additional Reading

- [CAD to glTF Web Pipeline Checklist](./docs/cad-to-gltf-pipeline.md)
- [Variant State & Rule Schema Example](./docs/configurator-state-schema.json)
- [Custom 3D Product Configurator vs SaaS Platforms](https://www.3dintr.com/en/blog/custom-3d-product-configurator-vs-saas/)
- [About INTR](https://www.3dintr.com/en/about/)
