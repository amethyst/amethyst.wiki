> This page is based on the relevant section in [CONTRIBUTING.md][co].

[co]: https://github.com/ebkalderon/amethyst/blob/master/CONTRIBUTING.md#pull-requests

## Contributors

1. Fork the repository to your personal account and `git clone` it to your local machine.
2. Switch to the appropriate branch:
   1. If you plan to fix a bug in a particular release, switch to the appropriate **release-X.Y** branch.
   2. Otherwise, switch to the **develop** branch.
3. Commence hacking!
4. Once you've committed your changes, submit a pull request.

## Maintainers

1. If all looks good, accept the pull request. If it closes an issue, please append to the commit message `close #__, #__`.
2. Upon accepting the pull request, decide [whether it warrants a new release][re].
3. If it does, prepare for a new release.
   1. If the pull request was against **develop**:
      1. Create a new **release-X.Y** branch.
      2. Update the respective `CHANGELOG.md` and version numbers of the crates.
      3. Update the Crates.io shield in the `README.md` to the newest version number.
   2. If the pull request was against a **release-X.Y** branch:
      1. Switch to the appropriate branch.
      2. Update the respective `CHANGELOG.md` and version numbers of the crates.
      3. Update the Crates.io shield in the `README.md` to the newest version number.
      4. Merge the bugfix(es) back into **develop**.
4. Merge the branch into **master**.
5. Tag the new release.
   1. Go to `https://github.com/amethyst/${REPO}/releases` and click "Draft a new release".
   2. Select the appropriate **release-X.Y** branch.
   3. For the tag name, enter the updated version number prefixed with "v" (e.g. `v0.1`, `v1.2`).
   4. For the release title, enter `Release X.Y.Z` (e.g. `Release 0.1` or `Release 1.2`).
   5. Paste into the description the Markdown you added to the `CHANGELOG.md`.
   6. Submit.
6. Switch to the **master** branch and publish the changed crates to Crates.io. Priority, from first to last:
   1. `amethyst_tools`
   2. `amethyst_ecs`, `amethyst_renderer`
   3. `amethyst`

[re]: https://github.com/amethyst/amethyst/wiki/Releases