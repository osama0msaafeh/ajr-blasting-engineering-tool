# AJR — Integrated Surface Drilling, Blasting & Mining Economics Platform
**منظومة AJR المتكاملة لحسابات هندسة الحفر والتفجير السطحي والاقتصاد التعديني**

Graduation Project II (2026 / 2027) — Department of Mining Engineering, Tafila Technical University  
**Author:** Osama Maen Al-Masaafah (أسامة معن المساعفة)

---

## Key Features
- **Drilling Engineering (52 Formulas):** Bit selection (`PDC`, `Tricone`, `Drag`, `DTH`), Mechanical Specific Energy (`MSE`), Flushing & Hole Cleaning (`Air`, `Water`, `Mist`, `Foam`, `Mud` + 8h Shift Tank Volume), Cycle Time, and Drilling Economics.
- **Blasting Engineering (40 Formulas):** Explosive properties (`ANFO`, `Bulk Emulsion`, `Heavy ANFO`, `Slurry`, `Dynamite`), Detonation Pressure & Thermochemistry, Initiation Systems (`NONEL`, `Electric`, `Detonating Cord`, `Safety Fuse`), 7 Boosters, `Kuz-Ram` (`X50` / `X80`), and `PPV` Ground Vibration.
- **Interactive 2D/3D CAD & Network Designer:** `OBJ/DXF/STL/XYZ` surface support, curved polygon boundaries, `Auto-Design`, inclination (`θ / Dip`), azimuth (`Az`), quadrant bearing, and `Play Firing` animation.
- **Financial Analysis & A/B Comparison:** Group A (`$/blast`) vs Group B (`$/t`), Saleable Tonnes (`Waste %`), Shot Profit, and 21-metric A vs B comparison (`localStorage` + JSON Export/Import).
- **Unified Field & Executive PDF Export:** Clean A4 print-ready report with orientation/inclination, `X50/X80`, CAD snapshot, and cost distribution.
- **100% Standalone & Offline-Ready:** Single `index.html` with zero external dependencies and full Arabic/English (`RTL`/`LTR`) support.

## Deploying on GitHub Pages
1. Upload all files in this repository (`index.html`, `.nojekyll`, `README.md`, `examples/`) to the root of your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Your live link will be available at `https://<your-username>.github.io/<repo-name>/`.

## Sample Comparison Data
To test the A vs B comparison immediately, open the app → click **Readings** → **Import JSON** → select `examples/AJR_Comparison_A_vs_B.json`.
