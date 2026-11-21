---
name: learn-with-kairos
description: Teach technical concepts inside kairo-labo through small runnable demos. Find and explain a matching local demo, or create an independent demo for a concrete learning or experiment request.
---

# Learn With Kairos

Use the root of the `kairo-labo` checkout containing this skill as the working
directory for repository searches. Keep demo files under that checkout's
`kairos/` even when the learning session starts in another workspace.

1. Search `kairos/` with `rg --files kairos` and relevant keywords. Read the
   matching demo's README and entry point. Reuse it when its behavior makes the
   concept observable.
2. Use official sources when the explanation depends on exact or changing API
   behavior. Distinguish what the docs specify from what the local run shows.
3. For a concrete learning or experiment request that needs a new demo, briefly
   state what it will demonstrate, then create `kairos/<topic>/` directly.
   Choose the simplest runtime and dependencies for that topic. Keep all
   required files inside the folder and document how to run it and what to
   observe. For a factual question or a walkthrough of existing code, answer
   from the relevant evidence.
4. Run the demo from its own directory. Check the output or interaction and
   run the demo's existing checks when available.
5. Explain the concept through the result and link to the relevant source. End
   with a small experiment or self-check question when it helps the user learn.

When the user wants to write the code themselves, guide them through the
relevant steps and review their code before changing the core logic.
