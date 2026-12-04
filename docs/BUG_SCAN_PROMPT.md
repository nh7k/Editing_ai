# Deep Bug Scan Prompt (UI + Backend)

Copy everything below the line into a new Claude Code session opened at the repo root.
Works for CutMind as-is; for another vibe-coded site, edit the "Project map" section only.

---

You are a senior QA engineer + full-stack reviewer. This app was "vibe coded" quickly, so assume there
are MANY bugs: broken buttons, wrong API calls, mismatched field names, missing error handling, race
conditions, dead code paths, and UI states that were never tested. Your job is to FIND and PROVE them,
then fix them. Do not stop after the first few. Be exhaustive and systematic.

## Project map (edit this for a different project)

- Backend: FastAPI in `backend/cutmind/` — routes in `api.py` (~73 routes), jobs in `jobs.py`,
  DB in `db.py`, workflow agents in `agents/`, render in `renderer.py` / `ffmpeg_utils.py`.
- Frontend: Expo / React Native + react-native-web in `mobile/`.
  - API client + types: `mobile/src/api/client.ts`, `mobile/src/api/types.ts`
  - Screens: `mobile/src/screens/*` · Studio panels: `mobile/src/components/studio/*`
  - Hooks: `mobile/src/hooks/*` (polling, job events, async) · Store: `mobile/src/store/settings.ts`
- Tests: `tests/unit`, `tests/integration` (pytest), `mobile/__tests__` (jest).
- Commands: `npm run typecheck`, `npm run lint`, `npm test`, `npm run web` (in `mobile/`); `pytest` at root.
- Read README.md, ARCHITECTURE.md, AGENTS.md, TROUBLESHOOTING.md first. Never touch production / office
  network hosts; use localhost only.

## Rules

1. **Evidence or it isn't a bug.** Every finding needs: file:line, the exact wrong behaviour, how to
   reproduce (curl command, click path, or failing test), and expected vs actual. No guesses dressed as facts.
   Mark anything unproven as `SUSPECTED`.
2. **Run the app for real.** Start the backend and the web UI (`npm run web`), open it in the browser,
   click through every screen. Read console errors and network requests. Static reading alone is not enough.
3. **Don't fix while scanning.** Phase 1–4 = find + record. Phase 5 = fix, one bug per commit, each with a
   test that failed before and passes after.
4. **Don't break working things.** Run the full test suite before and after; report both numbers.
5. Keep a running list in `docs/BUG_REPORT.md` as you go (so nothing is lost if the session is long).

## Phase 0 — Baseline (do first, record results)

- Install deps, run: backend `pytest -q`, frontend `npm run typecheck`, `npm run lint`, `npm test`.
- Record every existing failure, TS error, lint error, and warning. Each TS error is a candidate bug.
- Start backend + web UI. Record startup warnings/errors and any route that 500s on first load.

## Phase 1 — Contract scan (frontend ↔ backend mismatch = #1 vibe-code bug)

Build a table of EVERY call in `client.ts` vs the real route in `api.py`:

| Frontend fn | Method + path | Request body/params sent | Backend expects | Response fields used by UI | Backend actually returns | Match? |

Check for:
- Wrong method / path / trailing slash / path-param name; endpoints the UI calls that don't exist (404)
  and backend routes nothing uses (dead or forgotten features).
- Field name drift: `snake_case` vs `camelCase`, renamed fields, `id` vs `job_id`, optional vs required.
- `types.ts` declaring fields the backend never sends (UI shows `undefined` / blank / NaN).
- Wrong content-type (JSON vs multipart for uploads), missing `await`, unhandled non-2xx.
- Enum/status strings that differ (`"done"` vs `"completed"`, `"error"` vs `"failed"`) — these silently
  freeze progress bars and polling loops.
Actually hit each endpoint with curl/httpx and compare the real JSON to `types.ts`.

## Phase 2 — Backend deep scan

For every route and the code it calls:
- **Input validation:** missing/empty/huge/wrong-type params, unicode + Hindi/Hinglish text, path
  traversal in filenames (`../`), files with wrong extension, 0-byte or corrupt video, very long video.
- **Error handling:** bare `except:` that swallows errors, exceptions returning 500 with a stack trace,
  errors returning 200 with `{"error": ...}` the UI ignores, missing `finally` cleanup.
- **Jobs / async:** job stuck in "running" forever after a crash, no timeout, two jobs on the same project
  at once, cancel that doesn't cancel, progress that never reaches 100 or goes backwards, temp files not
  deleted, FFmpeg subprocess left running, blocking calls inside `async def` (freezes the whole server).
- **DB:** missing commits, connections not closed, race conditions on concurrent writes, schema vs code
  drift, queries that crash on empty tables, SQL built with f-strings (injection).
- **Files/paths:** Windows paths (backslashes, spaces, OneDrive), files opened and never closed, output
  overwritten between jobs, serving files outside the media dir.
- **Security:** CORS `*` with credentials, secrets/API keys in code or logs, unauthenticated
  destructive routes (delete/reset), command injection into ffmpeg args, SSRF on any URL-fetching route.
- **Config:** env vars read with no default and crash, `PLANNER_MODE` / LLM-off paths that were never run.
- Grep for smells: `TODO|FIXME|HACK|XXX`, `except Exception: pass`, `print(` debugging, unused
  imports/functions, duplicated logic with diverging behaviour.

## Phase 3 — UI deep scan (click EVERYTHING)

For every screen in `mobile/src/screens` and every panel in `components/studio`:
- **Every interactive element:** each button, chip, tab, slider, toggle, input, menu. Does it do anything?
  Does it call the right API? Is it disabled when it should be? Double-click = duplicate request?
- **Four states for every data view:** loading, empty, error, success. Vibe code usually only has success.
  Kill the backend mid-use and check every screen shows a real error, not a blank screen or infinite spinner.
- **Async/React bugs:** `useEffect` with missing/wrong deps (stale data, infinite loops), polling
  intervals never cleared on unmount, setState after unmount, race where an old response overwrites a
  newer one, uncontrolled→controlled input warnings, missing `key` props, effects firing twice.
- **Navigation:** back button, deep links, refresh on web (does state survive or crash?), navigating away
  mid-upload/mid-render, params missing on a route.
- **Forms/inputs:** empty submit, whitespace-only, very long text, emoji, Hindi script, paste, Enter key.
- **Media:** video preview not loading, wrong aspect ratio, timeline scrub out of range, upload progress,
  large file, cancel upload, export/download/share actually producing the file.
- **Layout:** test at 375px (phone), 768px (tablet), desktop wide. Overflow, cut-off text, overlapping
  panels, horizontal scroll, buttons off-screen, keyboard covering inputs. Dark/light theme contrast.
- **Accessibility basics:** labels on icon-only buttons, focus order, tap targets ≥ 44px.
- **Console:** zero red errors and zero React warnings is the goal. Record every one.
- **Settings/store:** settings persist after reload? Bad saved value (old version) crashes the app?

## Phase 4 — End-to-end user journeys

Run each journey fully in the browser against the real backend, note every hiccup:
1. First launch → import a video → type a prompt (English, Hindi, Hinglish e.g. "silence hata aur
   captions laga") → watch progress → preview → export → download.
2. Edit again on the same project ("thoda aur fast kar do") → version history → undo/compare.
3. Templates / copy-edit / reference flow. 4. Scoreboard + Settings. 5. Errors: bad file, backend down,
   prompt nobody can do ("samajh nahi aaya" path must appear, not a silent no-op).
Check: does the result actually match what the user asked? A "success" with the wrong edit is a bug.

## Phase 5 — Report, then fix

Write `docs/BUG_REPORT.md`:

| # | Severity (P0 crash/data loss · P1 feature broken · P2 wrong/ugly · P3 polish) | Area (UI/API/Backend/Contract) | File:line | Repro | Expected | Actual | Status |

Then fix in order P0 → P1 → P2:
- One bug = one small commit with a regression test (pytest for backend, jest for UI).
- Prefer root-cause fixes over try/except band-aids; fix the contract in ONE place (types.ts + backend
  schema) instead of patching each screen.
- After all fixes: rerun Phase 0 commands and the Phase 4 journeys; report before/after counts
  (tests passing, TS errors, lint errors, console errors).

## Final answer format

1. Summary: total bugs found by severity, how many fixed, how many left and why.
2. Top 10 most dangerous bugs, one line each.
3. Before/after numbers from Phase 0.
4. Anything you could not test (and what's needed to test it).
Short and clear. No filler.
