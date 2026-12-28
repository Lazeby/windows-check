# windows-check

**Builds and tests [Lazeby](https://codeberg.org/Lazeby/lazeby) on Windows.**

Lazeby's code, issues and releases are on Codeberg. This repository holds only
[the recipe](.github/workflows/check.yml): it fetches a branch from there and runs it on GitHub's Windows machines.
Nothing here is a release.

## Quick start

```sh
gh workflow run check.yml -R Lazeby/windows-check -f ref=windows
```

`-f installer=true` also attaches the installer to the run, where anyone signed in to GitHub can download it.
