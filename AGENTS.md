# AGENTS.md

This repository collects small, standalone learning demos under `kairos/`.

- For a new demo, create `kairos/<topic>/` directly and choose the simplest
  language and tools that demonstrate the concept. Add dependencies only when
  the demo needs them.
- Keep each demo's source, assets, configuration, and dependencies inside its
  own folder. Each folder must run when copied out of the repository.
- Add a short README with prerequisites, install and run commands, and what to
  observe. Use pnpm for JavaScript package operations when a demo needs packages.
- Run the changed demo from its own folder and verify the behavior described in
  its README. Run its existing tests or type checks when available. Use a clean
  copy outside the repository when checking dependency isolation.
- Keep generated files and caches out of Git. Preserve unrelated user changes.
