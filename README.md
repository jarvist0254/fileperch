<!-- jeh-hero -->
<div align="center">

# 🦅 FilePerch by JE Horizon

**Local-First Windows File Search, Visual Disk Treemap & Safe Cleanup Workbench**

[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-9NQXV7HD0MMX-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9NQXV7HD0MMX)
[![Official Website](https://img.shields.io/badge/Website-JE_Horizon-0ea5e9?style=for-the-badge)](https://fileperch.jehorizon.com/)
[![Documentation](https://img.shields.io/badge/Docs-User_Guide-10b981?style=for-the-badge)](https://jehorizon.com/help/fileperch/)
![Privacy](https://img.shields.io/badge/Data-100%25_Local_Persistence-0f172a?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Python_%7C_PySide6_%7C_Zero_Cloud_Index-6366f1?style=for-the-badge)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/PtuHZDv5ju)

[**Download on Microsoft Store**](https://apps.microsoft.com/detail/9NQXV7HD0MMX) · [**Product Page**](https://fileperch.jehorizon.com/) · [**Help & Setup**](https://jehorizon.com/help/fileperch/) · [**Installation**](docs/installation.md) · [**Architecture & Privacy**](docs/features.md) · [**Report an Issue**](../../issues)

</div>

```mermaid
flowchart LR
    DISK[("Local Drives & Volumes")] --> IDX["Instant Local Name & Keyword Search"]
    DISK --> MAP["Interactive Storage Treemap"]
    IDX --> REV["Path & Metadata Review Before Action"]
    MAP --> REV
```

---
<!-- /jeh-hero -->

# FilePerch by JE Horizon

Find Windows files by name and keyword. Review matching paths and storage before acting.

**Community:** [Join the JE Horizon Discord][je-horizon-discord] for product questions and discussion.

[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-Download-9NQXV7HD0MMX?style=flat&logo=windows)](https://apps.microsoft.com/detail/9NQXV7HD0MMX)
[![Product Overview](https://img.shields.io/badge/JE_Horizon-Official_Website-0ea5e9?style=flat)](https://fileperch.jehorizon.com/)

**Official Store Listing:** [https://apps.microsoft.com/detail/9NQXV7HD0MMX](https://apps.microsoft.com/detail/9NQXV7HD0MMX)  
**Product Landing Page:** [https://fileperch.jehorizon.com/](https://fileperch.jehorizon.com/)  
**Documentation & Help:** [https://jehorizon.com/help/fileperch/](https://jehorizon.com/help/fileperch/)

---

## Notice & Distribution

This repository hosts **public product documentation, technical specifications, and issue tracking** for **FilePerch by JE Horizon**.

Application binaries, automatic updates, and licensed packages are distributed securely through the **Microsoft Store** and the **JE Horizon** official release platform. Application source code is proprietary and maintained separately.

---

## What FilePerch Does

FilePerch is a local-first Windows file management and storage visualization workbench. Quickly search local filenames and keywords, inspect matching paths before opening or modifying files, and visualize storage consumption across disks.

### Core Capabilities

- Rapid search of local filenames and keywords without cloud indexing.
- Inspect full path hierarchies and metadata before taking action.
- Visual storage treemaps to pinpoint disk space utilization.
- Inspect cleanup candidates safely without unprompted deletions.
- Zero background telemetry or cloud file uploads.


---

## Pricing & Licensing

- **Model:** Available on the Microsoft Store with perpetual and flexible license options. No mandatory recurring cloud subscription.
- **Local Data Guarantee:** 100% local data persistence. Your records, databases, and configuration remain entirely on your device with zero mandatory cloud telemetry.

---

## System Requirements

- **Operating System:** Windows 10 or Windows 11 (x64). Minimum 4 GB RAM recommended.
- **Architecture:** 64-bit Intel/AMD (x86_64)

For detailed installation and setup instructions, see [docs/installation.md](docs/installation.md).  
For technical architecture and privacy boundaries, see [docs/features.md](docs/features.md).

---

## Support & Contact

- **Support Center:** [https://jehorizon.com/help/fileperch/](https://jehorizon.com/help/fileperch/)
- **Email:** [support@jehorizon.com](mailto:support@jehorizon.com)
- **Issue Tracker:** Report verified issues and feature requests using our [GitHub Issues](../../issues).

Copyright (c) J.E. Herizon LLC. All rights reserved.

---

**More from JE Horizon:** [jehorizon.com](https://jehorizon.com) · [Hugging Face (`tjarvis91`)](https://huggingface.co/tjarvis91)

## Attribution

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

Credit applies to this public product documentation. See the repository license for applicable terms.

```bibtex
@misc{jarvis2026fileperch,
  author = {Jarvis, Thomas D.},
  title = {{FilePerch by JE Horizon}},
  organization = {JE Horizon LLC},
  year = {2026},
  url = {https://github.com/jarvist0254/fileperch}
}
```

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju


<!-- jeh-ecosystem-nav -->
---

<div align="center">

### 🧭 Explore the JE Horizon Ecosystem

| 🖥️ Multi-GPU & OS | 🪟 Microsoft Store Apps | 🔬 Local-AI Research & Models |
|---|---|---|
| [**Pool Forge** (Multi-GPU VRAM Pooling)](https://github.com/jarvist0254/poolforge) | [**Qovaryx** (`9PM4GV91FGFC`)](https://apps.microsoft.com/detail/9PM4GV91FGFC) · [**PyRe GPU**](https://github.com/jarvist0254/pyre-gpu) | [**JE Horizon Research Hub**](https://github.com/jarvist0254/research) |
| [**Herizon Linux** (Debian 13 + Offline AI)](https://github.com/jarvist0254/herizon-linux) | [**OmniHorizon CRM**](https://github.com/jarvist0254/omnihorizon-crm) · [**ContractorDesk**](https://github.com/jarvist0254/contractordesk) | [**Hugging Face (`tjarvis91`)**](https://huggingface.co/tjarvis91) |
| [**The Harness & J-Link** (4-Bay GPU Fabric)](https://github.com/jarvist0254/the-harness) | [**FilePerch**](https://github.com/jarvist0254/fileperch) · [**CutoverCheck**](https://github.com/jarvist0254/cutovercheck) · [**RevLatch**](https://github.com/jarvist0254/revlatch) · [**ScopeStamp**](https://github.com/jarvist0254/scopestamp) · [**Wittlet**](https://github.com/jarvist0254/wittlet) | [**Qovaryx Archive (`Qovaryx`)**](https://huggingface.co/Qovaryx) · [**Portfolio**](https://jarvist0254.github.io) |

</div>
<!-- /jeh-ecosystem-nav -->
