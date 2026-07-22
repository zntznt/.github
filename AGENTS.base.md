# AGENTS.base.md

Base conventions shared across zntznt repos. Individual repos extend or
override this in their own CLAUDE.md / AGENTS.md files.

## Writing style

- **No em dashes (---), ever.** Not in user-facing copy, not in comments, not
  in commit messages, not in chat. This is absolute.
- **No en dashes or lone hyphens used as dash substitutes.** If a sentence
  needs a dash to work, rephrase it: split it, use a comma or colon, or
  write two sentences.
- **AP style for prose:** short declarative sentences, one idea per sentence,
  plain words.

## Code conventions

- **`ponytail:` comments** mark deliberate simplifications. Format:
  `// ponytail: what was skipped, and the upgrade path`
- **Prefer zero dependencies.** A few lines of vanilla JS/Python beat a
  library. Add a dependency only when it earns its place.
- **Client-first.** If it can run in the browser without a backend, it
  should.

## Git workflow

- Commit and push only when work is complete and verified.
- Before committing: run the repo's test command. A commit with failing
  tests is not acceptable.
- Branch off freshly-fetched `origin/main`, not stale local `main`.
- No agent attribution, session links, or AI-branded trailers in commits
  unless the repo's own CLAUDE.md requires them.

## Process

- Read the repo's CLAUDE.md before touching anything. It is your memory.
- For domain-specific work, follow the "read this before" instructions in
  the repo's CLAUDE.md table — those guidance docs exist for a reason.
- Verification artifacts (screenshots, temp scripts, Playwright installs)
  stay out of the repo. Produce them to verify, then delete before
  committing.
