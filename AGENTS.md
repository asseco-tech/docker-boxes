# Language
All documentation and code must be in English.

# Base image
Recommended base image: `docker.io/redhat/ubi9:9.8`

# File operations
File operations within a project:
- Use the `move` command or `git mv` to move files between directories, to ensure the file is moved when you commit
- After creating a new file, add it to the Git stage using the command: `git add`

# Local build
Local image build at WSL. 
Uses the `Ubuntu-22.04` distribution if available; otherwise, the default distribution.

# Image versioning
Raise `RELEASE_VERSION` in the image `Makefile` when a minor/patch version of a tool or of the base image changes,
unless the current tag has not been published yet (the tag is not yet on `master`), or the main version in the tag changes (it starts again from `1`).

# Release
Work on the `dev` branch (or `feature/*`); `master` receives changes only via a merge.

Requirement: the GitHub CLI `gh`, logged in with `gh auth login` (token scopes `repo` and `workflow`).
Check it with `gh auth status`; on Windows install it with `winget install --id GitHub.cli -e`.

1. Merge `dev` into `master` with a pull request `dev` -> `master`,
   titled with a short summary of the changes and described with a bullet list of them:
   `gh pr create --base master --head dev --title "<title>" --body "<description>"`, then `gh pr merge <number> --merge`.
2. Publish the images before creating the release: run the image workflows on `master`,
   only for the images changed since the previous release:
   `gh workflow run <image dir>-job.yaml --ref master -f PUSH_ENABLED=true`.
   Wait until the runs succeed (`gh run watch <run id> --exit-status`)
   and check that the new tags exist in the registry (`docker manifest inspect ghcr.io/asseco-tech/<image name>:<IMAGE_LATEST_TAG>`).
   Do not create the release if any of the runs fails.
3. Create a GitHub release on `master`:
   `gh release create <tag> --target master --title "<title>" --notes "<description>" --latest`
   - tag: `d-YYYY-MM-DD` (the release date), e.g. `d-2026-12-01`
   - title: `Release at YYYY-MM-DD`, e.g. `Release at 2026-12-01`
   - description:

```markdown
## What's Changed
* <pull request title> in https://github.com/asseco-tech/docker-boxes/pull/<number>

## Image changes:
### <image name>
* <change, e.g. new image, base image, tool version: old -> new, added/removed tool>

## New image tags:
* ghcr.io/asseco-tech/<image name>:<IMAGE_LATEST_TAG>

**Full Changelog**: https://github.com/asseco-tech/docker-boxes/compare/<previous release tag>...<release tag>
```

   - `What's Changed` lists the pull requests merged into `master` since the previous release
   - `Image changes` describes, for each image changed since the previous release, what changed in it
     (based on `git diff <previous release tag>..master -- <image dir>`), with old and new tool versions
   - `New image tags` lists only the images changed since the previous release, with the `IMAGE_LATEST_TAG` from their `Makefile`
