# PokeManager

[![Total Downloads](https://img.shields.io/github/downloads/xHeffer/PokeManager/total?style=for-the-badge&logo=github&color=fbbf24&label=Downloads)](https://github.com/xHeffer/PokeManager/releases/latest)
[![Latest Release](https://img.shields.io/github/v/release/xHeffer/PokeManager?style=for-the-badge&color=10b981&label=Release)](https://github.com/xHeffer/PokeManager/releases/latest)
[![GitHub Stars](https://img.shields.io/github/stars/xHeffer/PokeManager?style=for-the-badge&color=38bdf8&label=Stars)](https://github.com/xHeffer/PokeManager/stargazers)
[![Windows x64](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge)](https://github.com/xHeffer/PokeManager/releases/latest)
[![Freeware](https://img.shields.io/badge/Price-100%25%20Free-a855f7?style=for-the-badge)](LICENSE)

**100% local, free Windows desktop app for Pokémon TCG card recognition, inventory management, UK GBP pricing, thermal/A4 label printing, and marketplace CSV exports - with zero subscriptions or cloud lock-in.**

> **Freeware (Compiled Windows x64 Release):** PokeManager is free to download and use for personal or shop inventory management. Go to the **[Releases](https://github.com/xHeffer/PokeManager/releases/latest)** page to download **`PokeManager_v1.2.1_Windows_x64.zip`** (or watch the **[60s HD Demo Video](https://github.com/xHeffer/PokeManager/releases/download/v1.0.0/PokeManager_Demo.mp4)**).

---

## Screenshots

### 1. Live Scan Feed (AI Recognition + Keyboard Triage)
![Live Scan Feed](assets/1_live_scan_feed.png)

### 2. Inventory Stock & 1-Click Shareable Visual Binder
![Inventory Stock](assets/2_inventory_stock.png)

### 3. Thermal & A4 Label Designer (QR / Barcode + Bin Location)
![Label Designer](assets/3_label_designer.png)

### 4. UK Pricing Engine (GBP £) & Marketplace Exports
![UK Pricing Engine & Marketplace Exports](assets/4_pricing_and_exports.png)

---

## Key Features

- **Local AI Card Recognition + Scan Learning (GPU & CPU):** Matches scanned Pokémon cards against 20,700+ English cards using DINOv2 visual embeddings + FAISS + collector-number OCR verification, and **automatically learns from every scan you Accept or Fix** so your local AI adapts to your scanner's lighting, sleeves, and holo glare over time. Works with automatic sheet-fed scanners (such as Fujitsu ScanSnap iX500/iX1600) in **Simplex** or **Duplex** mode, or drag-and-drop image folders.
- **Fast Verification Workflow:** Set Lock for sorted stacks, keyboard hotkeys (`Enter` accept, `1-5` NM-DMG, `V` cycle finish, `R` rescan, `P` print label), 1-click **Verify ≥90%**, audio chimes, and finish-safe **Auto-Merge Duplicates** (Holos/Reverse Holos never merge into Normals).
- **UK GBP (£) Pricing Engine:** Supports **PulseAPI / PokePulse** (batched set pricing with automatic 1st Edition/promo filtering, 1-click **Live Pricing ON/OFF** toggle & instant Stop) plus a free zero-key **TCGdex** Cardmarket EUR->GBP fallback, editable **Condition Multipliers** (NM/LP/MP/HP/DMG), and 1-click **eBay UK Sold** comp links.
- **Set-Selective Label Designer & Scan-to-Pick:** Real-time 300 DPI thermal label designer (`50×25mm` & `57×32mm`) with QR Code or Code128 SKU barcodes. Pick **specific Set(s) or All In Stock**, toggle **1 label per copy (`Qty`)**, export 21-up Avery L7160 A4 PDF sheets or batch-print directly to Windows thermal printers, and use `Ctrl+K` **Scan-to-Pick** to flash storage bins and mark sold items.
- **Shareable Stock Binder & Marketplace CSVs:**
  - **Visual HTML Binder (`.html`):** Self-contained offline trade binder with embedded card photos, search, set pills, and a buyer tap-to-copy Want List - send directly over WhatsApp, Discord, or Email.
  - **Copy List / `.TXT` / `.CSV`:** Instant card-number-sorted stock lists for messages or spreadsheets.
  - **eBay UK Seller Hub Bulk CSV (Individual + Multi-Variation "Pick Your Card" by Set):** Category `183454`, mandatory `ConditionID 4000` + numeric Condition Descriptors (`400010`-`400013`), `PicURL`, Set & Price Range filters, Business Policies, and 80-char SEO titles.
  - **Cardmarket Bulk Stock CSV:** Set filter, Markup / Min EUR pricing, mapped Conditions (`NM`/`EX`/`GD`/`LP`/`PO`), Foil/Reverse/1st Ed flags, and SKU/Bin Comments.
- **100% Local & Private:** Your SQLite database (`inventory.db`), scans, and optional API keys stay strictly on your own PC.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Python:** Python 3.12 (64-bit) - `Setup.bat` installs it automatically via `winget` if missing
- **GPU (Recommended):** NVIDIA CUDA GPU (RTX 20/30/40/50 series) for instant recognition (~0.1-0.2s/card) - also runs on CPU (~1-3s/card)
- **Disk Space:** ~4-5 GB for Python dependencies + full 20,700-card offline visual index
- **Scanner (Optional):** Any document/sheet-fed scanner that saves JPG/PNG scans into a folder (e.g. Fujitsu ScanSnap), or upload/drop images manually

---

## Quick Start (Windows)

1. Download **`PokeManager_v1.2.1_Windows_x64.zip`** from the **[Latest Release](https://github.com/xHeffer/PokeManager/releases/latest)**.
2. Extract the ZIP to a permanent folder (e.g. `C:\PokeManager\`).
3. Double-click **`Setup.bat`**:
   - Automatically creates a local Python 3.12 virtual environment (`.venv`).
   - Detects your NVIDIA GPU (installs CUDA PyTorch) or falls back to CPU PyTorch.
   - Downloads the public Pokémon TCG catalog and builds your local offline visual recognition index.
   - Creates a **PokeManager** Desktop shortcut.
4. Double-click **PokeManager** on your Desktop (or `PokeManager.vbs`) to launch the desktop app!

---

## FAQ

- **Does this cost anything or require an account?**
  No. PokeManager is 100% free and runs locally on your PC. Optional third-party pricing keys (such as PulseAPI/PokePulse or eBay Dev keys) are entered locally by you if you want them, or you can use the free zero-key TCGdex fallback.
- **Can I use it without a ScanSnap scanner?**
  Yes! You can drop JPG/PNG photos into `scans\inbox\`, use `+ Upload / Test Scan` in the app, or add cards manually from the offline catalog.
- **How do I back up my inventory?**
  Just copy your `inventory.db` file (and `scans\archive\` if you want to keep scanned photos).

---

## License

Copyright © 2026 xHeffer. All Rights Reserved. See [LICENSE](LICENSE) for full Freeware terms.

*Pokémon and Pokémon TCG are trademarks of Nintendo, Creatures Inc., and GAME FREAK inc. PokeManager is an independent fan/collector tool and is not affiliated with or endorsed by The Pokémon Company.*
