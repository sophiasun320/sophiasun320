# Hi, I'm Yuze Sun 👋

**Geotechnical Engineer** building practical desktop software and automation pipelines for **ground investigation (GI), rockhead contouring, CAD-to-PLAXIS 2D modeling, and finite-element calculation reporting**.

My work focuses on eliminating repetitive, error-prone manual steps in Hong Kong geotechnical design workflows while enforcing strict engineering verification rules (original coordinate fidelity, zero silent approximations, and auditable outputs).

---

### End-to-End Geotechnical Automation Workflow

```mermaid
flowchart LR
    A["GI Borehole Logs<br/>(PDF / Tables)"] --> B["Rockhead Extraction<br/>(In Progress)"]
    B --> C["Rockhead Contour<br/>Kriging · DXF · Surfer .grd"]
    D["CAD Cross-Sections<br/>(.dwg + Active UCS)"] --> E["DWG to PLAXIS 2D<br/>Cleaned & Verified Geometry"]
    E --> F["PLAXIS 2D Analysis"]
    F --> G["PLAXIS Batch Plotter<br/>10-Category Native PDF Reports"]
```

---

### Featured Tools

| Project | Domain | What It Solves | Stack |
|---|---|---|---|
| [**plaxis-batch-plotter**](https://github.com/sophiasun320/plaxis-batch-plotter) | PLAXIS 2D Post-Processing | One-click batch export of 10 native PDF report categories (materials, deformed mesh, wall M/Q/uₓ envelopes, anchor forces) in an isolated background desktop with PDF integrity verification & bilingual EN/ZH UI. | Python · PySide6 · PLAXIS API · Win32 · pypdf |
| [**dwg-to-plaxis**](https://github.com/sophiasun320/dwg-to-plaxis) | CAD → FEA Pre-Processing | Converts 2D geotechnical CAD drawings (`.dwg`) directly into verified PLAXIS 2D models while honoring active CAD UCS, snapping 1 mm gaps, deduplicating lines, and rejecting silent 3D/arc approximations. | Python · PySide6 · GstarCAD COM · PLAXIS Input API |
| [**rockhead-contour**](https://github.com/sophiasun320/rockhead-contour) | GI / Rockhead Surface | Turns borehole Excel/CSV tables into CAD-ready R12 DXF rockhead contours and Surfer 7 `.grd` grids using exact Ordinary Linear Kriging, strict data checks, and optional Surfer 8 dual-DXF export. | Python · NumPy · SciPy · ezdxf · Matplotlib |
| **gi-rockhead-extractor** *(in active development)* | GI PDF Parsing | Batch extraction and engineering audit of Category 1(c) rockhead candidates from vector & scanned Hong Kong GI borehole reports (*Code of Practice for Foundations*). | Python · PyMuPDF · Tesseract OCR · Computer Vision |

---

### Engineering & Technical Focus

- **Geotechnical Practice**: Deep excavation & ELS design, pile foundation & rockhead interpretation (HK *Code of Practice for Foundations*), PLAXIS 2D modeling & submission reporting.
- **Engineering Software**: Python, PySide6 desktop apps, PyInstaller packaging, COM/Win32 automation (PLAXIS Output/Input, GstarCAD, Surfer 8), `ezdxf`, `NumPy`/`SciPy` Kriging, automated regression testing.
- **Data Hygiene**: All public repositories use strictly synthetic or anonymized demo datasets — never client or project data.

---

### Connect

- Email: [sun.yuze@foxmail.com](mailto:sun.yuze@foxmail.com)
- Open to connecting with geotechnical engineers, engineering software builders, and digital construction teams.
