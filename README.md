# CivilMind — Municipal Intelligence & Urban Planning Platform

![Next.js](https://img.shields.io/badge/Next.js-App_Router-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Leaflet](https://img.shields.io/badge/GIS-Leaflet-199900?logo=leaflet&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

CivilMind is a municipal decision-support and urban intelligence web application built with Next.js, TypeScript, Leaflet GIS mapping, and Recharts analytics. It enables urban local bodies (ULBs), city planners, and citizens to inspect ward-level development indices, simulate budget allocations, predict infrastructure risks, and prioritize civic projects.

---

## Table of Contents

- [Problem Statement & Solution](#problem-statement--solution)
- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Known Limitations & Future Enhancements](#known-limitations--future-enhancements)
- [License](#license)

---

## Problem Statement & Solution

Municipal councils and nagar parishads often evaluate infrastructure needs, flood/utility risks, and ward budgets in siloed spreadsheets without spatial visibility. CivilMind consolidates ward metrics, interactive GIS maps, budget simulation, and AI-assisted prioritization into a single planning console.

---

## Features

- **Smart City GIS Map (`SmartCityMap.tsx`, `LeafletMapInner.tsx`):** Interactive Leaflet map displaying ward zones, projects, and infrastructure layers.
- **Ward Development Index (`WardDevelopmentIndex.tsx`):** Multi-factor ward scoring and comparative analytics.
- **Budget Optimizer & Simulator (`BudgetOptimizer.tsx`, `BudgetSimulator.tsx`):** Interactive allocation modeling across municipal departments.
- **Priority Engine & Risk Prediction (`PriorityEngine.tsx`, `RiskPrediction.tsx`):** Infrastructure risk surfacing and project ranking.
- **Digital Twin & Annual Plan Views (`DigitalTwinView.tsx`, `AnnualDevelopmentPlan.tsx`, `WhatShouldWeBuildNext.tsx`):** Planning visualizations, citizen impact calculator, and PDF/summary report generation (`ReportGenerator.tsx`).
- **AI Assistant & Recommendations (`AiAgentsHub.tsx`, `AiRecommendations.tsx`, `FloatingAiAssistant.tsx`):** Guided urban planning recommendations.

---

## Architecture

```mermaid
flowchart TD
    UI["Next.js App Router UI (src/app/page.tsx)"] --> Ctx["CivicContext State (src/context/CivicContext.tsx)"]
    Ctx --> Engine["City Intelligence Engine (src/services/cityIntelligenceEngine.ts)"]
    Ctx --> Data["Seeded Municipal Dataset (src/data/municipalData.ts)"]
    UI --> Modules["Planning Modules (GIS Map, Budget, Risk, Priority, Reports)"]
    UI --> Wow["Interactive Simulators (Digital Twin, Citizen Impact, Annual Plan)"]
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js (App Router), React, TypeScript |
| **Styling & Motion** | Tailwind CSS, Framer Motion, Lucide Icons, Canvas Confetti |
| **Mapping & Charts** | Leaflet, `react-leaflet`, Recharts |

---

## Project Structure

```text
Civicmind/
├── src/
│   ├── app/                      # Next.js App Router entry & global styles
│   ├── components/
│   │   ├── auth/                 # Auth screen UI
│   │   ├── common/               # City selector & floating AI assistant
│   │   ├── landing/              # Landing page
│   │   ├── modals/               # New project modal
│   │   ├── modules/              # Core municipal dashboards & Leaflet map
│   │   ├── onboarding/           # Location setup flow
│   │   └── wow/                  # Digital twin, budget simulator, annual plan
│   ├── context/CivicContext.tsx  # Client state provider
│   ├── data/municipalData.ts     # Baseline municipal dataset
│   ├── services/                 # Procedural city intelligence generator
│   └── types/index.ts            # TypeScript domain models
└── package.json
```

---

## Getting Started

```bash
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

### Production Build & Lint

```bash
npm run lint
npm run build
```

---

## Known Limitations & Future Enhancements

- **Client-Side Intelligence Simulation:** `src/services/cityIntelligenceEngine.ts` procedurally synthesizes ward profiles, budgets, and risk scores on the client without a live municipal backend database yet.
- **Lint Status:** `npm run lint` currently reports pre-existing ESLint warnings/errors across UI components (`no-explicit-any`, `prefer-const`, unused imports) that should be cleaned up alongside backend API integration.
- **Planned Enhancements:** Backend persistence (PostgreSQL/PostGIS), live census/GIS shapefile ingestion, and automated component tests.

---

## License

This project is licensed under the [MIT License](LICENSE).
