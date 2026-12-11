# TIAP-Code-Tool

Tooling for **Siemens TIA Portal** (`.zap*` / `.ap*`) combining headless extraction/import via **TIA Portal Openness (`tiap-export.exe`)** with a **100% offline** **VS Code / Antigravity IDE** workflow for reading, AI analysis, SimaticML XML summarization, validation, and normalization before returning changes to TIA Portal.

- **Author:** F. Leitão
- **Version:** `0.1.2`

---

## Known Prerequisites (Read Before Use)

1. **Extraction & Import (`tiap-export.exe`):**
   - Requires **Siemens TIA Portal** (V14–V20) installed on the Windows machine/VM where `tiap-export.exe` (`x64`, .NET Framework 4.6.1+, compatible with Windows 7 SP1 and Windows 10/11) runs (headless mode, no TIA Portal GUI opened).
   - The Windows user must belong to the local **`Siemens TIA Openness`** group (**logoff or reboot required** after adding).
   - Accept the TIA Openness security prompt (**Yes to all**) on first run.
   - Blocks protected by **Know-How Protection** cannot be exported via Openness unless unlocked beforehand.
2. **Analysis, LAD/FBD XML Summaries & Normalization (VS Code / Antigravity IDE):**
   - Runs **100% offline on any PC** (no TIA Portal or Python required) over the exported folders (`01_Catalog/` and `02_exported/`).

---

## How to Use

### 1. Download the Extractor (`tiap-export.exe`) & PDF Manuals
- Download **`TIAP-Code-Tool-Extractor-v0.1.2.zip`** (containing `tiap-export.exe` + English & Portuguese PDF manuals with step-by-step screenshots) from **GitHub Releases**:
  - https://github.com/feliperodolfo/TIAP-Code-Tool/releases
- **Standalone GUI (on TIA VM):** double-click `tiap-export.exe`, select your `.zap*` or `.ap*` file, pick blocks to export, or use the **Import** tab to send `04_to_tia/` back to TIA Portal.
- **VS Code / Antigravity integration (optional):** set `tiapCodeTool.extractorPath` in extension Settings to trigger extraction directly from `.zap*`/`.ap*` files in the Explorer.

### 2. 4-Folder Workflow
1. **`01_Catalog/`**: `blocks_index.json`, `blocks_index.md`, `project_tree.md`, `tags/*.csv`, and `tiap-code-tool.log`.
2. **`02_exported/<PLC>/<Type>/`**:
   - `SCL`, `AWL/STL`, `DB` as plain text (`UTF-8`: `.scl`, `.awl`, `.db`).
   - `LAD`, `FBD`, `GRAPH`, and `UDT` as **SimaticML (`.xml`)**.
3. **`03_XML_Summaries/<PLC>/<Type>/`**: readable Markdown summaries (`.md`) generated from `02_exported/*.xml` for human review and AI analysis.
4. **`04_to_tia/<PLC>/<Type>/`**: edited files from `02_exported/` validated and normalized (sequential hex `ID`s, `<Parts>`/`<Wires>` `UId` integrity, `UTF-8` + `CRLF`) ready to import back into TIA Portal.
