# Project DNA — project-snapshot

## Project Identity

| Field | Value |
|-------|-------|
| **Project Name** | project-snapshot |
| **Repository** | `project-snapshot` |
| **Type** | Web Application (Vite) |
| **Primary Language** | TypeScript |
| **Package Manager** | npm |

---

## Purpose & Problem Statement

**Problem**: Developers need a quick way to capture and share project snapshots with technical metadata, architecture diagrams, and living documentation that stays in sync with the codebase.

**Solution**: A modern web application for project documentation and snapshot generation with Vite, TypeScript, and automated code analysis, featuring Persian localization.

---

## Target Users

- **Primary**: Development teams wanting automated project documentation
- **Secondary**: Freelancers and consultants needing client-facing project summaries
- **Tertiary**: Educators teaching software documentation best practices

---

## Core Features (Implemented)

| Feature | Status | Description |
|---------|--------|-------------|
| Codebase Analysis | ✅ Implemented | Automated type and dependency extraction |
| Architecture Diagrams | ✅ Integrated | Mermaid diagram generation |
| Persian Localization | ✅ Implemented | RTL support, Vazirmatn font |
| Responsive UI | ✅ Implemented | Tailwind CSS v4, mobile-first |
| Export Formats | ✅ Implemented | Markdown and JSON output |
| Task Backlog | ✅ Implemented | Integrated task tracking |

---

## Technical Requirements

| Requirement | Detail |
|-------------|--------|
| **Runtime** | Node.js 20+, Vite 5+ |
| **Language** | TypeScript 5+ |
| **Build Tool** | Vite with ESbuild |
| **UI Library** | shadcn/ui components |
| **Diagram Engine** | Mermaid CLI |