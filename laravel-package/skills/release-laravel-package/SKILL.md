---
name: release-laravel-package
description: Use when preparing a package release, release notes, version tags or release workflow changes. Never publishes without approval.
metadata:
  author: sunchayn
---

# Package Release

1. Review the changelog, the release tool config, the release workflow and the pending
   changes.
2. Run the full test suite before recommending a release.
3. Check that commits follow Conventional Commits, because the release tool reads them.
4. Check the supported version matrix before changing the release workflow.
5. Never tag, push, merge a release pull request or publish without explicit approval.

Do not edit `CHANGELOG.md` or version files by hand when a tool such as release-please
owns them. Release notes say what changed and what the user needs to do.
