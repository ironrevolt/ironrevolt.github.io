# Iron Revolt homepage

- Every change that gets pushed bumps the version label in `index.html` (`<p class="ver">vX.Y · …`) by 0.1: v1.1 → v1.2 → … → v1.9 → v1.10. Not semantic versioning, just one step per update. Bump it in the same commit as the change.
- Don't edit the `local copy` link after the version: `.github/workflows/pages.yml` swaps it for the published commit and fails if the text changes.
- Pushing to `main` publishes https://ironrevolt.net through that workflow.
