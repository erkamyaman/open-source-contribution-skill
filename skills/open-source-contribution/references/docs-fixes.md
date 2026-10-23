# Docs fixes

Docs fixes are the easiest first contribution and the most welcome when they are correct.

## What to look for

- Broken links and anchors (check the target actually exists).
- Examples that do not run, or use removed APIs.
- Wrong names, wrong flags, wrong output.
- Missing steps that block a new user.

## How to verify

1. Reproduce the error on the rendered page, not only in the source.
2. Run the docs site locally if the project provides it, and check your fix there.
3. For links, open both the source and the target.
4. For code examples, run them.

## Style

- Read the project's docs style guide if there is one (for example `documentation-authoring.md`).
- Match the existing tone and heading style.
- Use present tense, active voice, and descriptive link text.
- Do not add a new docs page without asking in an issue first. Many projects treat new topics as features.
- Keep accessibility in mind: alt text on images, labels on controls in examples.

## Commit type

Usually `docs:`. Changes to the docs site's own code are usually a different type and scope, so check the project's rules.
