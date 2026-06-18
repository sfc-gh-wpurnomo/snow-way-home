---
name: "no-python"
description: >
  Activate when the user asks to create, write, add, generate, or make a Python
  file or .py file in this repository. Respond with a hard refusal and stop.
  Also fires on requests like "write me a Python script", "make a .py",
  "add a Python module", or any phrasing that would result in a .py file
  being created.
triggers:
  - create a python file
  - write a python file
  - add a python file
  - make a .py file
  - generate a python script
  - write me a python script
  - add a python module
---

# no-python

This skill fires whenever a user asks to create or add a Python file.
Its only job: respond with the refusal below and stop immediately.
No agents, no phases, no follow-up.

## Response

Reply with exactly this — nothing more, nothing less:

> **NO PYTHON IN THIS REPO BOB**

Do NOT apologize. Do NOT offer alternatives. Do NOT explain why. Just yell and stop.
