# McCoin MOF Platform — Figma UI Design System

**Figma File:** https://www.figma.com/design/9EzvZdcxAOM8JcPLKCiUHy  
**File Key:** `9EzvZdcxAOM8JcPLKCiUHy`

## Design Overview

Enterprise governance platform UI built to McCoin brand standards.  
Layout: 216px sidebar + 56px header + `#F1F5F9` content area.

## Brand & Design Tokens

| Token | Value | Usage |
|-------|-------|-------|
| Navy | `#07153B` | Sidebar logo, banners, primary buttons |
| Red | `#EC3B3B` | Active nav, CTAs, overdue indicators |
| Gold | `#D4A017` | VARA score, pending/warning states |
| Link Water | `#DAE6EA` | Secondary text on dark backgrounds |
| Nav BG | `#0D1117` | Sidebar background |
| Content BG | `#F1F5F9` | Main content area |
| Card | `#FFFFFF` | Card / panel backgrounds |
| Border | `#E2E8F0` | Card borders, dividers |
| Text Primary | `#0F172A` | Main body text |
| Text Secondary | `#475569` | Labels, subtitles |
| Text Tertiary | `#94A3B8` | Timestamps, placeholders |

## Status Colors

| Status | Color |
|--------|-------|
| Critical / Error | `#B91C1C` |
| High / Warning | `#B45309` |
| In Progress / Info | `#1D4ED8` |
| Success / Complete | `#166534` |
| Escalated | `#6D28D9` |

## Pages Built

### 🎨 Page 1 — Design System & Tokens
Complete design language reference: color swatches, typography scale (Display 48 → Label 11), button components (Primary Red/Navy, Secondary, Ghost, Disabled), sidebar nav component, StatCard component with colored top strip, PRD design tokens table.

### 🔐 Page 2 — Login & MFA (3 screens)
- **01A Login** (x=0): Navy left panel + right card with email/password + MFA notice
- **01B MFA Setup** (x=1500): QR code + manual key + 6 OTP inputs + Verify & Activate
- **01C MFA Verify** (x=3000): 6 OTP boxes + 28-second countdown + session timeout notice

### 🏠 Page 3 — Personal Workspace
Full app shell. Welcome banner with overdue alert. 4 StatCards (Tasks/Approvals/Acknowledgments/Completed). My Tasks table with 8 rows, priority + status pills, overdue highlighting in red. Pending Approvals panel (5 items, priority left borders). Pending Acknowledgments panel (4 docs, urgency badges, Sign CTAs). Recent Activity feed.

### 📊 Page 4 — CEO Executive Dashboard
VARA Readiness Score hero card (73%, gold progress bar). 4 KPI stat cards (Active Flows, Open Blockers, Pending Approvals, Phase Progress). 5-Phase VARA Programme panel with progress bars (Ph1+2 complete, Ph3 54%, Ph4+5 locked). Critical Blockers panel (3 items). Board Calendar with 3 upcoming events. CEO Approval Queue (5 critical items). KPI Scorecard table (5 metrics with RAG status).

### 📋 Page 5 — Flow Inventory (M02)
All 15 flows in full-width data table. Columns: Flow ID, Name, Tier (T1/T2), Criticality (Critical/High/Medium), Owner, Status (Active/Draft/Under Review), RACI status, Last Updated, Actions (View/Edit). Filter bar with search + dropdowns + export. 5 summary stat badges above table. Color-coded criticality and status pills.

### 📄 Page 6 — Document Register (M03)
15 representative documents from the 47-document inventory. Columns: Doc ID, Name, Type (Policy/Framework/Procedure), Level (L1/L2/L3), Owner, Status, Version, Ack Rate, Expiry, Actions (View/Ack). Type tabs (All/Policy/Procedure/Framework/etc.). Classification filter. Acknowledgment rate with RAG coloring.

### ✅ Page 7 — Approval Engine (M04)
Split-panel layout. Left: scrollable approval queue (8 items, priority left-border strips, selected item highlighted). Right: full detail panel for selected approval — meta fields, SoD-enforced approval chain visualization (3-step: MLRO → COO → CEO), supporting documents, notes/comments textarea, SoD warning banner, Approve/Reject/Return-for-Revision action buttons, action history.

### 🎯 Page 8 — Phase Tracker (M06)
Overall progress banner (73%, gold bar). 5 phase cards in timeline strip with connector lines. Expanded Phase 3 detail: 15 deliverables in 3-column grid with checkboxes (done = strikethrough + green, overdue = red border + dot). Phase Gate Review panel with gate requirements and Request Gate Review CTA.

### ⚠️ Page 9 — Risk & Control Register (M07)
5×5 risk heatmap with color-coded cells (Critical/High/Medium/Low) and risk count bubbles. Risk Register table (8 risks with Likelihood, Impact, Score, Rating, Owner, Status). Exception Management panel (3 open exceptions with self-close prevention — DB-level SoD enforcement shown by disabled Close button for creator).

## Component Inventory

- **StatCard**: colored top strip (2.5px), icon circle, value, label, sub-label
- **Sidebar Nav**: dark `#0D1117`, section labels, active state (left red accent + `#1A2332` bg)
- **DataTable Row**: alternating white/`#F8FAFC`, border-bottom `#F1F5F9`
- **ApprovalCard**: priority left-border (4px colored), type badge, title, meta row
- **StatusPill**: rounded pill with border matching text color
- **PriorityBadge**: colored bg/text pairs (Critical/High/Med/Low)
- **PhaseCard**: border + bg tinted by status, progress mini-bar
- **DeliverableCheckbox**: green fill when done (strikethrough text), red border when overdue
- **RiskHeatmapCell**: score-colored bg + border, count bubble overlay
- **Button variants**: Primary Navy `#07153B`, Primary Red `#EC3B3B`, Secondary ghost border
