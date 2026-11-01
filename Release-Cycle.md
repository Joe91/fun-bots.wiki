## 📎 Versioning
We follow [Semantic versioning](https://semver.org/) for releases.


## 🧭 Release cycles
For fun-bots we have 3 different release cycles. Each one is a tag in the repository and is published on [VUMM](https://github.com/BF3RM/vumm-cli) with its own VUMM tag:

| Type | Git tag | VUMM tag | Branch |
|---	|---	|---	|---	|
| Stable release | `VMAJ.MIN.PATCH-release` (e.g. `V3.0.0-Release`) | `latest` | `master` |
| Release candidate | `VMAJ.MIN.PATCH-RC𝑥` (e.g. `V3.6.0-RC2`) | `beta` | `master` |
| Development build | `vMAJ.MIN.PATCH-dev𝑥` (e.g. `v3.6.0-dev7`) | `dev` | `dev` |

`𝑥` is the incremental number of the release candidate or development build. Release candidates and releases also get a release page on GitHub with the [changelog](https://github.com/Joe91/fun-bots/blob/master/.github/CHANGELOG.md).

### 🚀 Stable releases
A release becomes stable once the latest release candidate has passed all verifications and tests and no game-breaking bugs or issues were reported or found.

### 🐛 Release candidates
Release candidates have all features designed, coded and tested, but before releasing a full release we want to allow the community to test it before releasing it fully for production. A release candidate becomes a full release once the fun-bots maintainers agree that no entirely new source code or features will be added to the release. There could still be source code changes to fix defects, changes to documentation and data files, and peripheral code for test cases or utilities.

### 🔧 Development builds
Occasionally, we release new features, fix bugs and issues or make any other change to the project. These will become development builds which have not been fully tested.

Do not run development builds on production, but please help us by testing development builds and [reporting issues](https://github.com/Joe91/fun-bots/issues/new/choose) so we can fix them before they become a release candidate!
