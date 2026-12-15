# SentinCast (Sentin Cast): AI AppSec Architect for VS Code

**SentinCast** is a Visual Studio Code extension for AI code review, application security analysis and audit evidence. It brings software architecture, development, code security and governance into one AI-native VS Code extension.

🌐 **Website:** [sentincast.com](https://sentincast.com)
📘 **Docs:** [sentincast.com/docs](https://sentincast.com/docs)

[![Visual Studio Marketplace](https://img.shields.io/badge/VS%20Marketplace-Install-007ACC?logo=visualstudiocode)](https://marketplace.visualstudio.com/items?itemName=SentinAILab.sentincast-pro)
[![Open VSX](https://img.shields.io/badge/Open%20VSX-Download-C160EF?logo=eclipseide)](https://open-vsx.org/extension/sentin/sentincast-pro)

> This repository holds information about SentinCast. It does not contain source code.

---

## What SentinCast does

- **Ask Sentin:** ask questions about your code and repositories in plain language, inside VS Code.
- **Security Code Review:** find security weaknesses and trace each finding to the affected file and line.
- **Code Risk Analysis:** prioritise risks with source evidence, proposed mitigations and controls. Supports ISO/IEC 27001 and 42001 assessment work.
- **Threat Modeling:** STRIDE and DREAD scoring, trust boundaries and attack paths.
- **Threat Modeling Simulation:** model attack scenarios from source without running attacks.
- **Threat Intelligence:** connect relevant threats to your code.
- **CWE and CVE Mapping:** map weaknesses to CWE and check dependencies against known CVEs.
- **SBOM Scan:** generate a CycloneDX software bill of materials.
- **PR Review:** review staged changes or GitHub pull requests before they ship.
- **Quality Gate:** block commits until critical and high issues are resolved.
- **Unit Tests:** generate tests and run them on your own machine after you approve.
- **Audit Pack:** turn review history into audit evidence, with SOC 2, ISO 27001/42001, NIS2, ENS and C5 mappings.
- **Branded reports:** export PDF, HTML, Markdown or JSON.
- **AI autocomplete and Guard:** inline suggestions and syntax checks while you type.

## Your provider, your key

Bring your own AI provider key: **OpenAI, Claude or Gemini**. Personal keys, selected code and prompts pass through SentinCast to your provider without being stored. Zero code storage.

## Install

1. **Visual Studio Marketplace:** in VS Code, open the Extensions view, search for **SentinCast** and click **Install**.
   Or visit the [Marketplace page](https://marketplace.visualstudio.com/items?itemName=SentinAILab.sentincast-pro).
2. **Open VSX Registry:** download from [open-vsx.org/extension/sentin/sentincast-pro](https://open-vsx.org/extension/sentin/sentincast-pro), then run **Extensions: Install from VSIX…** in VS Code.
3. Create your account inside VS Code and add your AI provider key.

Requires VS Code 1.95 or later on Windows, macOS or Linux.

## Verify your download (v3.0.4)

If you download the extension file (`.vsix`) manually, you can confirm it is the official, unmodified release by checking its SHA-256 hash.

| Edition | File | SHA-256 |
|---|---|---|
| Open VSX | `sentin.sentincast-pro-3.0.4.vsix` | `99a4066efdff45f3eb34538bd1171f986bad6ec21eb8916a7bfb45a843153244` |
| VS Marketplace | `SentinAILab.sentincast-pro-3.0.4.vsix` | `d6832afb2c99c8d4063ec5adb9642a7a7fa56c8c09b4c3a42e9ed2dfc29e7f47` |
| Enterprise (VS Marketplace) | `SentinAILab.sentincast-enterprise-3.0.4.vsix` | `c015c119a17844734ccba953ed8916ac398c9e3f5bfe1cbd37ce2a147707bf02` |

Check the hash:

- **Windows (PowerShell):** `Get-FileHash .\sentin.sentincast-pro-3.0.4.vsix -Algorithm SHA256`
- **macOS:** `shasum -a 256 sentin.sentincast-pro-3.0.4.vsix`
- **Linux:** `sha256sum sentin.sentincast-pro-3.0.4.vsix`

The result must match the table exactly. Installs from the Extensions view in VS Code are verified automatically.

## Plans

| Plan | What you get |
|---|---|
| **Free** | Code and diff explanations, problem explanations, Guard, AI autocomplete, code edit lock, and Ask Sentin up to 1,000,000 tokens per month |
| **Pro** (USD 20/month) | Everything: security scans, threat modeling, PR Review, Quality Gate, reports and Audit Pack. 7-day free trial, no credit card needed |
| **Teams & Enterprise** | Company plans with domain-restricted sign-up, company admins, shared keys and team rules |

See [pricing](https://sentincast.com/#pricing).

## Support

- Website and contact form: [sentincast.com](https://sentincast.com/#request)
- Email: [support@sentincast.com](mailto:support@sentincast.com)

---

SentinCast is a product by [SentinAI Lab](https://sentin.eu).

**Keywords:** SentinCast, Sentin Cast, AI code review, AI security code scanner, VS Code AI extension, threat modeling, SBOM, CWE, CVE, pull request review, code quality gate, audit evidence, AppSec.
