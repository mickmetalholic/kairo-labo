---
name: learn-with-kairos
description: Find, create, and run small standalone demos in kairo-labo when a learning task needs executable examples.
---

# Kairos Demos

Use the root of the `kairo-labo` checkout containing this skill as the working
directory for repository searches. Keep demo files under that checkout's
`kairos/` even when the learning session starts in another workspace.

1. Search `kairos/` with `rg --files kairos` and relevant keywords. Read the
   matching README and entry point; reuse an existing demo when it shows the
   requested behavior.
2. If a new demo is needed, create `kairos/<topic>/` directly. Choose the
   stack using the repository's `AGENTS.md` defaults. Keep it self-contained
   and add a short README with prerequisites, install and run commands, and
   what to observe.
3. Run the demo from its own folder, verify the observed behavior, and run its
   existing tests or type checks when available. Check official sources when
   exact or changing API behavior matters.
4. Report the demo path, run command, observed result, and relevant source
   files. The calling learning workflow handles explanation, questions, and
   learning notes.

When the user wants to write the code themselves, guide them through the
relevant steps and review their code before changing the core logic.
