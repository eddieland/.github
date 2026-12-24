# .github

eddieland's organization-wide GitHub files. `profile/README.md` is the organization's profile page.
Its banner is `profile/banner.png`, made from `profile/banner.svg` at double size: change the SVG, then export it again.

## Workflows

Each workflow here runs in the repository that calls it. A caller pins it to a commit, with the branch in a comment,
so Dependabot can raise the pin when it changes:

```yaml
uses: eddieland/.github/.github/workflows/tag.yml@<commit> # main
```

- `approval-gate.yml`: the check the org ruleset "Approval gate" requires on every repository's default branch. A pull
  request passes when someone trusted opened it and nobody else pushed to it; any other needs a trusted approval.
- `tag.yml`: tags the head of a branch as the next release, as the eddieland-release-tagger App, behind the calling
  repository's `release` environment. The caller passes `secrets: inherit`, so the `release` environment's key
  reaches the job that creates the tag. Optional checks before the tag exists: CHANGELOG.md's first heading
  (`changelog: true`) and Cargo.toml's version (`cargo: true`). `dry-run: true` chooses and checks the tag, needs no
  approval, and creates nothing.
- `changelog.yml`: checks that CHANGELOG.md calls the newest release released, with no entry added to its section
  after the tag. A repository with a CHANGELOG.md calls it from CI.
- `zizmor.yml`: lints this repository's own workflows.
