# SnapBatch

**Take 3–5 screenshots (`PrtSc` or `Win + Shift + S`), curate or redact sensitive tokens in a frosted Swiss-glass bar, and press `Ctrl + V` once to paste all of them into ChatGPT, Claude, Gemini, Kimi, or DeepSeek.**

---

## Key Features

- **Paste Multiple Screenshots in One `Ctrl + V`:**
  - **`SEPARATE` Mode (Default):** Press `Ctrl + V` once in ChatGPT, Claude, Gemini, Kimi, or DeepSeek — SnapBatch automatically cycles through `#1`, `#2`, `#3`... and attaches each screenshot separately.
  - **`STITCH` Mode:** Combines all kept shots into a single high-res Stack or 2-Column Grid image.
  - **`DRAG` Handle:** Drag directly into any chat box.
- **Multi-Text Collector (`TEXT` Tab):** Collect multiple copied text snippets (`Ctrl + C`) without opening Notepad, toggle `SUMMARY: ON`, reorder/edit, and paste all combined in one `Ctrl + V`.
- **Blur / Redact Brush:** Irreversibly pixelate API keys, passwords, emails, or tokens in the built-in editor before pasting.
- **Invisible During Screenshots:** Uses Windows `WDA_EXCLUDEFROMCAPTURE` so SnapBatch never blocks or appears inside your screenshots.
- **Floating `SB` Emblem:** Collapses to a glossy `52×52` animated circular `SB` widget showing your queued + all-time snap count, draggable to any edge of your screen.

---

## Download & Install (Windows 10 / 11 x64)

1. Download **`SnapBatch-Setup-win-x64.zip`** (or standalone **`SnapBatch.exe`**) from [**Releases**](https://github.com/munawar76/snapbatch-/releases).
2. *(Optional)* Verify file integrity against `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\SnapBatch.exe -Algorithm SHA256
   ```
3. Extract `SnapBatch-Setup-win-x64.zip` and double-click **`Install.bat`** (installs to `%LocalAppData%\Programs\SnapBatch` with Desktop & Start Menu shortcuts). Run **`Uninstall.bat`** anytime to remove cleanly.

---

## Privacy & Security

- **100% Offline & Local:** SnapBatch makes zero outbound network requests. All screenshots and text snippets stay locally on your PC and are automatically cleared after pasting (`AUTO-CLEAR: ON`).

## License

Copyright © 2026 Munawar Hussain. All rights reserved. See [LICENSE](LICENSE).
