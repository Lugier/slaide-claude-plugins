---
description: Find a Slaide slide deck and revise a single slide cleanly while leaving the rest unchanged.
argument-hint: "[deck name] | [slide and change]"
---

Find the existing Slaide presentation matching `$ARGUMENTS` via `search_documents`, read it with `get_document`, and update only the requested slide or figure via `update_document` (`scope` + `expected_version`).
