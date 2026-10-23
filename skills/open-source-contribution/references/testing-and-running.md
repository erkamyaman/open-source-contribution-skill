# Testing and running

Use the commands found in discover-project.md. This file covers habits that apply to every stack.

## Order of checks

1. Install dependencies with the pinned package manager and runtime version.
2. Build, if the project needs a build before tests.
3. Run the narrow test for the area you changed first, for fast feedback.
4. Run the project's formatter and linter, exactly as CI does.
5. Run the wider suite if the change touches shared code, or when the contributing guide asks for the full suite.
6. Re-run after every review change.

## Writing tests

- Match the style of nearby tests, unless AGENTS.md or the contributing guide asks for a newer style.
- Use descriptive test names that read as sentences.
- Test the behavior that was broken, and fail first to prove the test catches it.
- Do not weaken or delete existing tests to make yours pass.

## When tests fail

- Check whether the failure exists on a clean default branch. If it does, it is not yours: mention it in the PR instead of fixing it.
- Look for required environment: runtime version, cache, build step, flags. Clean caches before concluding something is broken.
- Report failing output honestly in the PR or to the user. Never claim tests passed when they did not.

## Local run of the app or docs

Run the dev server, open the page, and look at the change yourself. Take the before and after screenshot from the same page and viewport.
