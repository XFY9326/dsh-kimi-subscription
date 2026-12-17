# DSH 0.3.0-rc.3 compatibility candidate

The published host and adapter versions are pinned to the official `dsh-v0.3.0-rc.3` tag; pi-ai is pinned to 1.9.0 to share one SDK instance with the host adapter. The older frozen workspace remains unchanged while this candidate is being validated. The independent lockfile must be generated and reviewed before promoting this fixture into the regular workspace.

From the repository root, with Node 24.22.3+ (24.x) or 26.13.1+ and pnpm 10.32.1:

```sh
pnpm install --frozen-lockfile
pnpm --dir tests/hosts/dsh-0.3.0 install --ignore-workspace --no-frozen-lockfile
pnpm run test:dsh-0.3.0
pnpm run check
```

All regression tests use mock credentials and offline model transports; do not run a real subscription model call as part of this test. After success, review the generated lockfile, incorporate it in the regular workspace, and record the precise validation scope. GUI activation and real account login remain separate manual checks.
