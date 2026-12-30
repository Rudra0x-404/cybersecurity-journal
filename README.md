# cybersecurity-journal

My cybersecurity learning journal, notes, and scripts.

## Purpose

A personal record of what I'm learning in cybersecurity — concepts I've studied, tools I've tried, small scripts I've written, and reflections on bugs and fixes. It's meant to track progress over time and to show how I approach a new security topic from first principles.

## How to run

There is no application to run. Browse the markdown notes and any `.py` scripts directly. To run a script:

```bash
python3 script_name.py
```

Each script's README or header comments describe what it does and any dependencies.

## Example output

Example (from a notes file):

```
[2026-12-30] Port scanning basics
- Learned: socket.connect_ex() returns 0 when a port is open.
- Practiced: running prototype 1 against 127.0.0.1 only.
- Next: add banner grabbing and CVE hint matching.
```

Actual output depends on the individual note or script.

## Limitations

- These are personal learning notes, not a polished product or a security tool.
- Scripts are small one-offs; they are not maintained as production code.
- No automated tests or CI.
- Notes reflect my understanding at the time written and may be simplified or later corrected.

## AI & workflow transparency

AI was used to clarify concepts, suggest script structure, and debug errors. Every note and script was reviewed by me and I can explain what each one does. Nothing here was copied blindly — AI helped me learn, not substitute for understanding.
