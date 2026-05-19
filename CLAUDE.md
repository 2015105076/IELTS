# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

IELTS study plan single-page web app for a Hong Kong PhD application (2026.05–2026.10). Target: overall 6.5, minimum 6.0 per band, stretch 7.0.

## Usage

Open `index.html` directly in a browser. No build step, no server, no dependencies.

## Architecture

Single-file HTML app (`index.html`, ~70 KB) with three layers:

- **CSS** — Dark glassmorphism theme, full-screen responsive layout, particle background, CSS animations (shimmer progress bars, fade-slide tab transitions, score pulse)
- **HTML** — 6 tabs via sticky nav: Dashboard, Weekly Plan (24 weeks), Daily Tracker (GitHub-style heatmap + check-in form), Mock Tests, Material Bank, Resources
- **JS** — All logic inline. Static plan data embedded as `EMBEDDED_DATA` object. Mutable state in `localStorage`.

## Data Persistence

Three localStorage keys:

| Key | Shape | Purpose |
|-----|-------|---------|
| `ielts_daily_logs` | `{ "2026-05-19": { listening, reading, writing, speaking, vocab, completed, note }, ... }` | Daily check-in minutes |
| `ielts_mock_tests` | `[{ id, date, source, listeningCorrect, readingCorrect, ... }]` | Mock exam records |
| `ielts_materials` | `{ "mat-0": "已掌握", ... }` | Material mastery state |

## Plan Data

`EMBEDDED_DATA` contains all static plan info derived from `IELTS_HongKong_PhD_Study_Plan.xlsx`:

- `dailyTracker[]` — 166 days (2026-05-19 to 2026-10-31), each with per-skill minute targets and task descriptions
- `weeklyPlans[]` — 24 weeks across 4 phases (基础补强期 → 真题强化期 → 提分冲刺期 → 最终稳定期)
- `targets[]` — Score targets per subject (Listening, Reading, Writing, Speaking, Overall)
- `phases[]` — 4 study phases with time ranges, focus areas, actions
- `materials[]` — 6 writing/speaking topic cards with keywords and scenarios
- `resources[]` — 6 study resource references (modules, materials, frequency, standards)
- `keyDates[]` — 5 milestone dates (plan start, first exam, second exam, final buffer, HKPFS deadline)

## Excel → Web Data Pipeline

If the Excel file is updated and needs to be reflected in the web app:

1. Parse with `xlsx` npm package: `node -e "const XLSX = require('xlsx'); ..."`
2. Convert Excel serial dates to ISO strings: `new Date((serial - 25569) * 86400 * 1000).toISOString().split('T')[0]`
3. Update the `EMBEDDED_DATA` object in the `<script>` tag
4. The `dailyTracker` IIFE auto-generates 166 daily entries from the 4-phase structure with per-phase task templates

## Key JS Functions

- `renderDashboard()` — Score cards, stats row, phase timeline with computed progress
- `renderHeatmap()` — GitHub-style week×day grid with month labels and day-of-week labels
- `selectDay(dateStr)` / `saveDayLog()` — Daily check-in form read/write
- `renderMockTests()` — Editable table with auto-scoring (correct count → band score)
- `setMaterialMastery(idx, level)` — Toggle material mastery state
- `togglePhase(header)` — Collapse/expand weekly plan accordion
