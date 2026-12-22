# Multiply — Claude Code pointer

Purpose: ten visual ways to see multiplication, for a child (about 7 to 10) with an adult helper. The child starts with a picture, tries numbers, checks the answer and explores at their own pace.

Track: a small children's maths site, part of the shared house style (see the Roman Numerals and Mind Palace repos for the same kit).

- Design: `schematic.md` (visit flow, strategy, pages, settings, status log)
- Open ideas: `TODO.md` (each linked to its research file)
- Research: `research/README.md` (index of three research files)
- Q&A record: `convo/` (current: `convo v0.1.md`). Never compact an old convo; start a new version.
- Previous site: `Archive/V1/` (copy of the 1.0 and first 2.0 pages, kept as they were)
- AI notes: `lessons.md` in this repo

How to run: open `index.html` in a browser (tablet width). No build step, no server. Pages: `index.html` (start), `multiply2.html` (the ten views), `about.html` (sources). Shared settings drawer: `js/kit.js` and `css/kit.css` (copied from the shared kit; do not edit the copies here unless the kit itself is changed everywhere).

Rules:
- No student or child data is stored or uploaded. Notes from the settings drawer stay on the device (localStorage).
- Anything that is a teaching model rather than a fact is labelled as such in the UI or docs (for example, the sticks method and the ordering of views are teaching choices).
- Child-facing text uses short sentences and plain words.
- Keep the maths correct; every view must show the same product for the same numbers.
- Put no personal names or emails in files or outside requests.
