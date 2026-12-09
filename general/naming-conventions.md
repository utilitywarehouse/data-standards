# Naming Conventions
Naming rules that apply no matter what language you're working in. Casing and idiom specific to one language live in that language's own guide. This is the shared baseline underneath them.

# Contents
- [Global Rules](#global-rules)
- [Casing at a Glance](#casing-at-a-glance)
- [Abbreviations](#abbreviations)
- [Booleans](#booleans)
- [Dates and Times](#dates-and-times)
- [Identifiers](#identifiers)
- [One Spelling Per Concept](#one-spelling-per-concept)

# Global Rules
**Do**
- Name things so they make sense to someone who's never seen the system before: `customer_id`, not `custId`; `calculate_tenure_years`, not `calcTen`.
- Drop redundant context: a field on `Customer` doesn't need to be called `customerName`.

**Don't**
- Use vague names like `data`, `info`, `value`, `flag`, `misc`, `helper`. They tell a reader nothing; they'll end up reading the implementation to find out what you could have just told them.

# Casing at a Glance
Each language's own guide is the real authority here. This is just so you're not holding five conventions in your head at once when you switch between them.

- **Python:** `snake_case` for modules, functions, and variables; `PascalCase` for classes; `UPPER_SNAKE_CASE` for module-level constants.
- **Go:** `camelCase` for unexported identifiers, `PascalCase` for exported ones; package names are short, lowercase, no punctuation.
- **SQL:** `snake_case` for every identifier (tables, columns, aliases); keywords, functions, and literals are uppercased.
- **Files and directories:** `kebab-case`, except where a language's own ecosystem expects otherwise (Python packages are `snake_case` because they double as import paths).
- **Branches and tickets:** see [git-and-collaboration.md](git-and-collaboration.md).

# Abbreviations
**Do**
- Use an acronym the whole domain already recognises and uses consistently.
- Abbreviate a short-lived local variable or loop index where the scope is a couple of lines and the meaning is obvious (`i` in a tight `for` loop).

**Don't**
- Abbreviate a public function, a table or column name, or a service name just to save a few keystrokes. These get read far more than they get typed.
- Invent a one-off abbreviation per file.

# Booleans
**Do**
- Name booleans so they read as a question with a positive answer: `is_active`, `has_subscription`, `can_retry`.

**Don't**
- Write double negatives like `if not is_not_active`.

# Dates and Times
**Do**
- Suffix a calendar date (no time component) with `_date`: `signup_date`.
- Suffix a point in time with `_at`, UTC unless stated otherwise: `created_at`, `updated_at`.

# Identifiers
**Do**
- Prefix an identifier with its entity once it can leave the context that makes it unambiguous: `customer_id`, not `id`.

**Don't**
- Call something just `id` anywhere it might get joined, serialised, or passed elsewhere. (Inside a struct where the parent already supplies the context, like `customer.id` on a `Customer`, the short form is fine.)

# One Spelling Per Concept
**Do**
- Pick one name for a concept and use it everywhere that concept shows up.
- Rename the old usage if you're tempted to invent a new name for something that already has one, rather than adding a synonym.

**Don't**
- Let `signup_date` show up in one table and `sign_up_date` in another. Treat it like a typo: it looks like two different things to anyone searching for either one.
