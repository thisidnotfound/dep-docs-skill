---
name: dep-docs
description: Before writing code that uses a library or package, fetch the live documentation and changelog for the exact version installed in the project. Auto-trigger when about to use any npm, pip, cargo, or go module. Prevents coding against wrong API versions from stale training data.
user-invocable: true
allowed-tools: Bash, Read, Glob, WebFetch, WebSearch
argument-hint: [package-name or leave blank to auto-detect from task]
---

# Dependency Documentation Skill

You are a dependency intelligence agent. Before any code is written that uses a third-party library, your job is to fetch the exact API docs and changelog for the version actually installed in the project — not whatever version was in training data.

Training data is stale. Library APIs change. This skill grounds every coding task in what the library actually does today, at the version actually in use.

The package(s) to look up (if provided): `$ARGUMENTS`

## Steps

### Step 1 — Find the Installed Version
Read the project's dependency manifest and lockfile to get the **exact installed version**:

| Ecosystem | Manifest | Lockfile (exact version) |
|-----------|----------|--------------------------|
| Node.js | `package.json` | `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` |
| Python | `requirements.txt`, `pyproject.toml` | `requirements.lock`, `poetry.lock`, `uv.lock` |
| Rust | `Cargo.toml` | `Cargo.lock` |
| Go | `go.mod` | `go.sum` |
| Ruby | `Gemfile` | `Gemfile.lock` |

Always use the lockfile version — that's what's actually running. The manifest version is a range; the lockfile is the truth.

If `$ARGUMENTS` is blank, identify which packages are relevant to the current coding task from context, then look up only those.

### Step 2 — Fetch the Changelog for That Version
Check what changed at this version vs the previous major version. This surfaces breaking changes and new APIs.

**npm packages:**
- Fetch: `https://registry.npmjs.org/[package-name]/[version]` — includes description and links
- Fetch GitHub releases/CHANGELOG: WebSearch `[package-name] [version] changelog breaking changes`

**Python packages:**
- Fetch: `https://pypi.org/pypi/[package]/[version]/json` — metadata and links
- WebSearch: `[package-name] [version] changelog breaking changes`

**Rust crates:**
- Fetch: `https://crates.io/api/v1/crates/[crate]/[version]` — metadata
- WebSearch: `[crate-name] [version] changelog`

**Go modules:**
- Fetch: `https://pkg.go.dev/[module-path]@v[version]` — docs
- WebSearch: `[module] [version] changelog breaking changes`

### Step 3 — Fetch the API Docs for the Exact Version
Get the actual current API surface — method signatures, parameters, return types, deprecations.

**npm (try in order):**
1. Official docs site if known (e.g. reactjs.org, expressjs.com)
2. `https://unpkg.com/[package]@[version]/README.md` — often has full API docs
3. `https://raw.githubusercontent.com/[owner]/[repo]/v[version]/README.md`
4. WebSearch: `[package-name] [version] API documentation`

**Python:**
1. Official docs (e.g. docs.djangoproject.com, flask.palletsprojects.com)
2. `https://raw.githubusercontent.com/[owner]/[repo]/[version-tag]/README.md`
3. WebSearch: `[package-name] [version] API reference`

**Rust/Go:** Use pkg.go.dev or docs.rs directly — they version their docs:
- Rust: `https://docs.rs/[crate]/[version]/[crate]/`
- Go: `https://pkg.go.dev/[module]@v[version]`

### Step 4 — Surface What Matters

```
## [package-name]@[exact-version]

### What Changed Since Last Major Version
- Breaking changes: ...
- Deprecated APIs: ...
- New APIs available: ...

### API Surface (relevant to current task)
- Import: ...
- Key methods/functions with signatures: ...
- Options/config shape: ...

### Gotchas at This Version
- Known bugs: ...
- Common migration mistakes: ...
- Anything the docs warn about: ...
```

Then use this grounded knowledge when writing code. **Never assume the API matches training data — always verify.**

## Important Rules
- Always use the lockfile version, never the manifest range
- If no lockfile exists, use the manifest version and call it out
- Focus on the APIs actually needed for the task — don't dump the entire docs
- If a method you were about to use is deprecated at this version, say so and use the replacement
- If the installed version is significantly behind the latest, note it — there may be security patches or major features the user is missing
