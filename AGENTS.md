# AGENTS.md

This repository collects small, standalone learning demos under `kairos/`.

- For a new demo, create `kairos/<topic>/` directly. For JavaScript or
  TypeScript topics, default to TypeScript with pnpm: use Node.js and `tsx` for
  command-line demos, or Vite for browser demos. Use plain JavaScript or a
  different language when the topic itself calls for it. Add only the tools and
  dependencies needed to demonstrate the concept.
- Keep each demo's source, assets, configuration, and dependencies inside its
  own folder. Each demo must run from its own folder without relying on files
  elsewhere in the repository.
- Add a short README with prerequisites, install and run commands, and what to
  observe. Use pnpm for JavaScript package operations when a demo needs packages.
- Run the changed demo from its own folder and verify the behavior described in
  its README. Run its existing tests or type checks when available.
- Keep generated files and caches out of Git. Preserve unrelated user changes.
