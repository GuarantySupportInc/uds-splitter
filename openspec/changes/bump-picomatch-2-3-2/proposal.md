## Why

Snyk reports picomatch 2.3.1 in `package-lock.json`, with two issues:
- SNYK-JS-PICOMATCH-15765511: ReDoS, High
- SNYK-JS-PICOMATCH-15765513: Prototype Pollution, Medium

Neither has a known exploit, and the priority score is 124, so Snyk's bot never opens a PR for it. picomatch reaches the packaged app as a transitive runtime dependency (`electron-reload` → chokidar → anymatch / readdirp → picomatch). 2.3.2 fixes both issues inside the same major.

## What Changes

- `package-lock.json`: picomatch 2.3.1 → 2.3.2, through `npm update picomatch --package-lock-only`. Every parent already allows `^2.3.x`. `package.json` is unchanged.
- OpenSpec is initialized in this repo (approved by Nate 2026-12-11).

## Impact

- **Users:** nothing changes until a new release build is cut and published. This change does not cut one; that's the 2026-11-30 decision, still standing.
- **Code:** none. A patch release of a transitive dependency.

## Non-Goals

- Cutting a release.
- Moving to picomatch 3 or 4, which the parents don't accept.
- Any other dependency change.
