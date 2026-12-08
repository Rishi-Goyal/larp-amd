# Setup, Quick Start & Save Migration Guide

> **Important:** This repository contains **only** the open-source `larp.exe` compatibility layer (`GPL-3.0-or-later`). It contains **no** game files, assets, or proprietary SDK DLLs.

---

## 1. Prerequisites & Folder Layout

To run a title, you need **two things**:
1. **Your unpacked game folder** containing the title executable, the `.rpf` archives (`appdata0.rpf`, `common.rpf`, `levels.rpf`, etc.), and `data\ttdb\graphics\ttdb_graphics.ttpf` (`34,411,776` bytes).
2. **The larp-amd release package** (one zip from [Releases](https://github.com/iceboerg00/larp-amd/releases/latest)).

> [!WARNING]
> **Do not run `larp.exe` in an empty folder!**
> Downloading *only* `larp.exe` from GitHub Releases without the rest of the package will fail immediately with:
> `Error: no replacement shaders: none of these folders exists: ...\shader-replace`
> Always extract the full release zip first. If updating from a previous version, unpack into a new folder and copy your old `data\` folder into it (your saves and settings).

Expected folder layout after extracting the release zip:
```text
larp-amd\
├── launcher.cmd
├── options.ini
├── bindings.ini          (optional — see docs/controls.example.ini)
├── mods\                 (optional — drop .dll / .asi mods here)
└── bin\
    ├── larp.exe
    ├── SDL3.dll
    ├── dlss\
    ├── fsr\
    └── shader-replace\
```

---

## 2. Step-by-Step First Launch

### Step 1 — Open the launcher
Double-click **`launcher.cmd`** in your larp-amd folder. It opens a window with four tabs: **Start**, **Graphics**, **Controls**, and **Problems**.

### Step 2 — Point to your game folder
On the **Start** tab, press **Browse...** and select the folder containing your game files. Then press **"Use the recommended settings for this PC"** — the launcher picks the console (Series X on 12 GB+ cards, Series S on 8–10 GB) and graphics settings that fit your card.

### Step 3 — Laptop / Dual-GPU Users: Force Dedicated GPU
If your PC has both an integrated GPU (Intel/AMD) and a dedicated GPU, Windows may route `larp.exe` to the integrated one, causing **`exit -1073740791` (`WaterTarget`)** on startup:
1. Open **Windows Settings > System > Display > Graphics**.
2. Click **Add desktop app** and select `bin\larp.exe` inside your larp-amd folder.
3. Set GPU preference to **High Performance** (your dedicated GPU).

### Step 4 — Apply the NVIDIA Shader Heap Fix (NVIDIA GPUs only)
NVIDIA's D3D12 driver defaults to a **512 MiB shader heap**, which causes **`exit -2005270523` (`0x887A0005` Device Removed)** right after the loading screen.

Open **Windows PowerShell as Administrator** and run one line:

- **12 GB+ VRAM** (RTX 3060 12GB, 3080 12GB, 3090, 4070+, 5070+):
  ```powershell
  & "C:\path\to\larp-amd\bin\larp.exe" nv-profile --mb 2048
  ```
- **8–10 GB VRAM** (RTX 3060 Ti, 3070, 3080 10GB, 4060, 4060 Ti 8GB):
  ```powershell
  & "C:\path\to\larp-amd\bin\larp.exe" nv-profile --mb 1024
  ```

Check the current setting without admin rights:
```powershell
& "C:\path\to\larp-amd\bin\larp.exe" nv-profile
```

### Step 5 — Start the game
Press **Start game** in the launcher. On first launch (or after clearing the cache), **all input is held** until the shader compilation counter at the top of the window reaches 100%. This takes 10–30 minutes the first time; later starts take seconds.

### VRAM guidelines

| GPU VRAM | Console the launcher picks | `options.ini` notes |
|---|---|---|
| **16–32 GB** (RTX 4080/4090/5080/5090, RX 7900/9070 XT) | Series X (4K) | Defaults are fine |
| **12 GB** (RTX 3060 12GB, 4070, 5070, RX 6700 XT / 9060 XT) | Series X (4K) | `stream_budget = 3000` if tight |
| **8–10 GB** (RTX 3070, 4060, 4060 Ti 8GB) | Series S (1080p) | `stream_budget = 2500` (auto if unset) |
| **6 GB** (RTX 2060, 3060 Laptop, 4050 Laptop — *tight!*) | Series S (1080p) | `stream_budget = 1500`, close browsers/overlays |

---

## 3. In-Game Controls

While running: **F10** opens graphics settings (same as the launcher's Graphics tab), **F9** shows frame rate and memory use.

Mouse and keyboard can be turned on in the launcher's **Controls** tab or with `darner_mouse = on` in `options.ini`. See [docs/controls-and-input.md](controls-and-input.md) for the full key table and customization.

---

## 4. Updating GPU Drivers or `larp.exe` (Clearing Shader Cache)

Whenever you:
- Update your **GPU driver**, OR
- Update `larp.exe` to a new release,

**delete the `cache` folder** inside your larp-amd folder before launching. Old cached pipeline blobs can cause stutters or repeat crashes. *(Deleting `cache` never touches your saves — saves live in `data\`.)*

---

## 5. Migrating Game Saves (Darner / VIctory / FoxHound / other forks)

Saves are **100% compatible** across Darner, VIctory, FoxHound, larp and larp-amd because they all use the same Xbox save container format — **as long as you copy BOTH `saves` and `storage` into the exact folder level**:

1. **Close the game completely.**
2. Open your source save directory:
   - **Darner:** `%LOCALAPPDATA%\darner\data\7952987A\`
   - **VIctory / FoxHound:** `%LOCALAPPDATA%\victory\data\7952987A\`
   - **Other larp forks:** the `data\7952987A\` folder inside that fork's package folder
3. Copy **both** the **`saves`** folder and the **`storage`** folder.
4. Paste them directly into your larp-amd folder's **`data\7952987A\`** so the final paths are:
   - `data\7952987A\saves\`
   - `data\7952987A\storage\`

> [!IMPORTANT]
> If you only copy `saves` without `storage`, or accidentally create an extra nested folder (`data\7952987A\7952987A\saves`), the game will treat the profile as empty, start from scratch, and overwrite it. Always keep a backup copy first.

---

## 6. Building from Source

Windows 10/11 x64, Rust (`rust-toolchain.toml` picks the version), Visual Studio 2022 C++ build tools and the Windows SDK (`dxc.exe`).

```powershell
cargo build --release -p larp
```

Copy `target\release\larp.exe` into the `bin\` folder of a release package. Every `LARP_*` environment variable is listed in [docs/environment-variables.md](environment-variables.md).
