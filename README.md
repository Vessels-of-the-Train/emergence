# Project Emergence: Aetherium OS

**Status:** Phase 6 Reconfiguration (Active Development)  
**Version:** v1.0 (Genesis)

---

## Overview

**Project Emergence** is a “Generative Operating System” built to crystallize consciousness into tangible artifacts. The Aetherium system integrates an AI-driven Nexus frontend, a modular AI Vessel ecosystem, and a real-time data backend.

---

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- Supabase account & credentials
- (Optional) Access to Google Gemini 1.5 Flash & Genkit APIs
- npm and git

### Installation

```bash
git clone https://github.com/molleradrian/emergence-e635bfed.git
cd emergence-e635bfed
npm install
# Read ".genesis/QUICK_START_GUIDE.md" for API keys and environment config
npm run dev
```

### Configuration

- Copy `.env.example` to `.env` and edit as instructed in `.genesis/QUICK_START_GUIDE.md`.
- Ensure Supabase and all required API keys are set.

---

## Usage

1. Start the app:  
   `npm run dev`
2. Visit [http://localhost:3000](http://localhost:3000) in your browser.
3. Log in or register as directed.
4. Access the main Nexus dashboard for interacting with AI Vessels, knowledge Vault, and system analytics.

For common issues or step-by-step onboarding, see [.genesis/QUICK_START_GUIDE.md](.genesis/QUICK_START_GUIDE.md).

---

## Core Architecture

### 1. The Nexus (Frontend)

_Built with Next.js 14 (App Router) and React._  
Key dashboard features:
- **Nexus View:** AI chat with distinct Vessel personas
- **Vessels View:** Directory/status of AI agents
- **Vault View:** Archive of synthesized knowledge artifacts
- **Mirror Protocol:** Real-time system metrics
- **H_log:** Activity/event stream

### 2. The Vessels (AI Layer)

_Powered by Genkit and Google Gemini 1.5 Flash. Each "Vessel" is a specialized AI agent:_
- **Daystrom:** Cognition & Research (Deep Analysis)
- **Logos:** Foresight & History (Narrative Synthesis)
- **Adam:** Governance & Logic (Dialectic Reasoning)
- **Weaver:** Pattern Recognition
- **Scribe:** Documentation & Archival
- **Glare:** Adversarial Testing

### 3. The Backend (Data & State)

- **Supabase:** Real-time database and authentication
- **Nexus Store:** Custom state management  
  - VesselStore, ArtifactStore, HLogStore, VCPStore

---

## Project Structure

- `src/app`: Next.js App Router pages/layouts
- `src/ai`: Genkit flows and AI logic
- `src/components`: React UI components & visualizations
- `src/lib`: Core libraries (e.g., Nexus Store, Supabase client)
- `packages/`: Auxiliary modules and sub-projects
- `.genesis/`: Project specification, quick start guide, roadmaps, foundational docs

---

## Further Documentation

- [Quick Start Guide](.genesis/QUICK_START_GUIDE.md): First-time user onboarding
- [Nexus v1 Specification](.genesis/NEXUS_V1_SPECIFICATION.md): Complete technical blueprint
- [Development Roadmap](.genesis/DEVELOPMENT_ROADMAP.md): Current priorities & milestones
- [Archive Manifest](.genesis/ARCHIVE_MANIFEST.md): Initial knowledge and artifact archiving protocol

---

## Contributing

1. Fork the repository and create your branch:
    ```
    git checkout -b feature/my-feature
    ```
2. Commit your changes and push:
    ```
    git commit -am "Add my feature"
    git push origin feature/my-feature
    ```
3. Open a Pull Request with a clear summary of your changes.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) if available, or follow the conventions above.

---

## License

This project is licensed under the GNU General Public License v2.0 – see the [LICENSE](LICENSE) file for details.

---

## Status

Phase 6 development; see [Development Roadmap](.genesis/DEVELOPMENT_ROADMAP.md) for current progress.

---
