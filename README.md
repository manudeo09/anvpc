# anv_physics — Fully Offline AP Physics C App

## What's Included

| File | Purpose |
|------|---------|
| `anv_physics_single.html` | **Single-file bundle** — everything in one file (CSS, JS, all 12 simulations, all units). Just copy this one file. |
| `index.html` | Main app (same as above, but part of the folder). |
| `mechanics/` | 6 standalone lab HTML files (used if you copy the whole folder). |
| `em/` | 6 standalone lab HTML files (used if you copy the whole folder). |

---

## Quick Start — No Install, No Server, No Internet

### Option 1: Single File (Easiest — recommended for phones)

Copy **one file**: `anv_physics_single.html`

- **Android:** Copy to Downloads → open with Chrome (or any browser)
- **iPhone / iPad:** Copy to Files app → tap to open in Safari
- **Laptop (Windows/Mac/Linux):** Double-click `anv_physics_single.html`

That's it. No extraction, no zip, no build step, no internet required.

### Option 2: Whole Folder

Copy the entire `anv_physics/` folder to any device, then open `index.html` in a browser.

---

## What Works Offline

- ✅ All 13 Mechanics units (Kinematics → Oscillations)
- ✅ All 6 E&M units (Charges → Induction)
- ✅ 60-Second Intuition, Calculus Strategy, Core Formulas
- ✅ Interactive Labs (12 simulations built in — projectile, incline, energy, momentum, rotation, SHM, electric field, capacitor, RC circuit, magnetic field, etc.)
- ✅ Tiered Examples with step-by-step reveal
- ✅ MCQ Quiz with scoring
- ✅ Formula Sheet drawer
- ✅ Progress tracking (stored locally in your browser)
- ✅ Mobile & tablet responsive

---

## Platform-Specific Notes

### Android
1. Connect phone to PC via USB, or email the file to yourself, or use WhatsApp/Telegram to send it
2. Save `anv_physics_single.html` to your **Downloads** folder
3. Open Chrome → tap the three dots → **Downloads** → tap the file
4. Or use any file manager app → navigate to the file → tap to open

### iPhone / iPad
1. Send the file to yourself (AirDrop from Mac, email, iCloud Drive, etc.)
2. Save it in the **Files** app
3. Tap the file → it opens in Safari
4. To make it feel like an app: tap the **Share** button → **Add to Home Screen**

### Windows Laptop
1. Copy `anv_physics_single.html` to your Desktop or Documents
2. Double-click → opens in your default browser (Edge, Chrome, Firefox)
3. Works completely offline

### Mac Laptop
1. Copy `anv_physics_single.html` anywhere
2. Double-click → opens in Safari or Chrome
3. Works completely offline

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| File shows as text instead of rendering | Make sure you open it with a browser, not a text editor |
| Buttons look tiny on phone | Use the single-file version; it has touch-friendly 44px+ targets |
| Content blank on first load (Mechanics) | This was fixed — refresh the page. If still blank, tap **Reset Progress** then reload |
| Labs won't open | The single-file bundle uses the built-in simulations; no external files needed |

---

## Technical Details

- **Zero external dependencies** — no `<script src=...>`, no `<link href=...>`, no CDN
- **All data embedded** — curriculum, simulations, and styling are inlined in the HTML
- **Local storage** — progress is saved in your browser's `localStorage` (clearing browser data will reset progress)
- **File size:** ~135 KB (single file)
