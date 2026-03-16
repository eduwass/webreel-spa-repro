# WebReel SPA Navigation Recording Bug

Minimal reproduction for [vercel-labs/webreel#21](https://github.com/vercel-labs/webreel/pull/21).

## The bug

WebReel's video recording freezes after the first SPA (client-side) navigation. Steps execute correctly and screenshots capture the right pages, but the video only shows the first page.

This affects any app using client-side routing: **Next.js**, **Inertia.js**, **React Router**, **SvelteKit**, **Vue Router**, or even vanilla `history.pushState`.

## Reproduce

```bash
# 1. Serve the SPA
npx serve -p 3333

# 2. Record (in another terminal)
npx webreel record spa-bug --verbose

# 3. Check the video
open recordings/spa-bug.mp4
```

**Expected:** Video shows Home → About → Contact (3 pages).
**Actual:** Video freezes on Home page. About and Contact never appear in the video.

> Screenshots (`recordings/01-home.png`, `02-about.png`, `03-contact.png`) all capture correctly — only the video is broken.

## Root cause

Three issues in `@webreel/core`:

1. **`chrome-headless-shell` + `--enable-begin-frame-control`** (`chrome.ts`): The headless shell's compositor only updates on explicit `BeginFrame` calls. SPA navigations (DOM swaps via `history.pushState`) don't trigger compositor updates, so `Page.captureScreenshot` returns stale frames indefinitely.

2. **`raceStop` in capture loop** (`recorder.ts`): `captureScreenshot` hangs during SPA transitions. The step executor finishes first, `stop()` resolves `stoppedPromise`, and `raceStop` returns `null` — killing the capture loop before the new page renders.

3. **CDP detach errors** (`recorder.ts`): SPA navigations can temporarily detach the CDP page target. "Not attached to an active page" errors count towards the 10-consecutive-error abort threshold, prematurely stopping recording.

## Fix

PR [#21](https://github.com/vercel-labs/webreel/pull/21) adds a `spa` config option:

```json
{
  "spa": true,
  "videos": { ... }
}
```

When enabled:
- Uses standard Chrome for Testing with `--headless=new` (full rendering pipeline)
- The compositor correctly processes DOM updates after SPA navigations

The recorder resilience fixes (timeout-based capture + CDP error retry) are applied unconditionally and benefit all recordings.

### Test the fix

```bash
# Record with the fix (spa: true)
npx webreel record spa-fix --verbose
open recordings/spa-fix.mp4
```

## This repo

- `index.html` — Minimal SPA with 3 pages using `history.pushState`
- `webreel.config.json` — Two videos: `spa-bug` (reproduces the issue) and `spa-fix` (uses `spa: true`)
