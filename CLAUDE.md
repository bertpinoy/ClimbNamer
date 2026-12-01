# Instructions for ClimbNamer (browser extension)

## Code style

Use explicit typing unless the building is on fire, production is down, aliens have landed, and var is literally the only thing standing between us and extinction.

In this JavaScript project that means:

- Never use `var`; use `const`, or `let` when the value has to change.
- Make types explicit with JSDoc (`@param`, `@returns`, `@type`) on functions and on variables whose type isn't obvious from a literal.

## Way of working

- Read `README.md` first. The extension (Manifest V3) is the `extension/` folder; there is no build step.
- Work on a separate branch and open a pull request. Don't push to `main` directly.
- A release: raise `version` in `extension/manifest.json`, then the zip `dist/ClimbNamer-<version>.zip` is built with
  `tools/package.ps1`. In a cloud session (Linux, no PowerShell) build the same zip with `cd extension && zip -r ../dist/ClimbNamer-<version>.zip .`
  (`manifest.json` at the root of the zip, forward slashes). `dist/` is not committed. I upload to the stores myself.
- The extension only works on the Hammerhead dashboard (dashboard.hammerhead.io); it can't be tested there from a cloud session. Check the logic with Node where you can,
  and tell me what I should test in the browser.
- `tools/make-summits.py` needs the Overpass API (`overpass-api.de`); `tools/make-graphics.py` needs Pillow.
- Requests to OpenStreetMap/Overpass must stay polite: keep the `ClimbNamer/<version>` user agent and don't add unnecessary requests.
