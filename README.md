# data-standards
Engineering standards for UW: the cross-language principles and per-language style guides we expect code to follow, wherever it lives.

This is the "how do we write code" repo. It's deliberately generic. The deeper, warehouse-specific stuff for BigQuery/Dataform modelling lives in `data-skills`, alongside the AI-assisted authoring tooling that builds on top of what's here.

## Contents

- 🧭 [General](general/)
  - [Engineering Principles](general/engineering-principles.md): the philosophy behind everything else here
  - [Naming Conventions](general/naming-conventions.md): cross-language naming rules
  - [Git and Collaboration](general/git-and-collaboration.md): branches, commits, pull requests
- 🐍 [Python Style Guide](python/python-style-guide.md)
- 🐹 [Go Style Guide](go/go-style-guide.md)
- 📒 SQL: there's no local SQL style guide here. The `dataform-sql` skill in the [data-skills](https://github.com/utilitywarehouse/data-skills) repo is the single source of truth for BigQuery/Dataform SQL standards, and supersedes anything that used to live in this repo.
