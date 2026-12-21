# Geometry study site: instructions for Claude

Live site: https://waylandmath.github.io/geometry/ (GitHub Pages from `main`, root).
Built from the shared engine at https://github.com/waylandmath/study-engine. Read that repo's
CLAUDE.md for the workflow, the problem type contract and the build/test commands.

- Course: Geometry, a combined College and Introductory Geometry course. Aim problems at the shared core
  and flag anything that looks like it belongs to only one level.
- Webmaster for now: Mr. Hopps (Mike), building it before handing it to the geometry teachers.
  Push only when the webmaster says so.
- No teacher names on the site yet (footer is "© Wayland High School").
- `course.json` holds the title, footer, units, weights (`pts`), groups and source documents.
- `index.html`, `katex/`, `fonts/` and `ENGINE_VERSION` are build output; don't edit them by hand.

## Course conventions (from the unit documents)
- Two answer formats, and each item says which it wants:
  simplified radical form (like 3 + 2√5; no perfect squares under a root, like terms combined,
  no roots in a denominator) or a decimal rounded to two places (like 7.47).
- Units are part of the answer on paper (cm, cm² for area).
- Special right triangles: 45-45-90 (legs x, x, hypotenuse x√2) and 30-60-90 (short leg x,
  long leg x√3, hypotenuse 2x). Figures mark equal sides with tick marks and right angles with a square.
- Students may use a scientific or graphing calculator and a note sheet on quizzes.
