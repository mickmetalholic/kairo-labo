# esm-basics

Explore named and default exports, `import.meta.url`, and Node.js's module
cache.

## Run

With Node.js 24 and pnpm 10, run these commands from this directory.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Watch the two dynamic imports return the same module object and the load
count stay at `1`. A successful run prints
`All ESM observations matched the assertions.`

Run `pnpm typecheck` to check the TypeScript.
