# Petronas Twin Towers — SOLIDWORKS Architectural & Structural CAD Model (1:1000)

<p align="center">
  <img src="docs/images/01_hero_isometric.png" alt="Petronas Twin Towers SOLIDWORKS Hero Isometric" width="88%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CAD-SOLIDWORKS%202026-CC0000?style=flat-square&logo=dassaultsystemes&logoColor=white" alt="SOLIDWORKS 2026">
  <img src="https://img.shields.io/badge/Scale-1%3A1000%20(1mm%20%3D%201m)-2B5B84?style=flat-square" alt="Scale 1:1000">
  <img src="https://img.shields.io/badge/Height-451.9%20m%20Pinnacles-1F6F78?style=flat-square" alt="451.9m Height">
  <img src="https://img.shields.io/badge/Exchange-ISO%2010303%20STEP%20AP214-2E7D32?style=flat-square" alt="STEP AP214">
  <img src="https://img.shields.io/badge/Blueprint-2--Page%20A3%20PDF-5C4B8A?style=flat-square" alt="A3 Blueprint PDF">
</p>

A detailed, research-verified **SOLIDWORKS 2026** architectural and structural 3D CAD assembly of Kuala Lumpur's iconic **Petronas Twin Towers & Suria KLCC Podium**, modeled at **1:1000 engineering scale (`1 mm = 1 m`)**.

Every major architectural and structural element is modeled faithfully from César Pelli's design and real KLCC site orientation — including the *Rub el Hizb* 8-pointed Islamic star floor plan with semicircular infill lobes, internal 88-floor reinforced-concrete structural core and 16 tapered perimeter columns, forward-facing 44-storey flat-roofed Bustles, flush two-hinged V-arch Skybridge, steeply tapered faceted Level 88 Star Crowns with low-mounted 14-ring spherical "Ring Balls", sweeping curved Jalan Ampang entrance concourse, and the 16-ribbed Suria KLCC Centre Court skylight dome.

---

## Visual Gallery (12 SOLIDWORKS Studio Renders)

| Hero Isometric (`Default`) | Elevated Front Aerial (`Jalan Ampang`) |
| :---: | :---: |
| ![Hero Isometric](docs/images/01_hero_isometric.png) | ![Elevated Front Aerial](docs/images/02_front_aerial_jalan_ampang.png) |
| **Orthographic Front Elevation (`451.9 m`)** | **Elevated Rear Aerial (`KLCC Park / Suria Crescent`)** |
| ![Front Elevation](docs/images/03_front_elevation_ortho.png) | ![Rear Aerial](docs/images/04_rear_aerial_klcc_park.png) |
| **Side Elevation Profile (44F Bustle + Suria Dome)** | **Top-Down Aerial Plan (*Rub el Hizb* & Crowns)** |
| ![Side Profile](docs/images/05_side_profile_elevation.png) | ![Top Aerial Plan](docs/images/06_top_aerial_plan.png) |
| **Close-Up: Flush 2-Hinged Skybridge & Flat-Roof Bustles** | **Close-Up: Faceted L88 Crown & Low 14-Ring Sphere Pinnacle** |
| ![Skybridge & Bustles Close-Up](docs/images/07_closeup_skybridge_and_bustles.png) | ![Pinnacle & 14-Ring Ball Close-Up](docs/images/08_closeup_pinnacle_14ring_sphere.png) |
| **Close-Up: Curved Jalan Ampang Concourse & 16-Rib Dome** | **Close-Up: 44F Bustle Cladding & Semicircular Base Canopy** |
| ![Concourse & Suria Dome Close-Up](docs/images/09_closeup_concourse_and_suria_dome.png) | ![Bustle Base & Canopy Close-Up](docs/images/10_closeup_bustle_base_and_canopy.png) |
| **Upper Structural Cutaway (44–88F Interior Core)** | **Standalone 88-Floor RC Structural Skeleton** |
| ![Upper Cutaway Isometric](docs/images/11_cutaway_isometric.png) | ![88F Structural Skeleton](docs/images/12_structural_skeleton_88f.png) |

---

## Engineering Blueprint Drawings (2-Sheet A3)

| Sheet 1 — Front & Side Elevations, Isometric & BOM (`drawing.png`) |
| :---: |
| ![Engineering Drawing Sheet 1](docs/images/drawing.png) |

| Sheet 2 — Top Plan, 1.75:1 Skybridge Detail, Cutaway & 88F Skeleton (`drawing_sheet2.png`) |
| :---: |
| ![Engineering Drawing Sheet 2](docs/images/drawing_sheet2.png) |

---

## How to Access & Open This Model

### Option 1 — Open Native CAD in SOLIDWORKS (Recommended)
1. **Clone or download** this repository (`Code` -> `Download ZIP` or `git clone https://github.com/AfiqMechy/Petronas-Twin-Towers-SOLIDWORKS.git`).
2. Keep all `.SLDPRT` files in the **same folder** as `Petronas_Twin_Towers.SLDASM` so assembly mates and references resolve automatically.
3. Open **`Petronas_Twin_Towers.SLDASM`** in **SOLIDWORKS 2026** (or newer):
   - Switch between **`Default`** (full sealed architectural exterior) and the **upper cutaway** configuration (Tower 1 full exterior + Tower 2 upper 44–88F structural cutaway exposing the internal core and columns) via the **ConfigurationManager** tab.
   - Open **`Petronas_Twin_Towers_Engineering_Blueprint.SLDDRW`** for the editable 2-sheet A3 architectural/structural drawing with live BOM.

### Option 2 — Open in Any Other CAD Software (STEP AP214)
Don't have SOLIDWORKS? Import the verified neutral B-Rep assembly:
- **`release/Petronas_Twin_Towers.STEP`** (`ISO-10303-214 AP214`, `47.6 MB`)
- Compatible with **FreeCAD**, **Autodesk Fusion**, **Inventor**, **Siemens NX**, **PTC Creo**, **Onshape**, **CATIA**, **Rhino 3D**, and **Blender** (via CAD importer).

### Option 3 — View Blueprints Instantly (No CAD Required)
- **2-Page Large-Scale A3 Blueprint PDF**: [`Petronas_Twin_Towers_Engineering_Blueprint.PDF`](Petronas_Twin_Towers_Engineering_Blueprint.PDF) — renders directly in GitHub or any PDF viewer (Elevations, Isometric, BOM, Top Plan, `1.75:1` Skybridge Detail, Upper Cutaway, and 88-Floor Concrete Skeleton).
- **High-Resolution Drawing Images**: [`docs/images/drawing.png`](docs/images/drawing.png) (Sheet 1) and [`docs/images/drawing_sheet2.png`](docs/images/drawing_sheet2.png) (Sheet 2).
- **Interactive HTML Blueprint**: Open [`docs/interactive_blueprint.html`](docs/interactive_blueprint.html) locally in any web browser.

---

## Architectural & Structural Specifications

| Parameter | Real-World Building | Model (`1:1000`, `1 mm = 1 m`) |
| :--- | :--- | :--- |
| **Total Pinnacle Height** | `451.9 m` (`1,483 ft`) | `451.9 mm` (ground plaza `Z = 0.0` to finial tip) |
| **Highest Occupiable Roof** | `378.6 m` (88 storeys) | `378.4 mm` (`L88` + faceted star crown to `392.4 mm`) |
| **Pinnacle & 14-Ring Sphere** | `73.5 m` stainless steel spire + 14-ring "Ring Ball" | Tapered 23-segment mast + low 14-ring sphere (`Z = 393.1..400.5 mm`, `Ø 7.3 mm`) + finial ball |
| **Tower Floor Plan** | *Rub el Hizb* (8-pointed star + 8 infill lobes, `Ø 46.2 m`) | Exact geometric star + 8 lobes, 88 floor louver bands (`4.0 mm` pitch), sealed setback decks (`L60, L73, L82, L85, L88`) |
| **Forward Bustles (Annexes)** | 44 storeys facing Jalan Ampang (90° to Skybridge) | 44 floor louver bands, 11 vertical fluted mullions, **flat circular parapet roof terrace** (`Z = 183.9 mm`), semicircular base entrance canopies |
| **Skybridge** | `58.4 m` span at `L41–42` (`+170 m`), 2-hinged arch legs to `L29` (`+118 m`) | Double-deck glazed truss + 2-hinged V-arch legs + flush portal vestibule bezels (`0` Skybridge clashes) |
| **Suria KLCC Podium & Dome** | Curved Jalan Ampang entrance pavilion, flanking retail wings & 16-rib Centre Court skylight dome | Smooth curved concourse with 3 gallery bands & 7-column drop-off canopy, symmetric flanking wings, chamfered rear mall, and **16-faceted, 16-ribbed skylight dome** on a flat `-4.5 mm` architectural plinth |
| **Internal Structural System** | `23 × 23 m` RC core, 16 tapered perimeter columns, `L38–40` outrigger walls | Complete internal 88-floor structural skeleton (`Petronas_Tower_Structure.SLDPRT`) |
| **Verified Assembly Metrics** | — | Bounding box `204.0 × 116.0 × 456.4 mm` · Volume `732,271 mm³` · Mass `5.761 kg` (steel) · Symmetric CG `X = 0.000 mm` · `0` rebuild errors |

---

## Repository Structure

```text
petronas_twin_towers_sw/
├── Petronas_Twin_Towers.SLDASM                        # Master SOLIDWORKS assembly (Default & Upper Cutaway configs)
├── Petronas_Tower_Facade.SLDPRT                       # Sealed Rub el Hizb cladding, 44F Bustles, Star Crown & per-tower configs
├── Petronas_Tower_Structure.SLDPRT                    # 88F RC core, 16 tapered columns, outriggers, L29 corbels & 14-ring spire
├── Petronas_Skybridge.SLDPRT                          # Flush 2-hinged V-arch double-deck Skybridge with portal bezels
├── Petronas_Raft_Foundation.SLDPRT                    # Flat display plinth, curved concourse, Bustle canopies & 16-rib Suria Dome
├── Petronas_Twin_Towers_Engineering_Blueprint.SLDDRW  # 2-sheet A3 SOLIDWORKS blueprint drawing
├── Petronas_Twin_Towers_Engineering_Blueprint.PDF     # Ready-to-view 2-page A3 architectural & structural blueprint
├── release/
│   └── Petronas_Twin_Towers.STEP                      # Verified ISO-10303-214 (AP214) neutral 3D exchange model
├── docs/
│   ├── interactive_blueprint.html                     # Standalone interactive web blueprint viewer
│   └── images/                                        # 12 studio renders (1920×1200) + drawing.png & drawing_sheet2.png
├── .gitignore
└── README.md
```

---

## Design & Verification Notes

- **Per-Tower Sealed Configurations**: `Petronas_Tower_Facade.SLDPRT` (`Tower1_Exterior`, `Tower2_Exterior`, `Tower2_Upper_Cutaway`) and `Petronas_Tower_Structure.SLDPRT` (`Tower1_Structure`, `Tower2_Structure`) isolate the Skybridge portals and L29 bearing corbels exclusively to the inner facing sides — eliminating any unwanted outer or rear facade openings.
- **Zero-Holes Encapsulation**: All 5 tower setback decks (`L60–L88`), flat circular Bustle roofs, and tight podium expansion pockets (`0.12–0.18 mm` slip clearance above `Z = 0`) are fully sealed over an unbroken ground plaza slab (`0` Podium clashes, `0` Skybridge clashes).
