# Releasing a new version of Smapp

## Instruction

1. Start a new branch from the develop branch, name it the next version with the prefix `release-` (E.G. `release-0.21.0`)
2. Bump a version in package.json (`"0.21.0"`)
3. Set a desired go-sm version in `node/use-version`. This version should be already released and available on GCS.
   CI will download the specified version.
4. Push the branch and open PR with title `"Release v0.21.0"`
5. When all checks are green and PR builds are ready — check them out and ensure that it seems working fine.
6. Push the tag with corresponding version and prefix `v` (E.G. `v0.21.0`) - it will start building the release artifacts and prepare a release draft with links to the artifacts.
7. Ensure that artifacts are accessible on GCS and work well.
8. Merge the PR
9. Prepare release notes (see below) and publish the release.
10. Make an announce
11. ❗️ To allow users to auto-upgrade for the newer version update [the discovery service](https://discover.spacemesh.io/networks.json). Point `latestSmappRelease` on the new version, aka `"0.21.0"`

## Release notes

Here is an example of good release notes: [v0.2.2](https://github.com/spacemeshos/smapp/releases/tag/v0.2.2)

And here are some rules and tips:
1. The list of links to artifacts should be listed on the top of release notes.
2. After it there might be a reasonable screenshot, which illustrates some changes.
3. All changes should be listed within the "What's Changed" section.
4. All the changes should be grouped by groups: "Features", "Bug fixes", "Chore", etc.
5. All listed changes should have a link to PR(s) and the author.
6. If some of the changes are breaking, then place them on top of the list and mark them with the "❗️BREAKING CHANGES❗️" prefix
7. In case there were some pre-release builds between releases, then include a list of PRs from pre-release between as a separate list.
