# ActionDelta

ActionDelta is an open-source GitHub Action that reviews pull requests changing `.github/workflows/` and reports security risks newly introduced by the diff.

It focuses on a small set of high-signal workflow changes and complements, rather than replaces, broader security scanners.

- [Project repository and usage](https://github.com/ActionDelta/ActionDelta)
- [GitHub Marketplace](https://github.com/marketplace/actions/actiondelta)
- [Live demo](https://github.com/ActionDelta/actiondelta-demo/pull/2)
- [Open issues and contribution opportunities](https://github.com/ActionDelta/ActionDelta/issues)

**Read-only by design:** ActionDelta uses GitHub's API to read workflow files; it does not execute pull request code or modify pull requests.
