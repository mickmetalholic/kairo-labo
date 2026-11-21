# async-pool

Explore how a promise pool limits concurrent tasks while preserving input
order in the results.

## Run

With Node.js 24 and pnpm 10, run these commands from this directory.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

The assertions cover result order, the concurrency limit, task rejection, and
empty input. A successful run prints `All async pool cases passed.`
`src/index.ts` selects the recursive implementation and shows the imports
for the worker and race implementations.

Run `pnpm typecheck` to check the TypeScript.
