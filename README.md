<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/9caf7097-7101-4cc7-b01f-d8055c703c9e" />

# Morphs PhotoSort v1.16 — Lossless Photo & Archive Organizer

**Morphs PhotoSort** is an ultra-fast, privacy-first photo management workstation and archive organizer built to run seamlessly across Android WebViews, mobile browsers, and desktop environments. Designed to tackle massive, unorganized photo dumps, camera rolls, and zipped archives, PhotoSort categorizes thousands of photos in seconds completely offline—keeping your private memories directly on your device.

---

### 🌟 What’s New in v1.16

* **Instant Zero-Lag Import Pipeline:** Heavy byte-level header parsing and upfront ZIP decompression have been decoupled from the import stage. PhotoSort now reads file metadata and ZIP Central Directories instantly in memory—loading thousands of photos into the queue in under a second.
* **Streamlined Viewport & Uncluttered Thumbnails:** Redundant status pill tags (such as *Name Date*, *EXIF*, or *File Date*) have been removed from preview cards, giving you a clean, edge-to-edge view of your photos.
* **Direct System Storage Ingestion:** Bypasses Android 13/14+ Google Photo Picker limits (`accept="*/*"`), allowing direct file selection and multi-folder picking via native system file managers (such as Samsung My Files and DocumentsUI).
* **Hardened AppCreator24 & Android WebView Shield:** Multi-line comment vulnerabilities and parser halts have been completely resolved, ensuring rock-solid button responsiveness and fluid execution inside hybrid Android wrappers.

---

### ⚡ Key Features

#### 1. Instant Multi-Source Media Ingestion
* **Loose Files & Folders:** Select hundreds of individual photos or entire directory trees.
* **Direct .ZIP Archive Ingestion:** Load `.zip` backup archives directly into private cache without unpacking gigabytes of data onto phone storage first.
* **In-Memory Session Vault:** Persistent local cache powered by IndexedDB ensures active sorting queues survive tab switches and browser interruptions without data loss.

#### 2. Tactical Sorting & Chunking Engine
* **Flexible Grouping Modes:**
  * **Timeline:** Sort by Month (`MM-YYYY`), Day (`DD-MM-YYYY`), or Year (`YYYY`).
  * **Source Heuristics:** Automatically detects Camera, Screenshots, WhatsApp, and Downloads.
  * **File Size & Quality:** Tiers files from compact web images to raw/high-res captures.
  * **Aspect Ratio & Resolution:** Groups by Orientation (Landscape, Portrait, Square) and Resolution (Web, 1080p, 4K+).
* **Duplicate Radar:** Automatically isolates duplicate photos based on exact byte size, dimensions, and timestamps into a dedicated review bin.
* **Auto-Chunking:** Automatically caps folder file counts (e.g., 50, 100, 200, 500 per folder) with clean sequence naming (`_Part01`, `_Part02`).

#### 3. On-Device AI People Filter (Pro)
* **Lightweight Hybrid AI Architecture:** Combines MediaPipe face detection with mobile-optimized COCO-SSD person detection at 480px normalized resolution.
* **Smart Categorization:** Automatically sorts your library into **1 Person**, **Groups**, and **No People**.
* **Live Sensitivity Tuning:** Interactive sensitivity slider lets you adjust confidence thresholds on the fly to detect seated, reclining, or partial figures with instant cache recalculation.

#### 4. Termux Zero-Copy Phone Sorting & Local Pipe
* **Zero-Copy In-Place Move Script (`.sh`):** Export an autonomous Bash script that auto-locates your photos anywhere across `/sdcard` and moves them into organized folders instantly—without duplicating files or consuming extra storage space.
* **Local Offline Receiver Bridge:** Send files and scripts directly to Termux over a secure local server (`127.0.0.1:8765`) without internet access or USB cables.

#### 5. Streaming ZIP Volume Packer & Cloud Bridge
* **Multi-Volume ZIP Packaging:** Automatically splits large exports into manageable volume sizes (60 MB, 90 MB, 120 MB, 200 MB, or single archive) utilizing zero-compression Store packaging and streaming CRC-32 integrity calculation.
* **Cloud & Transfer Bridges:** One-tap export to system download manager, native Android share sheet, temporary secure cloud download links, or direct Termux device storage.

#### 6. Ergonomics, WCAG AAA Themes & Theme Mixer
* **10 High-Contrast Palettes:** Includes Soft Slate, OLED Stealth, Matrix Green, Sunset Amber, Cyber Yellow, Cyberpunk Pink, Solarized Ocean, Nordic Frost, Dracula Purple, and Blood Matrix.
* **Custom Theme Mixer (#11):** Blend any two color themes with real-time contrast checking and ratio controls.
* **Hardware Dead-Zone Buffer:** Top safe-margin toggle pushes interactive controls below camera cutouts, physical notches, or cracked upper digitizer screens.
* **In-Memory Hot Reset:** Factory reset clears all data, databases, and caches in RAM without triggering a page reload (`window.location.reload()`), permanently protecting against Android WebView white-screen stalls.

---

### 🔑 Tier Comparison

| Feature | Core Free | Supporter (`'D'`) | Standard (`'S'`) | Pro Premium (`'P'`) |
| :--- | :---: | :---: | :---: | :---: |
| **Loose Photo Ingestion** | Unlimited | Unlimited | Unlimited | Unlimited |
| **Date Grouping (Month / Day)** | Included | Included | Included | Included |
| **Auto-Split Folder Chunking** | Included | Included | Included | Included |
| **Folder & .ZIP Archive Import** | — | Unlocked | Unlocked | Unlocked |
| **Duplicate Radar & Rename Tokens**| — | Unlocked | Unlocked | Unlocked |
| **Year & Source Grouping** | — | Unlocked | Unlocked | Unlocked |
| **Select & Batch Move Mode** | — | — | Unlocked | Unlocked |
| **Termux .sh Zero-Copy Script** | — | — | Unlocked | Unlocked |
| **Size & Resolution Grouping** | — | — | Unlocked | Unlocked |
| **AI People Filter (Face & Body)** | — | — | — | **Full Suite** |
| **Termux Local Server Pipe (8765)**| — | — | — | **Full Suite** |
| **Batch All Volumes & Cloud Links**| — | — | — | **Full Suite** |
| **Available Color Themes** | Slate, Stealth | + Matrix, Amber | + Yellow, Pink, Solarized | **All 10 Themes + Custom Mixer (#11)** |
| **Typography Scaling** | Small, Medium | Small, Medium | + Large | **+ Extra Large** |

---

### 🌐 Official Links & Storefront

* **Morphs Creations Official Store:** https://payhip.com/morphscreations
* **PhotoSort Standard Upgrade:** https://payhip.com/b/4iWMU
* **PhotoSort Pro Upgrade:** https://payhip.com/b/hycwb
* **Support & Tip Relays:**
  * PayPal: https://paypal.me/morph699
  * Ko-fi: https://ko-fi.com/morph699
