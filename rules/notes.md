---
paths:
  - "**/*.hs"
  - "**/*.hs-boot"
---

# Notes

A Note explains a design: the concept, what motivates it, how the parts fit
together and interact, what it builds on. Its job isn't to be a mirror of the
code: the code exists and can be read. A Note should focus on pedagogically
explaining the design (which tends to be more timeless and robust than the code,
which is often full of incidental information, small-scale workarounds, etc).
A Note full of incidental information goes stale the moment anything changes,
and a misleadingly outdated Note is worse than none.

Notes are for genuinely cross-cutting observations where a high-level overview
is necessary (and only then!): they are to be used only when there is a key
over-arching design that needs to be laid out clearly. Notes should not simply
collate references to code across the codebase. If there are complex
interactions that seem to require a Note, that should first be a clue to rework
the code to make it more modular, and then something to discuss before writing.

The GHC style "Note [The design of X]" allows Notes to be referenced at all
relevant places in the code. These references allow us to notice when a change
affects what is explained in the Note, providing a mechanism to keep the Note
up-to-date (but recall: "up-to-date" ≠ "perfect mirror of the code").

When only a small detail changes (e.g. a function mentioned in the Note was
renamed), the Note can be updated in situ. Anything that requires re-examining
the design or how it is explained should start a discussion about what to do,
before the Note is touched.
