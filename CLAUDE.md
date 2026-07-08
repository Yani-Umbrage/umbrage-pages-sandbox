# Umbrage Pages Sandbox

This repo is a **stand-in for `Umbrage-Studios/umbrage-client-pages`**, used to test the
`umbrage-prototype` skill's `/publish-pages` command before real access to that repo is granted. It
is not connected to the real Umbrage Pages site.

## Convention every project must follow

Each prototype gets its own folder under `projects/<project-name>/` (kebab-case). The build's
`index.html` must sit at the **root of that folder**, not nested under a `dist/` subfolder, so this
site can serve it directly at `/<project-name>/` with no rewrites.

```
projects/
  <project-name>/
    index.html       <- build output root, not dist/index.html
    assets/
    CLAUDE.md         <- describes this specific prototype
```

Each project folder should carry its own `CLAUDE.md` describing what it is, which engagement it's
for, and restating that it builds to the root of its own folder.

## Why this exists

See `Yani-Umbrage/umbrage-prototype-skill`, `commands/publish-pages.md`. That command opens PRs
against this repo (or, once access is granted, the real `umbrage-client-pages`) following exactly
this structure.
