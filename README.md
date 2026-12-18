# anv_physics — Fully Offline AP Physics C App

## What's Included

| File | Purpose |
|------|---------|
| `index_2.html` | **Single-file app (recommended)** — curriculum, unit simulations, all 12 standalone labs (embedded), and the whole UI inlined. Copy this one file anywhere. |
| `index.html` | Earlier folder-based build (labs open from the sibling folders). |
| `mechanics/` | 6 standalone lab pages (source of the embedded copies). |
| `em/` | 6 standalone lab pages (source of the embedded copies). |

---

## Quick Start — No Install, No Server, No Internet

**Copy one file: `index_2.html`**

- **Android:** Copy to Downloads → open with Chrome
- **iPhone / iPad:** Save to Files → tap to open in Safari → Share → *Add to Home Screen*
- **Laptop (Windows / Mac / Linux):** Double-click the file

No extraction, no zip, no build step, no internet. The 12 lab pages are embedded inside
the file as encoded payloads and are rendered on demand, so the folder structure is optional.

---

## Navigation

### One place for everything — no separate Labs screen
Each unit has four tabs: **1. Concept & Formulas · 2. Interactive Lab · 3. Tiered Examples · 4. MCQ Quiz**.

- **2. Interactive Lab** is the home of the simulations. It opens the lab page that matches the
  unit’s topic, inline:
  | Unit | Lab that opens |
  |---|---|
  | Kinematics | Kinematics Lab |
  | Force & Translational Dynamics | Friction & Forces Lab |
  | Work, Energy & Power | Work, Energy & Power Lab **+** Work, Energy & Momentum Lab |
  | Linear Momentum | Work, Energy & Momentum Lab |
  | Torque & Rotational Dynamics | Rotation & Torque Lab |
  | Rotating Systems | Circular Motion & Gravitation Lab |
  | Oscillations (SHM) | Oscillations (SHM) Lab |
  | Charges, Fields & Gauss / Electric Potential | Electrostatics Lab |
  | Conductors & Capacitors | Conductors & Capacitors Lab |
  | Electric Circuits (RC) | Electric Circuits (RC) Lab |
  | Magnetic Fields | Magnetic Fields Lab |
  | Electromagnetic Induction / Maxwell | Induction Lab / Maxwell & EM Waves Lab |

- Inside the tab a small toggle switches between **Lab Page** (the full topic lab) and
  **Quick Sim** (the lightweight built-in canvas simulation), plus **↻ Restart**.
- Some units cover two labs; those show an extra row of **topic-lab chips** so you can switch
  between them without leaving the tab:
  - Energy & Momentum of Rotating Systems → *Circular Motion & Gravitation* + *Rotation & Torque*
  - Electric Potential → *Electrostatics* + *Conductors & Capacitors*
  - Electromagnetic Induction → *Electromagnetic Induction* + *Maxwell & EM Waves*
- All 12 embedded labs are reachable from a unit; if a unit ever has no lab declared, the tab
  falls back to the first lab of that track instead of showing a blank page.
- The **🔬 Related Lab** card at the bottom of *Concept & Formulas* jumps straight into this same tab.
- Switching track (Mechanics ↔ E&M) or changing unit reloads the matching lab automatically.

### Mobile
- Bottom navigation bar: **Concept · Lab · Examples · Quiz · Units**
- Sidebar becomes a drawer (☰ or *Units*), tap outside to close
- Lab pages fill the phone width and scroll with the page (no nested scrollbars)
- 44px+ touch targets throughout

---

## What Works Offline

- ✅ 7 Mechanics units (Kinematics → Oscillations)
- ✅ 6 E&M units (Charges & Fields → Electromagnetic Induction)
- ✅ 60-Second Intuition, Calculus Strategy, Core Formulas (with variable inspector)
- ✅ Each unit’s **Interactive Lab** tab opens its topic lab page inline (all 12 labs, embedded)
- ✅ **Quick Sim** inside the same tab: per-unit canvas with sliders and live readouts
- ✅ Tiered Examples with step-by-step reveal + teacher’s notes
- ✅ MCQ Quiz with scoring
- ✅ Formula Sheet drawer
- ✅ Progress tracking in `localStorage`
- ✅ Responsive: phone, tablet, laptop, desktop

---

## Platform-Specific Notes

### Android
1. Send the file to the phone (USB, email, WhatsApp, Telegram, Drive)
2. Save `index_2.html` to **Downloads**
3. Open Chrome → ⋮ → **Downloads** → tap the file

### iPhone / iPad
1. AirDrop / email / iCloud Drive the file
2. Save it in the **Files** app → tap it (opens in Safari)
3. **Share → Add to Home Screen** for an app-like launcher

### Windows / Mac / Linux
Copy the file anywhere and double-click it — it opens in the default browser, fully offline.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| File shows as text | Open it with a browser, not a text editor |
| A lab appears blank for a second | It is decoding its embedded page from the same file — it renders immediately after |
| Progress looks wrong | *Reset Progress* in the sidebar footer |
| Lab looks too small | Use the **Lab Page** toggle (not Quick Sim); it expands to the full lab |
| The lab's top-left link says “Back to Unit” | Intended: the labs' original “All Labs Hub” link cannot resolve inside the single file, so it is rewired to return to the current unit's Concept tab |
| Buttons feel small | You are on the older `index.html`; use `index_2.html` |

---

## Technical Details

- **Zero external dependencies** — no `<script src>`, no `<link href>`, no CDN, no fonts to download
- **Labs embedded** — each lab page is stored base64-encoded in `window.LAB_PAGES` and rendered inline through an `iframe srcdoc` inside the unit’s Interactive Lab tab, so all labs live in this one file
- **New labs** — any lab listed in `window.LAB_META` but not yet in `window.LAB_PAGES` is loaded from its sibling file (`mechanics/…`, `em/…`) instead. Run `python3 _embed_labs.py` once to bake it into the single file for phone-only copies.
- **Topic routing** — `unit.relatedLab` maps every unit to its lab page; `loadUnitLabPage()` swaps the page on unit/track change
- **Offline math formatting** — `formatMath()` turns `p_f`, `x_cm`, `v_max` into proper subscripts without MathJax/KaTeX
- **Storage** — progress lives in `localStorage`; clearing browser data resets it
- **File size** — ~345 KB (single self-contained file)
- **Rebuild note** — if you edit a page in `mechanics/` or `em/`, re-embed it with
  `python3 _embed_labs.py` (it refreshes the payload block inside `index_2.html`)

