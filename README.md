# Project Snapshot

<div align="center">

![Project Snapshot Logo](public/logo.png)

**Automated Project Documentation & Architecture Snapshot Generator**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[🇬🇧 English](#-project-snapshot) • [🇮🇷 فارسی](README.fa.md) • [📖 Documentation](#-documentation) • [🚀 Quick Start](#-quick-start) • [🤝 Contributing](#-contributing)

</div>

---

## 🌟 Overview

**Project Snapshot** is an automated **codebase analysis and documentation generator** that creates comprehensive, up-to-date project snapshots including **architecture diagrams**, **dependency graphs**, **API inventories**, **test coverage maps**, and **team knowledge capture** — all from your source code and git history.

### 🎯 Why Project Snapshot?

| Problem | Project Snapshot Solution |
|---------|--------------------------|
| Documentation drifts from code | **Auto-generated** from AST, git, config files |
| Architecture unknown to new hires | **Visual diagrams** — Mermaid, PlantUML, D2 |
| Dependency risks hidden | **Supply chain analysis** — licenses, vulnerabilities, outdated |
| Tribal knowledge lost | **Interactive wiki** — searchable, versioned, linked |
| No Persian support | **Full RTL** — Persian UI, reports, comments |

---

## ✨ Features

### 🔍 **Codebase Analysis**
- **AST parsing** — TypeScript, Python, Go, Rust, JavaScript (via Tree-sitter)
- **Module graph** — Imports, exports, circular dependencies, barrel files
- **API inventory** — REST, GraphQL, gRPC, tRPC endpoints with schemas
- **Database schema** — Prisma, Drizzle, SQLAlchemy, Django ORM extraction
- **Config inventory** — package.json, Cargo.toml, go.mod, pyproject.toml, docker-compose

### 📊 **Visual Documentation**
| Output | Format | Use Case |
|--------|--------|----------|
| **Architecture** | Mermaid / D2 / PlantUML | System overview, service boundaries |
| **Dependencies** | Graphviz / Cytoscape | Import cycles, coupling, fan-in/out |
| **API Map** | OpenAPI / AsyncAPI | Consumer onboarding, contract testing |
| **Test Coverage** | Istanbul / Custom | Gap analysis, risk heatmap |
| **Git Insights** | Custom | Churn, ownership, hotspots, bus factor |

### 🤖 **AI-Enhanced Documentation**
- **Code summaries** — LLM-generated module/class/function descriptions
- **README generation** — From package.json, main entry points, CLI help
- **Changelog** — From conventional commits + PR titles
- **Decision records** — ADR extraction from comments/PRs
- **Glossary** — Domain terms from code, comments, types

### 📈 **Health Metrics**
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| **Cyclomatic complexity** | AST | > 15 per function |
| **Coupling** | Import graph | > 0.7 afferent/efferent |
| **Test coverage** | Istanbul/Vitest | < 80% critical paths |
| **Dependency freshness** | Package manager | > 30 days behind |
| **License compliance** | SPDX | Non-permissive detected |
| **Vulnerabilities** | OSV/GitHub Advisory | Any CVE > CVSS 7 |

### 🔄 **CI/CD Integration**
```yaml
# .github/workflows/snapshot.yml
- name: Generate Snapshot
  run: npx project-snapshot generate --format=html,markdown,json
- name: Upload Artifacts
  uses: actions/upload-artifact@v4
  with:
    name: project-snapshot
    path: .snapshot/
- name: Comment PR
  uses: actions/github-script@v7
  with:
    script: |
      // Post summary to PR
```

### 🌍 **Persian Support**
| Feature | Implementation |
|---------|----------------|
| **RTL UI** | Tailwind RTL for dashboard |
| **Persian Reports** | Generated docs in Persian |
| **Jalali Dates** | In timestamps, changelogs |
| **Persian Numbers** | ۱۲۳۴۵۶۷۸۹۰ in metrics |

---

## 🏗️ Architecture

### Tech Stack

| Layer | Technology |
|-------|------------|
| **Framework** | Next.js (App Router) |
| **Runtime** | React 19 |
| **Language** | TypeScript 5 (Strict) |
| **Styling** | Tailwind CSS v4 |
| **Parsing** | Tree-sitter (WASM), TypeScript Compiler API |
| **Graph** | Graphology + Cytoscape / Dagre |
| **Diagrams** | Mermaid, D2, PlantUML (CLI) |
| **AI** | OpenAI / Local LLM (Ollama) |
| **CLI** | Node.js standalone binary (pkg) |
| **Deployment** | Vercel / Docker / Binary |

### Project Structure

```
project-snapshot/
├── packages/
│   ├── core/                   # Analysis engine
│   │   ├── parsers/            # Tree-sitter parsers
│   │   ├── analyzers/          # Module, API, DB, Git
│   │   ├── generators/         # Diagram, doc, metric
│   │   └── index.ts
│   ├── cli/                    # CLI binary
│   │   ├── commands/
│   │   └── index.ts
│   ├── web/                    # Next.js dashboard
│   │   ├── app/
│   │   ├── components/
│   │   └── lib/
│   └── shared/                 # Types, utils
├── scripts/
├── .env.example
├── package.json
├── turbo.json                  # Turborepo config
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 20+
- **Git** repository to analyze

### Installation

```bash
# As CLI tool (global)
npm install -g project-snapshot

# Or via npx (no install)
npx project-snapshot analyze ./my-project

# Or as library
npm install project-snapshot
```

### Basic Usage

```bash
# Analyze current directory
project-snapshot analyze

# Analyze specific path
project-snapshot analyze ./my-project --output .snapshot

# Generate specific outputs
project-snapshot analyze --format mermaid,d2,html,json

# With AI summaries (requires OpenAI key)
project-snapshot analyze --ai --openai-key $OPENAI_KEY

# CI mode (exit code on issues)
project-snapshot analyze --ci --fail-on complexity,coverage,vulns

# Serve dashboard
project-snapshot serve --port 3000
```

### Configuration

Create `snapshot.config.json`:

```json
{
  "include": ["src/**/*", "tests/**/*", "package.json", "prisma/**/*"],
  "exclude": ["node_modules", ".next", "dist", "*.test.ts", "*.spec.ts"],
  "parsers": {
    "typescript": true,
    "python": true,
    "go": true,
    "rust": true
  },
  "analyzers": {
    "architecture": true,
    "dependencies": true,
    "api": true,
    "database": true,
    "git": true,
    "metrics": true
  },
  "output": {
    "formats": ["mermaid", "d2", "html", "markdown", "json"],
    "directory": ".snapshot",
    "aiSummaries": false
  },
  "thresholds": {
    "complexity": 15,
    "coverage": 80,
    "coupling": 0.7
  },
  "persian": {
    "enable": true,
    "reports": true,
    "ui": true
  }
}
```

---

## 🛠️ Development

```bash
git clone https://github.com/mohammadhossein-asadi/project-snapshot.git
cd project-snapshot
npm install
npm run build
npm run dev          # Web dashboard
npm run cli          # CLI development
npm run test         # Vitest
npm run lint         # ESLint
```

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | System design |
| [Parser Guide](docs/PARSERS.md) | Adding language parsers |
| [Analyzer API](docs/ANALYZERS.md) | Custom analyzers |
| [CI Integration](docs/CI_INTEGRATION.md) | GitHub Actions, GitLab CI |
| [AI Features](docs/AI_FEATURES.md) | LLM integration |
| [Deployment](docs/DEPLOYMENT.md) | Vercel, Docker, Binary |

---

## 🚀 Deployment

### CLI Binary

```bash
# Build standalone binary
npm run build:cli
# Output: dist/project-snapshot (Linux/macOS/Windows)
```

### Web Dashboard

```bash
vercel --prod
# Or Docker
docker build -t project-snapshot .
docker run -p 3000:3000 project-snapshot
```

---

## 🔒 Security

- **No code upload** — Analysis runs locally
- **AI opt-in** — Explicit `--ai` flag, configurable endpoints
- **No telemetry** — Zero tracking by default
- **Sandboxed parsing** — Tree-sitter WASM isolation

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📋 Roadmap

- [x] Core analyzers (TS, Python, Go, Rust)
- [x] Mermaid/D2/PlantUML generation
- [x] CLI + Web dashboard
- [x] Git insights
- [x] Persian RTL support
- [ ] AI summaries (Ollama + OpenAI)
- [ ] Incremental analysis (watch mode)
- [ ] IDE extensions (VS Code, JetBrains)
- [ ] Team dashboard (multi-repo)
- [ ] Compliance reports (SOC2, ISO27001)

---

## 📄 License

**MIT License** — See [LICENSE](LICENSE)

---

## 🙏 Acknowledgments

- **Tree-sitter** — Incremental parsing
- **Mermaid** — Diagram as code
- **D2** — Declarative diagramming
- **Graphology** — Graph theory library
- **Vazirmatn Font** — Persian typography

---

## 📞 Support & Community

- **Issues**: [GitHub Issues](https://github.com/mohammadhossein-asadi/project-snapshot/issues)
- **Discussions**: [GitHub Discussions](https://github.com/mohammadhossein-asadi/project-snapshot/discussions)

---

<div align="center">

**Built with ❤️ for teams who value living documentation**

[🇬🇧 English](README.md) • [🇮🇷 فارسی](README.fa.md) • [⭐ Star us on GitHub](https://github.com/mohammadhossein-asadi/project-snapshot)

</div>