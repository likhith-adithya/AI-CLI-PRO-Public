<div align="center">
  <h1>✨ AI CLI PRO</h1>
  <p><strong>An independent AI & developer CLI command center for VS Code.</strong></p>

  <p>
    <a href="https://marketplace.visualstudio.com/items?itemName=likhith-adithya.ai-cli-pro">
      <img src="https://img.shields.io/badge/Version-0.1.0-6A11CB?style=for-the-badge&logo=visual-studio-code&logoColor=white" alt="Version">
    </a>
    <img src="https://img.shields.io/badge/Status-Tested-2ECC71?style=for-the-badge" alt="Status">
    <img src="https://img.shields.io/badge/Platform-macOS%20|%20Win%20|%20Linux-2575FC?style=for-the-badge" alt="Platforms">
  </p>

  <p>
    <img src="https://raw.githubusercontent.com/likhith-adithya/AI-CLI-PRO-Public/main/icon.png" width="160" alt="AI CLI PRO Logo">
  </p>

  <p>
    <em>Discover, provision, launch, and manage third-party AI and developer CLIs directly from your editor.</em>
  </p>

  <p>
    <a href="https://open-vsx.org/extension/likhith-adithya/ai-cli-pro">
      <img src="./download_badge.svg" width="230" alt="AI CLI PRO downloads badge">
    </a>
  </p>

  <p>
    <a href="https://open-vsx.org/extension/likhith-adithya/ai-cli-pro">
      <img src="./downloads_graph.svg" width="900" alt="Global adoption trend">
    </a>
  </p>

  <p>
    <a href="#quick-start"><strong>Quick Start</strong></a>
    &nbsp;·&nbsp;
    <a href="SECURITY.md">Security</a>
    &nbsp;·&nbsp;
    <a href="docs/legal/PRIVACY.md">Privacy</a>
  </p>

  <p>
    <img src="https://raw.githubusercontent.com/likhith-adithya/AI-CLI-PRO-Public/main/assets/FILE1.gif" width="720" alt="AI CLI PRO Demo">
  </p>
</div>



---

## Install AI CLI PRO

[Install from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=likhith-adithya.ai-cli-pro) or run this command in a terminal.

```sh
code --install-extension likhith-adithya.ai-cli-pro
```

If your terminal cannot find `code`, use the Marketplace link above. On macOS, open the VS Code Command Palette and run **Shell Command: Install 'code' command in PATH**.

### Install with npm

Requires Node.js 18 or later and a working `code --version` command. [Download the npm installer](downloads/ai-cli-pro-0.0.87.tgz) and run these commands in your download folder.

```sh
npm install -g ./ai-cli-pro-0.0.87.tgz
ai-cli-pro
```

For a one-time installation, run `npx ./ai-cli-pro-0.0.87.tgz` in the same folder. The installer asks VS Code to fetch the latest extension from the Marketplace.

---

## Key Features

- Unified sidebar for discovering and launching supported CLIs
- Guided provisioning via official installers or package managers
- Local model/runtime support where available (e.g., Ollama)
- Simple lifecycle operations: install, update, launch, remove

**Design notes:** AI CLI PRO intentionally delegates authentication, secrets, and provider-specific access to the third‑party CLIs. It does not extract, proxy, or store provider credentials.

---

## Highlights — CLI Power Words

- One‑click provisioning & instant launch
- Zero‑config discovery for developer tooling
- Native terminal UX — run CLIs where you work
- Fast dev loops: launch, test, iterate
- Secure by design — no credential harvesting
- Enterprise‑ready: audit trails & reproducible installs
- Extensible integrations & plugin‑style adapters
- Offline‑first local model support (where available)
- Unified CLI dashboard for multi‑cloud tooling
- Smart updates: safe, non‑destructive lifecycle actions

---

## ✨ Vibe Check — Gen Z Style

Welcome to the glow‑up for your terminal. AI CLI PRO is low‑friction, hype‑ready, and built for devs who want results fast — no cap.

- Plug‑and‑play integrations — get a CLI running in seconds ⚡
- 1‑click provisioning & instant launch — stress‑free setup 🚀
- Native terminal vibes — nothing lost, everything local 🖥️✨
- Offline‑first local model support where possible — stay productive anywhere 🌐↔️📦
- Secure by design — we never hoard your creds 🔒
- Extensible & modular — add integrations like plugins 🔌
- Audit‑ready installs for teams and orgs — compliant and tidy 📋✅

Want to flex your workflows? Open the sidebar, pick a CLI, and press launch. Simple as that — big energy, small setup.

---

## Supported Integrations (examples)

- Gemini CLI (Google)
- Claude Code (Anthropic)
- GitHub Copilot CLI
- Ollama (local runtimes)
- Hugging Face CLI

Full register: [docs/providers/THIRD-PARTY-CLIS.md](docs/providers/THIRD-PARTY-CLIS.md).

---

## Security & Privacy

See [SECURITY.md](SECURITY.md) and [docs/legal/PRIVACY.md](docs/legal/PRIVACY.md) for disclosure, telemetry, and privacy details.

---

## Contributing & Support

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). For support or to report issues, use the repository issue tracker or [SUPPORT.md](SUPPORT.md).

---

## License

Apache‑2.0 — see [LICENSE](LICENSE).

---

Built for developers who live in the terminal but work in the IDE.
