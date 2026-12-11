## 1. Change

- [x] 1.1 `npm update picomatch --package-lock-only --ignore-scripts` in node:22. All 4 occurrences go to 2.3.2, and `package.json` is unchanged.
- [x] 1.2 Initialize OpenSpec and fill in `openspec/config.yaml`.

## 2. Verify

- [x] 2.1 The PR checks `security/snyk`, `license/snyk` and `code/snyk` pass.
- [x] 2.2 `npm ci && npm test` passes: 75 passing on both main and this branch (node:22).

## Manual test

Before the next release, not for this merge:
1. Build with `npm run make`.
2. Split a known large UDS file, and a ZIP input, with the new build and with the previous release.
3. Diff the outputs, and check each output's HEADER/TRAILER counts and totals against the source.
4. Confirm the dev-mode reload (electron-reload / chokidar) still works with `npm start`, then edit a file under `src/`.
