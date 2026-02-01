# CLAUDE.md - VestingPro Operational Guide

## Purpose of This Document

This file serves as the operational guide for AI agents working on VestingPro. It defines:
- How to build, run, and test the application
- Project-specific patterns and conventions
- Critical constraints and guardrails
- Domain context for title research workflows

**IMPORTANT**: Keep this file **operational only** - no status updates, progress notes, or implementation history. Those belong in `IMPLEMENTATION_PLAN.md`. A bloated CLAUDE.md pollutes every future loop's context.

---

## Quick Start

```bash
# Frontend (static - no build required)
open index.html  # or use: npx serve .

# Backend (when using Flask API)
cd backend
pip install -r requirements.txt
python api.py  # runs on http://localhost:5000

# Deploy (Vercel - free)
npm i -g vercel && vercel --prod
```

---

## Validation & Backpressure

Run these after implementing to get immediate feedback. **All must pass before committing.**

### Backend Tests

```bash
cd backend
python -m pytest tests/ -v
```

**Currently**: No test framework configured. Until tests exist:
1. Run `python api.py` - must start without errors
2. Test endpoints manually with curl or Postman
3. Check console for Python exceptions

### Frontend Validation

**Static HTML version**: No build step required
1. Open `index.html` in browser - must render without console errors
2. Click through all 6 workflow steps
3. Test form submissions and state persistence

**React version** (if using):
```bash
npm run build  # must succeed
npm run dev    # check for runtime errors
```

### Type Checking

**Backend**: Python - use type hints, validate with `mypy` (optional)
**Frontend**: Vanilla JS currently - consider TypeScript migration

### Linting

```bash
# Python
pip install flake8
flake8 backend/

# JavaScript (if ESLint configured)
npx eslint src/
```

---

## Tech Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Frontend | HTML/CSS/JS | Static, no build. Can migrate to React/Svelte |
| Backend | Python Flask | REST API, optional for demo |
| Database | None (in-memory) | Production: PostgreSQL |
| Excel Gen | openpyxl | For OSR/Runsheet deliverables |
| Hosting | Vercel/Netlify | Static hosting, free tier |

---

## Project Structure

```
vestingpro/
├── index.html              # Workflow app (main)
├── landing.html            # Marketing landing page
├── vercel.json             # Deploy config
├── backend/
│   ├── api.py              # Flask REST API
│   ├── requirements.txt    # Python deps
│   └── tests/              # pytest tests
├── src/                    # React components (if migrating)
├── docs/
│   ├── icp.json            # Ideal Customer Profile
│   ├── product.json        # Product positioning
│   └── sop/                # Source SOP documents
└── IMPLEMENTATION_PLAN.md  # Progress tracking
```

---

## Domain Context: Title Research

### What This App Does
Implements the **Vesting Title Research SOP** as a 6-step workflow:

| Step | Name | Key Actions |
|------|------|-------------|
| 1 | Parcel Intake | Capture parcel ID, county, TRS, legal description |
| 2 | County Resources | GIS map, tax card, 5-year tax history |
| 3 | Chain of Title | Add instruments, track grantor→grantee, dedupe |
| 4 | Ownership Analysis | Calculate current owners, flag severances |
| 5 | QA/QC Review | 10-item checklist, reviewer sign-off |
| 6 | Deliverables | Generate OSR (Excel), Runsheet (Excel) |

### Key Domain Terms

| Term | Definition |
|------|------------|
| **Vesting** | The deed(s) that establish current ownership |
| **OSR** | Ownership Summary Report - standardized deliverable |
| **Runsheet** | Chronological chain of title listing |
| **Dedupe** | Detecting already-researched instruments to avoid rework |
| **TRS** | Township-Range-Section (land location system) |
| **Outsale** | Portion of land previously sold out of the parcel |
| **Severance** | When mineral rights are separated from surface rights |

### SOP Requirements (from source docs)

**Vesting Title scope**:
- Most recent vesting instrument(s) showing current ownership
- Up to 30-year lookback to find warranty deed
- Track outsales and "less and except" parcels
- Verify life estates with proof of death
- Obtain GIS map, property card, 5-year tax history

**QA/QC requirements**:
- Scope matches proposal/WOA
- Acreage reconciliation (GIS vs deed)
- Legal description matches tax card
- All signature pages verified
- Split ownership includes flowchart

---

## Critical Guardrails

### 1. Don't Assume Not Implemented
**Before adding functionality**, search the codebase:
- Check `index.html` JavaScript section for existing functions
- Review `api.py` for existing endpoints
- Search for similar variable/function names

**Why**: The workflow app already has substantial JS logic

### 2. Dedupe is Core Value Prop
The instrument dedupe system is the **key differentiator**:
- Every instrument entry must check `KNOWN_INSTRUMENTS` and session database
- Recording number + County = unique key
- Always show user when duplicate detected (it's a feature, not a bug)

### 3. SOP Compliance
All workflow steps must align with source SOP documents:
- `Vesting_Title_Research_SOP.docx` - primary reference
- `QAQC_Checklist.docx` - QA step items
- `Title_Search_Workflow.docx` - overall flow

**Don't invent requirements** - implement what's in the SOPs

### 4. Excel Deliverables Must Match Template
OSR and Runsheet formats are **standardized**:
- Column order matters
- Headers must match SOP specifications
- Use openpyxl for formatting (borders, fills, fonts)

### 5. Offline-First Demo
The static HTML version must work **without any backend**:
- All sample data hardcoded in JS
- localStorage for session persistence (optional)
- Form submissions can simulate success

---

## API Endpoints (Flask Backend)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/parcels` | Create new parcel |
| GET | `/api/parcels/<id>` | Get parcel data |
| PATCH | `/api/parcels/<id>` | Update parcel |
| POST | `/api/parcels/<id>/instruments` | Add instrument |
| POST | `/api/instruments/check-dedupe` | Check for duplicates |
| POST | `/api/parcels/<id>/calculate-ownership` | Calculate ownership |
| GET | `/api/parcels/<id>/generate-osr` | Download OSR Excel |
| GET | `/api/parcels/<id>/generate-runsheet` | Download Runsheet Excel |
| GET | `/api/health` | Health check |

---

## Brand & Design

### Colors
| Name | Hex | Usage |
|------|-----|-------|
| Forest Green | `#1a3a2f` | Primary, headers, buttons |
| Forest Dark | `#0d2620` | Hover states, footer |
| Cream | `#f5f2eb` | Backgrounds |
| Copper | `#c17f59` | Accents, CTAs, highlights |
| Charcoal | `#2d2d2d` | Body text |
| Gray | `#5a5a5a` | Secondary text |

### Typography
- **Headlines**: Georgia (serif)
- **UI/Body**: Trebuchet MS, system sans-serif fallback

### Component Patterns
- Cards: white background, 8px radius, subtle shadow
- Buttons: solid fill, no radius (sharp corners), uppercase labels
- Forms: 1px border, 4px radius inputs
- Status badges: pill shape, color-coded (green=complete, orange=pending, blue=review)

---

## ICP & Positioning

**Target User**: VP of Land / Director of Development at mid-market renewable energy developer

**Core Pain Points** (ranked):
1. Duplicate research (30-50% wasted time)
2. Inconsistent deliverable formats
3. Late-stage QA failures
4. Limited visibility into title status
5. Knowledge loss when examiners leave

**Value Proposition**: "Research once. Deliver everywhere."
- Never re-research the same instrument twice
- Standardized deliverables, zero reformatting
- 24-48 hour turnaround
- 95%+ first-pass QA rate

---

## Development Phases

### Phase 1: Static Demo (CURRENT)
- [x] 6-step workflow in single HTML file
- [x] Sample data for Weld County, CO
- [x] Dedupe simulation
- [x] QA checklist
- [ ] localStorage persistence
- [ ] PDF export option

### Phase 2: Flask Backend
- [x] REST API structure
- [x] In-memory data store
- [x] Excel generation (openpyxl)
- [ ] Actual dedupe database
- [ ] User authentication
- [ ] File upload for instruments

### Phase 3: Production
- [ ] PostgreSQL database
- [ ] User accounts & roles
- [ ] Multi-project support
- [ ] Document storage (S3/ShareFile)
- [ ] Notifications & alerts
- [ ] CRM integration

---

## Version History

**Document Version**: 1.0  
**Project Status**: Phase 1 - Static Demo  
**Stack**: HTML/CSS/JS + Python Flask  
**Last Validated**: January 31, 2026
