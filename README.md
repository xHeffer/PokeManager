<div align="center">

<img src="assets/pokemanager.png" alt="PokeManager Logo" width="88" height="88" />

# PokeManager

### **100% Local, Free Windows App for Pokémon TCG Scanning, UK GBP Pricing, Labels & Bulk Exports**

*Scan stacks with a ScanSnap (or drop photos), recognize 20,700+ cards locally with self-learning AI, price in UK £, print QR labels, share offline visual binders, and bulk-upload to eBay UK & Cardmarket - with zero subscriptions.*

<p>
  <a href="https://github.com/xHeffer/PokeManager/releases/latest">
    <img src="https://img.shields.io/github/downloads/xHeffer/PokeManager/total?style=for-the-badge&logo=github&color=fbbf24&label=Total%20Downloads" alt="Total Downloads" />
  </a>
  <a href="https://github.com/xHeffer/PokeManager/releases/latest">
    <img src="https://img.shields.io/github/v/release/xHeffer/PokeManager?style=for-the-badge&color=10b981&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/xHeffer/PokeManager/releases/latest">
    <img src="https://img.shields.io/github/release-date/xHeffer/PokeManager?style=for-the-badge&color=6366f1&label=Updated" alt="Last Release Date" />
  </a>
  <a href="https://github.com/xHeffer/PokeManager/stargazers">
    <img src="https://img.shields.io/github/stars/xHeffer/PokeManager?style=for-the-badge&color=38bdf8&label=Stars" alt="GitHub Stars" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=xHeffer-PokeManager&label=Page%20Views&color=f97316&style=for-the-badge" alt="Page Views" />
</p>

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64%20%2B%20Android%20APK-0078D6?style=flat-square&logo=android" alt="Windows 10/11 x64 and Android APK" />
  <img src="https://img.shields.io/badge/AI%20Engine-CUDA%20GPU%20%2B%20CPU-76B900?style=flat-square&logo=nvidia" alt="NVIDIA CUDA and CPU" />
  <img src="https://img.shields.io/badge/Database-100%25%20Local%20SQLite-0f172a?style=flat-square&logo=sqlite" alt="Local SQLite" />
  <img src="https://img.shields.io/badge/Cards%20Indexed-20%2C700%2B%20English-fbbf24?style=flat-square" alt="20,700+ Cards Indexed" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Price-100%25%20Free%20(Freeware)-a855f7?style=flat-square" alt="100% Free Freeware" />
  </a>
</p>

<h4>
  <a href="https://github.com/xHeffer/PokeManager/releases/latest">⬇️ Download Latest (v1.4.0 · Windows + Android APK)</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/xHeffer/PokeManager/releases/download/v1.0.0/PokeManager_Demo.mp4">🎬 Watch 60s Demo Video</a>
  &nbsp;·&nbsp;
  <a href="#-screenshots">📸 Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#-quick-start-windows-64-bit">⚡ Quick Start</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/xHeffer/PokeManager/issues">💬 Request a Feature</a>
</h4>

</div>

---

> [!TIP]
> **Battle-Tested in the Real World:** Already used to scan, price, bin, and manage **8,100+ physical Pokémon cards across 51 sets** locally on Windows with zero monthly fees or cloud accounts.

---

## 🔄 How PokeManager Works

```mermaid
flowchart LR
    A["📸 ScanSnap Feeder\nAndroid Phone Camera\nor Dropped Photos"] --> B["🧠 Local AI Engine\nDINOv2 + FAISS + OCR\n+ Scan Learning"]
    B --> C["⚡ Live Scan Queue\nHotkeys & Finish Pills\nVerify ≥90%"]
    C --> D["🗄️ Local SQLite Stock\nSKUs, Bins, Conditions\n& Finish-Safe Dupes"]
    D --> E["💷 UK GBP Pricing\nPokePulse / TCGdex\n+ Condition Multipliers"]
    D --> F["🏷️ 300 DPI Labels\nThermal QR / Barcode\n& 21-Up A4 PDFs"]
    D --> G["📤 Share & Sell\nVisual HTML Binder\neBay UK & Cardmarket CSVs"]
```

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%">
      <strong>1. Live Scan Feed (AI Recognition + Keyboard Triage)</strong><br/>
      <img src="assets/1_live_scan_feed.png" alt="Live Scan Feed" />
    </td>
    <td width="50%">
      <strong>2. Inventory Stock (8,100+ Cards · Visual Binder &amp; Filters)</strong><br/>
      <img src="assets/2_inventory_stock.png" alt="Inventory Stock" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>3. Set-Selective Label Designer (QR / Barcode + A4 &amp; Thermal)</strong><br/>
      <img src="assets/3_label_designer.png" alt="Label Designer" />
    </td>
    <td width="50%">
      <strong>4. UK GBP Pricing Engine, AI Learning &amp; Bulk CSVs</strong><br/>
      <img src="assets/4_pricing_and_exports.png" alt="UK Pricing Engine and Exports" />
    </td>
  </tr>
</table>

> *(Click any screenshot above to zoom in full-size, or [download/watch the 60s HD Demo Video](https://github.com/xHeffer/PokeManager/releases/download/v1.0.0/PokeManager_Demo.mp4).)*

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Local AI Recognition + Scan Learning</h3>
      <ul>
        <li>Matches against <strong>20,700+ English cards</strong> locally using DINOv2 + FAISS + bottom-corner collector-number OCR.</li>
        <li><strong>Self-Learning Scan Memory:</strong> Every card you Accept or Fix teaches your local AI how your scanner sees sleeves, lighting &amp; holo glare.</li>
        <li>1-click <strong>Train AI from Verified Stock</strong> to learn from all previously scanned cards in seconds.</li>
        <li>Supports automatic sheet-fed scanners (<strong>Fujitsu ScanSnap</strong> Simplex/Duplex) or manual folder drops / uploads.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ Rapid Review, Stock &amp; Android Companion APK</h3>
      <ul>
        <li><strong>📱 Native Android App (<code>.APK</code>) + PWA:</strong> Install <code>PokeManager_v1.4.0_Android.apk</code> from Releases (or use the zero-install Chrome PWA) - pair via 1-tap QR scan with automatic Wi-Fi -&gt; Tailscale failover, native Android camera card scanning, <strong>Google ML Kit</strong> QR/Code128 Scan-to-Pick over plain Wi-Fi, haptic feedback &amp; offline card-show stock cache.</li>
        <li><strong>Set Lock</strong> for sorted stacks + instant <strong>Fix Card</strong> modal with enlarged scan preview.</li>
        <li><strong>Finish-Safe Duplicate Merging:</strong> Holos and Reverse Holos never accidentally merge into Normals.</li>
        <li><strong>Scan-to-Pick (<code>Ctrl+K</code>):</strong> Scan a card's QR/Barcode label when it sells to flash its exact storage bin and decrement stock.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>💷 UK GBP (£) Pricing Engine</h3>
      <ul>
        <li><strong>PulseAPI / PokePulse:</strong> Batched set pricing in native UK GBP (£), with automatic <strong>1st Edition / Shadowless / promo filtering</strong>.</li>
        <li><strong>1-Click Live Pricing ON/OFF Toggle</strong> in the top bar (OFF by default = 0 API calls while scanning) + instant <strong>Stop Sync</strong> button.</li>
        <li><strong>Free Zero-Key Fallback:</strong> Built-in TCGdex Cardmarket EUR-&gt;GBP conversion with live ECB FX rates.</li>
        <li>Editable <strong>Condition Multipliers</strong> (NM/LP/MP/HP/DMG) &amp; 1-click <strong>eBay UK Sold</strong> comp links on every card.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🏷️ Labels, Visual Binder &amp; Bulk Exports</h3>
      <ul>
        <li><strong>300 DPI Label Designer:</strong> <code>50×25mm</code> &amp; <code>57×32mm</code> thermal labels (QR or Code128) + 21-up Avery L7160 A4 PDFs.</li>
        <li><strong>Set-Selective Printing:</strong> Tick specific Set(s) or All In Stock, print 1 label per SKU or per <code>Qty</code>, via A4 PDF or silent Windows thermal batch print.</li>
        <li><strong>Offline Visual HTML Binder:</strong> Single <code>.html</code> file with embedded card photos &amp; buyer tap-to-copy Want List for WhatsApp/Discord.</li>
        <li><strong>eBay UK Bulk CSV</strong> (Individual + Multi-Variation "Pick Your Card", Cat <code>183454</code>, <code>ConditionID 4000</code>, <code>CD:40001</code>, <code>PicURL</code>) &amp; <strong>Cardmarket Stock CSV</strong>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## ⚡ Performance Benchmarks (Per Card)

| Hardware | Per-Card Scan Speed | One-Time Full Index (20,700 Cards) |
| :--- | :---: | :---: |
| **NVIDIA RTX GPU** *(e.g. RTX 30/40/50 series)* | **~0.1 - 0.2s** *(instant)* | ~2 - 3 mins |
| **Modern Desktop CPU** *(Ryzen 7 / i7)* | **~0.9s** *(~65 cards/min)* | ~25 - 35 mins |
| **Standard Laptop CPU** *(i5 / Ryzen 5)* | **~1.5 - 3.0s** *(~25 cards/min)* | ~35 - 45 mins |

---

## 🚀 Quick Start (Windows 64-bit)

> [!IMPORTANT]
> **Windows SmartScreen Notice:** Because PokeManager is a free, unsigned indie release, Windows may show *"Windows protected your PC"* the first time you run `Setup.bat`. Click **More info -> Run anyway** to proceed.

1. Download **`PokeManager_v1.4.0_Windows_x64.zip`** from the **[Latest Release](https://github.com/xHeffer/PokeManager/releases/latest)** (~1.2 MB).
   - *(Optional Android Companion)* Download **`PokeManager_v1.4.0_Android.apk`** on your Android phone, install it, click **📱 Phone** on Windows, and tap **Scan Desktop QR Code** to pair!
2. Extract the ZIP to a permanent folder (e.g. `C:\PokeManager\`).
3. Double-click **`Setup.bat`**:
   - Automatically checks/installs **Python 3.12 (64-bit)** via `winget` if missing.
   - Creates a self-contained `.venv` inside the folder.
   - Detects your **NVIDIA GPU** (CUDA PyTorch) or falls back cleanly to **CPU PyTorch**.
   - Downloads the public Pokémon TCG catalog and builds your offline AI index *(choose Full Catalog ~3.8 GB or Quick 2-Set Test ~30s)*.
   - Creates a **PokeManager** icon on your Desktop.
4. Double-click **PokeManager** on your Desktop to launch!

---

<details>
<summary><strong>⌨️ Keyboard Shortcuts (Click to expand)</strong></summary>

| Key | Action (Live Scan Feed / Global) |
| :--- | :--- |
| `Enter` / `Space` | Accept card into Inventory & move to next scan |
| `1` / `2` / `3` / `4` / `5` | Set Condition: `NM` / `LP` / `MP` / `HP` / `DMG` |
| `V` | Cycle Finish (`Normal` / `Reverse Holo` / `Holo` / `1st Edition` / `Shadowless`) |
| `R` | Re-run AI recognition on the current scan |
| `P` | Silent print thermal label for the current card |
| `↑` / `↓` (or `J` / `K`) | Navigate up/down the Scan Queue |
| `Ctrl + K` *(Global)* | Open **Scan-to-Pick** modal (scan QR/Barcode SKU to locate box & mark Sold) |

</details>

<details>
<summary><strong>❓ Frequently Asked Questions (Click to expand)</strong></summary>

- **Is PokeManager really free?**
  Yes - 100% freeware for personal or shop use with zero subscriptions. Optional third-party pricing keys (PokePulse / eBay Dev) are entered locally by you if you want them, or you can use the free zero-key TCGdex fallback.
- **Do I need a Fujitsu ScanSnap scanner?**
  No! Any document scanner that saves JPG/PNGs into a folder works automatically, or you can drop photos into `scans\inbox\`, use `+ Upload / Test Scan`, or add cards manually.
- **Do I need an expensive NVIDIA GPU?**
  No! It runs great on normal CPUs (~1-3 seconds per card). An NVIDIA CUDA GPU simply makes scanning and first-time indexing near-instant.
- **Can I use PokeManager on my Android phone?**
  Yes! Download and install **`PokeManager_v1.4.0_Android.apk`** from the Latest Release (native Android Camera + Google ML Kit QR/Code128 scanner + offline stock cache + automatic Wi-Fi/Tailscale failover), OR use the zero-install Chrome PWA by scanning the QR code in the desktop **📱 Phone** modal. Run `Enable_Mobile_Access.bat` once if Windows Firewall blocks local Wi-Fi.
- **How do I upgrade without losing my cards?**
  Just extract the new release ZIP over your existing PokeManager folder. Your `inventory.db`, `scans/`, and `data/` folders are never overwritten.
- **How do I back up my stock?**
  Copy your `inventory.db` file (and `scans\archive\` if you want to keep scanned card photos).

</details>

<details>
<summary><strong>📋 Recent Releases &amp; Changelog (Click to expand)</strong></summary>

- **`v1.4.0`** - Added **Native Android Companion `.APK`** (`PokeManager_v1.4.0_Android.apk`, Capacitor + Vite zero-CDN offline bundle) featuring native Android Camera card scanning, **Google ML Kit** QR/Code128 Scan-to-Pick over plain LAN Wi-Fi, 1-tap Desktop QR pairing with automatic Wi-Fi -> Tailscale failover, native haptic feedback, offline stock cache, and hardened FastAPI CORS + `?pin=` security.
- **`v1.3.0`** - Added **Android Mobile Companion PWA** (`/mobile`, installable Home Screen web app), desktop **📱 Phone** QR pairing modal with optional Mobile PIN lock &amp; Tailscale HTTPS auto-detection, Android camera card scanning, live QR/Barcode **Scan-to-Pick**, offline-cached stock browser, and `Enable_Mobile_Access.bat` Windows Firewall helper.
- **`v1.2.1`** - Multi-set selector in Label Designer (print specific Set(s) or All In Stock), `1 label per copy (Qty)` toggle, and silent **Thermal Batch** printing.
- **`v1.2.0`** - Upgraded **eBay UK Seller Hub Bulk CSV** (Individual + Multi-Variation "Pick Your Card" by Set, mandatory `CD:Card Condition` numeric IDs `400010-400013`, `PicURL`, Business Policies & Price filters) + upgraded **Cardmarket Stock CSV**.
- **`v1.1.0`** - Added **Local AI Scan Learning** (`learned_scans.npy`), automatic learning on Accept & Fix, and 1-click **Train AI from Verified Stock**.
- **`v1.0.0`** - Initial free Windows 64-bit release (DINOv2 + FAISS + EasyOCR, UK GBP Pricing Engine, 300 DPI Label Designer, Scan-to-Pick, Offline Visual HTML Binder).

</details>

---

## ⭐ Star History

<div align="center">
  <a href="https://star-history.com/#xHeffer/PokeManager&Date">
    <img src="https://api.star-history.com/svg?repos=xHeffer/PokeManager&type=Date&theme=dark" alt="Star History Chart" width="680" />
  </a>
</div>

---

<div align="center">

### License

Copyright © 2026 **xHeffer**. All Rights Reserved. Distributed as compiled Freeware - see [LICENSE](LICENSE) for full terms.

*Pokémon and Pokémon TCG are trademarks of Nintendo, Creatures Inc., and GAME FREAK inc. PokeManager is an independent fan/collector tool and is not affiliated with or endorsed by The Pokémon Company.*

</div>
