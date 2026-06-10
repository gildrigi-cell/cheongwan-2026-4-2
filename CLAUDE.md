# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**청완 4-2 신용마을 (Cheongwan 4-2 Credit Village)** — a Korean classroom management SPA that tracks student grades, quests, fines, and department workflows for class 2026-4-2. Deployed as a static file (GitHub Pages or Google Apps Script web app).

## Architecture

The entire application lives in a single file: **`index.html`** (~3,906 lines). It contains inline CSS, inline HTML templates, and a single `<script type="module">` block with all application logic. There is no build process, no bundler, and no package manager.

### Deployment Context

The file contains `<?= webAppUrl ?>` — a Google Apps Script template expression. When served directly from GitHub Pages, this is not substituted and falls back to `DEPARTMENT_ACTION_URL_FALLBACK`. When deployed as a Google Apps Script Web App, the expression is substituted server-side.

### Data Flow

```
Firebase Auth (Google OAuth)
  → onAuthStateChanged
    → loadAll(user)
      → resolve user identity (Firestore users/{uid} or emailIndex/{emailId})
      → getDoc classes/2026-4-2/dashboard/current  → dashboardData (global)
      → query pending requests collections
      → renderAll()
```

`dashboardData` (from `classes/2026-4-2/dashboard/current`) is the single source of truth for all student scores, quests, fines, and grade distributions. It is read once on load; there is no realtime listener. Mutations go to Firestore request collections and are processed externally (by Google Apps Script).

### Firestore Collections

All under `classes/2026-4-2/`:

| Collection | Purpose |
|---|---|
| `dashboard/current` | Master snapshot — students, scores, quests, fines, grade distribution |
| `emailIndex/{emailId}` | Maps email → student profile; also stores department assignments |
| `users/{uid}` | Auth lookup, role (`teacher`/`student`/`department`) |
| `requests` | Quest completion and morning attendance requests (status-based workflow) |
| `fineRequests` | Fine payment requests |
| `undoRequests` | Undo-log requests |
| `departmentLogs` | Historical department action records |
| `fineRules` | Configurable fine rule definitions |

Request status lifecycle: `"부서에서 확인중"` → `"요청 취소"` (cancelled by student) or processed by department.

### Department System

Five departments, each with a dedicated render function and Apps Script action handler:

- `educationDept` — `renderEducationDept()` / quest batch processing
- `statisticsOffice` — `renderStatisticsDept()` / morning attendance
- `courtDept` — `renderCourtDept()` / fine issuance and payment
- `taxDept` — `renderTaxDept()`
- `adminDept` — `renderAdminDept()` / score assignment

Department actions POST to `DEPARTMENT_ACTION_URL` (Google Apps Script) via `postAppsScriptAction()` with `mode: "no-cors"` — responses are fire-and-forget.

### Grade System

Grades are stored as integers 1–5 in `dashboardData`:

| Value | Name | CSS class |
|---|---|---|
| 1 | 다이아 (Diamond) | `grade-dia` |
| 2 | 골드 (Gold) | `grade-gold` |
| 3 | 실버 (Silver) | `grade-silver` |
| 4 | 브론즈 (Bronze) | `grade-bronze` |
| 5 | 주의 (Warning) | `grade-warn` |

### Key Functions

- `loadAll(user)` — post-login init; resolves identity, fetches dashboard, renders
- `showPage(page)` — switches visible page (`dashboard`, `my`, `records`, `board`, `teacher`, `dept`)
- `renderAll()` — calls all page-specific render functions
- `findMyStudent()` — matches logged-in user to a student in `dashboardData.students` (tries UID → number → name → email, in that order)
- `postAppsScriptAction(action, payload)` — POSTs to Apps Script endpoint; `no-cors` so no response body
- `safe(v)` — HTML-escapes values; always use this when injecting user data into `innerHTML`
- `num(v)` — normalizes numeric display (rounds to 1 decimal, integers shown without decimal)
- `emailToIndexId(email)` — converts email to Firestore document ID (replaces `.` with `_`, strips domain suffix conventions)

### Window-Global Event Handlers

Inline HTML `onclick` attributes call functions exposed on `window.*`. The block at lines 3858–3904 registers all such handlers. When adding new interactive elements with inline handlers, add the function to this block.

## Development

There are no build steps, test suites, or linters configured. Development is done by editing `index.html` directly and refreshing a browser.

To test locally, serve the file over HTTP (not `file://`, because Firebase Auth requires a real origin):

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

Firebase Auth will reject `localhost` unless it is added to the authorized domains in the Firebase Console (`cheongwan-4-2-credit` project → Authentication → Settings → Authorized domains).

## Conventions

- All CSS is at the top of `<style>`. Version markers (`/* v12: ... */`) in CSS comments describe when sections were added — preserve this pattern.
- Responsive breakpoints: 1100px, 900px, 680px, 640px.
- CSS variables defined in `:root` — use them instead of hardcoded colors.
- Korean strings are used for all UI text and Firestore status values. Status string literals like `"부서에서 확인중"`, `"요청 취소"`, `"처리완료"` must match exactly across read and write sites.
- `innerHTML` is used extensively for rendering. Always sanitize with `safe()` for any user-controlled or Firestore-sourced string.
