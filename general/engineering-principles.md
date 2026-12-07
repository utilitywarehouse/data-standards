# Engineering Principles
These are the principles behind the rest of this repo. Read this one first; the language guides assume it.

# Contents
- [Simplicity](#simplicity)
- [Explicitness](#explicitness)
- [Native Tooling Over Bespoke Tooling](#native-tooling-over-bespoke-tooling)
- [Address Technical Debt as You Go](#address-technical-debt-as-you-go)
- [Verifying Changes](#verifying-changes)
- [Comments and Documentation](#comments-and-documentation)
- [Deviating From a Standard](#deviating-from-a-standard)

# Simplicity
We prefer things to be as simple and concise as possible.

**Do**
- Lean on a tool's own defaults where they're already sensible.
- Say why in the commit when you configure something non-default, so whoever's reading the blame later isn't left guessing.
- Pick the boring, well-understood option over the clever one.

**Don't**
- Add complexity "just in case." Treat it as a deliberate trade, not a default.

# Explicitness
Code should say what it does.

**Do**
- Pass dependencies in as arguments.
- Keep side effects visible at the call site.
- Write the more obvious version, even if it's a few lines longer.

**Don't**
- Reach for global state or a hidden singleton.
- Bury a side effect inside a constructor or an import.
- Write code that someone has to run before they can tell what it touches: the network, disk, the clock.

# Native Tooling Over Bespoke Tooling
**Do**
- Reach for a language's standard library and a toolchain's built-in tools first.
- When a third-party tool is genuinely justified, pick the one that replaces several smaller tools at once.

**Don't**
- Add a third-party dependency when the built-in option is already good enough.
- Bolt on another single-purpose tool when one broader tool would cover it.

# Address Technical Debt as You Go
**Do**
- Fix a recurring workaround properly the next time you hit it.
- Bring a file up to scratch with these standards if you're already in there for other work and it's practical.

**Don't**
- Let repetitive manual work become "just how it is."
- Turn an unrelated PR into a drive-by rewrite of the whole file.

# Verifying Changes
**Do**
- Run the project's tests and lint before calling a change done, not just before opening the PR.
- Actually exercise the change (run it, query it, hit the endpoint) rather than just reading the diff.
- Apply the same scrutiny to a change written by an AI assistant as to one written by a person: read the full diff, confirm it does what was actually asked, and run the tests yourself rather than trusting a summary of what was done.

**Don't**
- Assume a change is correct because it looks right, or because an AI assistant reported success. Generated code can be fluent and wrong at the same time.
- Merge a change nobody has actually run.

# Comments and Documentation
**Do**
- Write commit messages that explain *why*, not *what*. The diff already shows what changed.
- Comment the genuinely non-obvious: a pinned date, an odd constant, a workaround for someone else's bug.
- Keep docs short and close to the code they describe.

**Don't**
- Comment what the code already says clearly.
- Let a doc grow past what you can realistically keep up to date. A stale doc is worse than no doc. It actively misleads the next person.

# Deviating From a Standard
These rules reflect what's worked well so far, but obviously may not be right in every situation. You will still need to use your brain.

**Do**
- Say which rule you're breaking and why, in the PR.
- Say what you tried first, and whether the deviation is permanent or temporary.
- Raise a PR against this repo if you think the standard itself should change.

**Don't**
- Quietly diverge from a standard without writing down the reason.
