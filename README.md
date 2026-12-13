# SOMA · Interactive 3D Human Anatomy & Health

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **[Gallery](https://crazysop.github.io/projects/soma-anatomy-health/)**<br>
[Deutsch](README.de.md)

<a href="https://crazysop.github.io/projects/soma-anatomy-health/"><img align="right" src=".github/rootseeker.png" width="80" alt="SOMA"></a>

`Local demo` · WebGL · Three.js · Python

**Pick a muscle on a 3D model, explore related exercises and compare two body compositions.**

Use Python 3.10+ and run `python start.py --port 8766` with a WebGL browser. For education, not medical diagnosis.

[Asset licenses](ASSET-LICENSES.md)

**ChatGPT Vibe Coding** · Interactive WebGL/Three.js 3D Human Anatomy, Muscle-Linked Training & Body Composition Explorer

Start from muscles, bones, and nerves, connect anatomical structures directly to strength-training movements, and inspect A/B body-composition and outfit silhouettes side by side.

Built and integrated iteratively via **ChatGPT Vibe Coding**. Third-party 3D anatomical assets and rendering libraries retain their original authors and licenses (see [ASSET-LICENSES.md](ASSET-LICENSES.md)); this project is neither an official OpenAI product nor a clinical/medical diagnostic device.

![SOMA live view: 3D human anatomy workspace](docs/images/anatomy.png)

## Workspaces & Capabilities

| Workspace | Capabilities |
| --- | --- |
| **3D Human Anatomy** | Seven anatomical systems—skeletal, muscular, nervous, vascular, visceral, lymphatic, and articular/ligamentous—spanning **2,914 source structures** with selection, search, hide, isolate, ghost reference, and exploded view modes. |
| **Regional Atlas** | Search any structure and inspect synchronized local 3D geometry alongside whole-body spatial context (*where it sits and what surrounds it*). |
| **Training & Health** | Interactive movement cards (squat, push-up, row, curl) bidirectionally linked to primary/secondary target muscles, paired with WHO physical-activity reference entries. |
| **Body Composition & Fit** | Male/female side-by-side **A/B comparison** adjusting body-fat percentage and skeletal-muscle mass across four posture presets and garment silhouettes, with JSON profile import/export. |

![Regional Atlas: left femur with whole-body locator](docs/images/atlas.png)

![Body Composition & Fit: synchronized A/B silhouette comparison](docs/images/body-comparison.png)

## Local Quickstart

Requires **Python 3.10+** and a modern WebGL-capable browser. No Node.js install, `npm` build step, or API key is needed to run—all 3D models and Three.js assets are bundled locally.

- **Windows one-click**: Extract and double-click `START-SOMA.bat`.
- **Command line**:
  ```sh
  python start.py --port 8766
  ```
  Then open [http://127.0.0.1:8766/](http://127.0.0.1:8766/) (binds strictly to localhost; do not open `index.html` directly over `file://`).

## Language Support & Scope Boundaries

- **Main Anatomy UI**: Supports **English, 简体中文, 繁體中文, 日本語, Русский, Deutsch, Français, Español**.
- **Body Composition Module**: Supports **English, 简体中文, 日本語** (other locales fall back cleanly to English).
- **Simulation Disclaimer**: Body-fat and muscle sliders drive **heuristic visual silhouette approximations** documented in [COMPOSITION-MAPPING.md](COMPOSITION-MAPPING.md)—not anthropometric measurements, medical diagnoses, or clinical prescriptions.

## Development & Automated Validation

Built with vanilla HTML, CSS, ES Modules, and Three.js (`index.html` hosts the anatomy viewer; `body-composition.html` hosts the composition module). Optional verification scripts require Node.js 22+ and Python:

```sh
node validate-integration.mjs
node validate-i18n.mjs
node validate-review.mjs
python validate-startup.py
```

Covers 7-layer GLB parsing, muscle-to-exercise bidirectional mapping, 57 locale/viewport layout scenarios, and profile restoration invariants (details in [INTEGRATION-REVIEW.md](INTEGRATION-REVIEW.md)).

## Assets & Licensing

- **Anatomical 3D Data**: **BodyParts3D / DBCLS → Z-Anatomy → Dr. Murat Altun**, distributed under **CC BY-SA 4.0**.
- **Base Meshes, Hair & Garments**: MakeHuman Community and respective authors (**CC0-1.0**).
- **Three.js**: **MIT License**.

Full provenance, pinned versions, and screenshot notices are documented in [ASSET-LICENSES.md](ASSET-LICENSES.md).

---

> **Joint participation.** ChatGPT, Grok Build, Devin, and Antigravity worked on this project together. The maintainer set the goals, reviewed the results, and decided what to keep. This is an independent project, not an official product of OpenAI, xAI, Cognition, or Google.

---

[← RootSeeker · All projects](https://github.com/xialuyu5-oss/xialuyu5-oss/blob/main/README.md)
