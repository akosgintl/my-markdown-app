Check work: `pnpm build:desktop` (builds packages, runs tsc and the electron-vite build). For quick iteration use `pnpm check` and desktop tsc.

Build first: the test suites and `pnpm check:react-compiler` import workspace packages (`@marky/*`) from their built dist, so build (`pnpm build:desktop`, or build the packages you touched) before running them. On a fresh checkout they fail with missing-module errors until you build.

After React changes, run `pnpm check:react-compiler`; it fails on components the compiler skips.
