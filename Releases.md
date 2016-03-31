Amethyst adheres to the Semantic Versioning standard when publicly releasing new packages. For those unfamiliar with this strategy, see [this page](http://semver.org/). See the rule chart below for a summary of the rules.

> Since this project is only in its 0.X.Y series, the overall API cannot be considered stable. Every guideline listed below is followed, except that *major* breaking changes will increment the *minor* version number instead. Expect some breakage when upgrading from version to version.

## Guidelines

Change | Which crates? | Response | Actions to take
-------|---------------|----------|----------------
Non backwards-compatible change or removal (software targeting older version now misbehaves or no longer builds) | Any | Increment **major** version number for all crates, reset all minor/patch numbers to zero. New [codename][cn] is assigned. | Update the change logs and manifests for all crates. Freeze engine master branch. Update toolchain to target new API. Confirm each tool's integration tests pass. Push toolchain to Crates.io first, then the engine packages.
New feature that doesn't disrupt existing users | Engine | Increment **minor** version number for that specific crate and those that depend on it, reset their patch numbers to zero. | Update the change logs and manifests for that crate and those that depend on it. If needed, update toolchain to expose new features and increment its version accordingly. Confirm each tool's integration tests pass. Push toolchain to Crates.io first, then the engine packages.
New feature that doesn't disrupt existing users | Toolchain | Increment **minor** version number for the toolchain, reset its patch number to zero. | Update the change log and manifests for tools. Confirm each tool's integration tests pass. Push toolchain to Crates.io. Do not update the engine crates at all.
Bugfix that doesn't disrupt existing users | Engine | Increment **patch** version number for that specific crate and crates that depend on it. | Update the change logs and manifests for that crate and those that depend on it. Confirm each tool's integration tests pass. Push engine packages to Crates.io. Do not update the toolchain crates at all.
Bugfix that doesn't disrupt existing users | Toolchain | Increment **patch** version number for the toolchain. | Update the change log and manifests for tools. Confirm each tool's integration tests pass. Push toolchain to Crates.io. Do not update the engine crates at all.
Documentation, stylistic reformatting, new or improved tests, refactor that neither fixes a bug nor adds a feature, performance improvement | Any | Do nothing, this does not yet warrant a release. | Add to change log in preparation for next release.

[cn]: https://github.com/amethyst/amethyst/wiki/Codenames