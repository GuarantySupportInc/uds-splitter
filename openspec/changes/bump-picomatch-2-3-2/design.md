## Context

picomatch 2.3.1 is in `package-lock.json` 4 times, each through file-watching packages (chokidar's anymatch and readdirp). `electron-reload` is a runtime `dependency`, so npm marks picomatch as a production package, and it ships in the packaged app. The patterns picomatch evaluates come from the app's own watch configuration, not from user input, so the ReDoS is very hard to reach.

## Decisions

### D1: Lockfile-only update to 2.3.2
Run `npm update picomatch --package-lock-only --ignore-scripts` in node:22. This moves each occurrence to 2.3.2 within the existing ranges.

Alternatives rejected:
- **npm `overrides` pinning picomatch:** not needed, since the ranges already allow 2.3.2. An override would also go stale.
- **Bumping a parent** (electron-reload or chokidar): a larger change for the same outcome.
- **Taking Snyk's suggested 4.0.4:** the parents require `^2`, so it would break resolution.

### D2: No release now
The fix ships when the next release is cut for another reason, as decided on 2026-11-30.

Alternative rejected:
- **Cutting a release for this alone:** the ReDoS needs attacker-controlled glob patterns, which this app never takes.

## Open Questions

- When is the next release, and does it wait on UDSSPLIT-1 (replacing adm-zip, which can't handle files over 2 GB)?
