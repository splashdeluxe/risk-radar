# Contributing

Risk Radar is deliberately small: the whole app is `index.html`.
There is no build step, no dependency to install, and nothing to
compile. You edit the one file and open it in a browser.

## The rules that keep it small

- **One file.** A change that needs a second file or a build step is
  a design discussion first, not a pull request.
- **No network calls.** The app runs entirely in the browser, on the
  data in the page. A change that phones home breaks the core
  promise in the README ("nothing you type leaves the page").
- **Demo data stays demo.** The built-in data set is what a first
  visitor clicks through. Keep it realistic, keep it fictional.
- **State lives in the page.** No storage, no persistence: a reload
  resets to the demo set, on purpose.

## Checking a change

1. Open `index.html` in a browser.
2. Click through all four views (Overview, Register, Review queue,
   Detection rules).
3. In the Review queue, accept and dismiss a flag and check the
   decision lands in the audit trail.
4. Say in the pull request what you clicked and what you saw.
