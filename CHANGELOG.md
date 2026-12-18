# Changelog

All notable changes to `@stackline/loading-core` are documented here.

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `vite` 8.4.4 (CVE-2026-140097).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 1).

## 1.0.5 - 2026-11-04

- Refresh the build and browser-test dependencies to address known security advisories.
- Run CI and provenance publishing on patched Node.js releases.

## [1.0.2] - 2026-09-28

- Organize the README with package links and the Stackline Reddit community.
- Refine npm discovery keywords and publish verified artifacts through GitHub Actions.

- Added a package-specific security policy, confidential reporting path, and
  shipped security guidance.

## [1.0.1] - 2026-08-19

- Updated Vite to 8.2.1, Vitest to 4.1.11, jsdom to 29.1.1, and esbuild to 0.28.2.
- Removed the vulnerable legacy development dependency paths reported for the 1.0.0 toolchain.
- Declared esbuild directly for the browser-download build instead of relying on a transitive dependency.
- Corrected ESM and CommonJS declaration routing.
- Kept public declarations parseable by TypeScript 3.9 while retaining TypeScript 5.9 for builds.
- Preserved the runtime API, all 35 loader variants, and the zero-runtime-dependency package model.
- Added reproducible GitHub Actions packaging with a SHA-512 checksum.
- Made the AI documentation guides durable Vite public assets.

## [1.0.0] - 2026-05-22

- Published the stable Stackline loading runtime and vanilla documentation baseline.

[1.0.1]: https://github.com/alexandroit/loading/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/alexandroit/loading/releases/tag/v1.0.0
