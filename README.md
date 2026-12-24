# Interactive 3D Product Configurator Architecture

**INTR** is a custom interactive 3D web development studio founded in 2017, building browser-based 3D product configurators, interactive 3D product manuals, interactive product pages, and 3D product color selectors for manufacturers and product brands.

Using **Three.js**, **WebGL**, and **glTF**, this repository documents reference architecture patterns, CAD-to-glTF optimization checklists, and decoupled state/rule schemas for production browser 3D systems. Projects are custom-built and independently delivered, with integration scope determined by actual business requirements and source code / project files delivered per contract agreement.

Website: **[https://www.3dintr.com/](https://www.3dintr.com/)** | Location: Chongqing, China

---

## 1. Choosing the Right Browser 3D Format

Before building WebGL/Three.js scenes or preparing CAD assemblies, match the interaction model to the buyer or technical workflow:

| Experience Type | Core Buyer / Engineering Task | Reference |
|---|---|---|
| **3D Product Configurator** | Assemble modules, switch parts, enforce SKU and spatial rules, calculate itemized pricing and overall dimensions | [3D Product Configurator Services](https://www.3dintr.com/en/services/3d-product-configurator/) · [What is a 3D Product Configurator?](https://www.3dintr.com/en/what-is-a-3d-product-configurator/) |
| **Interactive 3D Product Manual** | Inspect assemblies via exploded views, annotations, pagination, and guided step-by-step product exploration | [Interactive 3D Product Manual Services](https://www.3dintr.com/en/services/interactive-3d-product-manual/) |
| **Interactive 3D Product Page** | Present complex structures, material details, and key selling points directly inside a web product page | [Interactive 3D Product Page Services](https://www.3dintr.com/en/services/interactive-3d-product-page/) |
| **3D Product Color Selector** | Compare coatings, metallic/matte finishes, and surface textures under consistent calibrated lighting | [3D Product Color Selector Services](https://www.3dintr.com/en/services/3d-product-color-selector/) |
| **Viewer vs Configurator** | Decide whether buyers only need orbit/zoom inspection or rule-driven variant logic | [3D Product Viewer vs Configurator](https://www.3dintr.com/en/3d-product-viewer-vs-configurator/) |

---

## 2. SaaS vs Platform Customization vs Custom Development

Choosing how to build a 3D product configurator depends on rule complexity, UI control, existing storefront architecture, and long-term ownership requirements:

| Comparison Dimension | SaaS | Platform Customization | Custom Development |
|---|---|---|---|
| **Product Rules** | Within platform capabilities | Extensible | Designed around exact product logic |
| **UI Customization** | Constrained by platform | Partially controllable | Highly controllable |
| **Data Integration** | Depends on API and plan | Depends on platform capabilities | Integrated per project scope |
| **Cost Structure** | Subscription and usage fees | Platform fees + customization fees | Project development and operating costs |
| **Source Code Delivery** | Subject to platform policy | Subject to contract and platform limits | Per contract agreement |
| **Long-Term Maintenance** | Platform vendor and internal team | Shared responsibility | Per delivery and maintenance agreement |

For a full breakdown of trade-offs and selection criteria, see [Custom 3D Product Configurator vs SaaS](https://www.3dintr.com/en/blog/custom-3d-product-configurator-vs-saas/).

---

## 3. Three-Layer Runtime Separation

A maintainable production configurator separates product logic from WebGL rendering internals:

```
+-------------------------------------------------------------------+
| 1. UI & Storefront / Quote Integration Layer                      |
|    - Variant controls, live X/Y/Z dimension readouts, itemized    |
|      pricing summary, cart / RFQ handoff per project scope        |
+-------------------------------------------------------------------+
                                  |  typed state dispatch / selectors
                                  v
+-------------------------------------------------------------------+
| 2. Configuration Rules, Dimensions & Pricing Engine (JSON / TS)   |
|    - Dependency, Exclusion, Assembly & Spatial Interference rules |
|    - Overall X/Y/Z dimensions + base & option pricing calculation |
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

### Rule Engine vs Automated CAD Geometric Interference Analysis
In browser-based configurators, **rule-based spatial interference validation** is intentionally distinct from **automated CAD geometric interference analysis**:
- The **rule engine** evaluates deterministic engineering rules (declared attachment slots, clearance envelopes, mutually exclusive assemblies, and parametric dimension sums) derived from manufacturer specifications.
- It does **not** run live B-Rep solid modeling or arbitrary mesh-to-mesh boolean collision checks in the browser. Keeping this boundary explicit prevents unpredictable runtime latency while ensuring deterministic, auditable validation shared across frontend and backend systems.

---

## 4. Industry Solutions & Project References

INTR clearly distinguishes verified client deliveries (**REAL PROJECT**) from internal technical showcases (**DEMO**):

### Industry Solutions Overview

| Industry Solution | Paired Project / Showcase | Status |
|---|---|---|
| [Furniture](https://www.3dintr.com/en/solutions/furniture-3d-configurator/) | [Outer — Shopify 3D Product Configurator](https://www.3dintr.com/en/cases/outer-shopify-product-configurator/) | `REAL PROJECT` |
| [Fitness Equipment](https://www.3dintr.com/en/solutions/fitness-equipment-3d-configurator/) | [RISING — Weight Rack 3D Configurator](https://www.3dintr.com/en/cases/weight-rack-configurator/) | `REAL PROJECT` |
| [Industrial Equipment](https://www.3dintr.com/en/solutions/industrial-equipment-3d-configurator/) | Precision Drive & Transmission Assembly | `DEMO` |
| [Medical Devices](https://www.3dintr.com/en/solutions/medical-device-3d-demo/) | [AP Technologies — Interactive 3D Catheter Product Manual](https://www.3dintr.com/en/cases/interactive-3d-catheter-product-manual/) | `REAL PROJECT` |
| [Bike & Motorcycle](https://www.3dintr.com/en/solutions/bike-motorcycle-3d-configurator/) | [ZONSEN — C2M Motorcycle Customization](https://www.3dintr.com/en/cases/c2m-motorcycle-customization/) | `REAL PROJECT` |
| [Jewelry](https://www.3dintr.com/en/solutions/jewelry-3d-configurator/) | [THE RING I](https://www.3dintr.com/en/cases/the-ring-i/) | `DEMO` |

### Verified Client Projects (5 Named Real Projects)

1. **Outer** (`REAL PROJECT`) — [Outer Shopify 3D Product Configurator](https://www.3dintr.com/en/cases/outer-shopify-product-configurator/): Modular outdoor sofa and accessory 3D configuration integrated with Shopify storefront product/cart data.
2. **RISING** (`REAL PROJECT`) — [RISING Weight Rack 3D Configurator](https://www.3dintr.com/en/cases/weight-rack-configurator/): Multi-option power rack customization enforcing component dependency, exclusion, assembly, and spatial clearance rules with itemized pricing and real-time overall X/Y/Z dimension updates.
3. **AP Technologies** (`REAL PROJECT`) — [Interactive 3D Catheter Product Manual](https://www.3dintr.com/en/cases/interactive-3d-catheter-product-manual/): Browser-based interactive 3D medical catheter product series documentation with annotations, pagination, and direct model interaction.
4. **ZONSEN** (`REAL PROJECT`) — [C2M Motorcycle Customization](https://www.3dintr.com/en/cases/c2m-motorcycle-customization/): Browser-based C2M motorcycle customization configurator supporting real-time color, trim, and component option selection.
5. **PFLUON** (`REAL PROJECT`) — [3D Coating Digital Color Card (Optimal Collection)](https://www.3dintr.com/en/cases/pfluon-optimal-collection/): Real-time 3D digital color card for industrial coating finishes, demonstrating surface texture and sheen comparison directly in the browser.

---

## 5. Engineering FAQ

### When does custom development make more sense than a SaaS configurator?
Custom development is typically favored when a product line requires non-standard engineering rules (such as multi-side structural dependencies, spatial clearance constraints, or exact overall X/Y/Z dimension computation), tightly branded storefront UI, or project-specific storefront/quote data integration beyond standard SaaS templates.

### How are complex part rules, pricing, and overall dimensions kept reliable in WebGL?
Product rules (dependency, exclusion, assembly, and spatial interference rules), option pricing deltas, and overall X/Y/Z dimension calculations are modeled in a pure data/TypeScript layer (`docs/configurator-state-schema.json`) decoupled from Three.js. The WebGL runtime only renders the resolved node visibility, transforms, and PBR material presets.

### How does an interactive 3D product manual differ from a PDF manual?
Static PDFs force readers to cross-reference flat 2D projections and separate part tables. An interactive 3D product manual lets engineers, technicians, and buyers orbit real assemblies in the browser, toggle exploded views, inspect component annotations, and step through structured pages without installing desktop CAD software.

---

## 6. Engineering Docs & Public References

- [CAD to glTF Web Pipeline Checklist](./docs/cad-to-gltf-pipeline.md)
- [Modular 3D Configurator State & Rule Schema](./docs/configurator-state-schema.json)
- [About INTR](https://www.3dintr.com/en/about/)
- [INTR on DesignRush](https://www.designrush.com/agency/profile/intr)
- [INTR on Clutch](https://clutch.co/profile/intr)
