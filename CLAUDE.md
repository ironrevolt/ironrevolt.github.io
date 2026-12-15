# Iron Revolt homepage

- Every update to the site bumps the version label in `index.html` (`<p class="ver">vX.Y · …`) by 0.1: v1.1 → v1.2 → … → v1.9 → v1.10. Not semantic versioning, just one step per update. Bump it in the same commit as the change and start the commit message with it, like `v1.2: Add …`. Changes that don't touch the site, such as this file, don't need a bump.
- Don't edit the `local copy` link after the version: `.github/workflows/pages.yml` swaps it for the published commit and fails if the text changes.
- Pushing to `main` publishes https://ironrevolt.net through that workflow.
