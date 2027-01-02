# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

For a full diff see [`1.18.0...main`][1.18.0...main].

## [`1.18.0`][1.18.0]

For a full diff see [`1.17.1...1.18.0`][1.17.1...1.18.0].

### Added

- Added a `body` input to `github/release/create` to allow creating releases with a body instead of generated release notes ([#358]), by [@localheinz]

## [`1.17.1`][1.17.1]

For a full diff see [`1.17.0...1.17.1`][1.17.0...1.17.1].

### Fixed

- Adjusted `github/release/create` to pass the `draft` and `prerelease` inputs to the script through environment variables instead of expanding them into it ([#334]), by [@localheinz]

## [`1.17.0`][1.17.0]

For a full diff see [`1.16.0...1.17.0`][1.16.0...1.17.0].

### Added

- Added composite action `sentry/release/create` for creating a release on [sentry.io](https://sentry.io) with [`sentry-cli`](https://github.com/getsentry/sentry-cli) ([#327]), by [@localheinz]
- Added composite action `sentry/cli/install` for installing [`sentry-cli`](https://github.com/getsentry/sentry-cli) ([#329]), by [@localheinz]

### Changed

- Moved the usage example, inputs, outputs, and side effects of each composite action from `README.md` into a `README.md` next to its `action.yaml` ([#328]), by [@localheinz]

## [`1.16.0`][1.16.0]

For a full diff see [`1.15.0...1.16.0`][1.15.0...1.16.0].

### Changed

- Adjusted `phive/install` to fail with an error message when `phive` cannot be run ([#324]), by [@localheinz]
- Adjusted `composer/install` and `phive/install` to show the versions of `composer` and `phive` before installing dependencies ([#325]), by [@localheinz]
- Adjusted `composer/install` to show the version of `composer` in a separate step ([#326]), by [@localheinz]

## [`1.15.0`][1.15.0]

For a full diff see [`1.14.0...1.15.0`][1.14.0...1.15.0].

### Added

- Added `oh-dear-stop-maintenance-after-seconds` input to `oh-dear/maintenance-period/start` to allow configuring after how many seconds Oh Dear stops the maintenance period ([#322]), by [@localheinz]

## [`1.14.0`][1.14.0]

For a full diff see [`1.13.4...1.14.0`][1.13.4...1.14.0].

### Added

- Added `github/pull-request/enable-auto-merge` to allow enabling auto-merge for a pull request ([#312]), by [@localheinz]

## [`1.13.4`][1.13.4]

For a full diff see [`1.13.3...1.13.4`][1.13.3...1.13.4].

### Changed

- Adjusted `composer/determine-root-version` to re-use a local variable ([#294]), by [@staabm]

### Fixed

- Adjusted `composer/determine-root-version` to emit a warning instead of failing when a branch alias has not been defined ([#293]), by [@localheinz]
- Adjusted `composer/determine-root-version` to fail when `composer.json` does not contain a valid JSON object ([#295]), by [@localheinz]

## [`1.13.3`][1.13.3]

For a full diff see [`1.13.2...1.13.3`][1.13.2...1.13.3].

### Fixed

- Adjusted `composer/determine-root-version`, `composer/install`, `oh-dear/check/request-run`, `oh-dear/maintenance-period/start`, and `oh-dear/maintenance-period/stop` to use the `GITHUB_ACTION_PATH` environment variable instead of the `github.action_path` context, which resolves to a path on the runner host rather than in the container when a job runs in a container ([#292]), by [@localheinz]

## [`1.13.2`][1.13.2]

For a full diff see [`1.13.1...1.13.2`][1.13.1...1.13.2].

### Fixed

- Adjusted `oh-dear/maintenance-period/start` and `oh-dear/maintenance-period/stop` to use the `/api/monitors/` endpoints, since Oh Dear no longer serves the `/api/sites/` endpoints ([#291]), by [@localheinz]

## [`1.13.1`][1.13.1]

For a full diff see [`1.13.0...1.13.1`][1.13.0...1.13.1].

### Fixed

- Adjusted `oh-dear` actions to report the response when Oh Dear does not respond with a `2xx` status, and adjusted `oh-dear/check/request-run` to warn instead of fail when Oh Dear rate-limits the run request, which it does for a check it has accepted a run request for in the last 60 minutes ([#287]), by [@localheinz]

## [`1.13.0`][1.13.0]

For a full diff see [`1.12.0...1.13.0`][1.12.0...1.13.0].

### Changed

- Updated `actions/github-script` for `github/release/publish` and configured dependabot to keep it up to date ([#257]), by [@localheinz]

### Fixed

- Adjusted `github/pull-request/add-label-based-on-branch-name` to await adding the label ([#253]), by [@localheinz]
- Adjusted `github/release/create` to skip determining the release tag when the event is not a tag push ([#255]), by [@localheinz]
- Adjusted `github/release/publish` to pass the release identifier through the environment ([#256]), by [@localheinz]
- Adjusted `github/pull-request` actions to fail instead of throwing when the pull request cannot be determined for a `workflow_run` event ([#258]), by [@localheinz]
- Adjusted `github/pull-request/add-label-based-on-branch-name` to handle errors when adding labels ([#259]), by [@localheinz]
- Adjusted `composer/determine-root-version` to fail when a branch alias has not been defined ([#261]), by [@localheinz]
- Adjusted `composer/determine-cache-directory` to pass the working directory through the environment and to fail when the cache directory cannot be determined ([#262]), by [@localheinz]
- Adjusted `phive/install` to pass inputs through the environment ([#263]), by [@localheinz]
- Adjusted `oh-dear` actions to fail on HTTP errors and to pass inputs through the environment ([#264]), by [@localheinz]
- Adjusted `oh-dear` action metadata to describe the correct operation ([#265]), by [@localheinz]

## [`1.12.0`][1.12.0]

For a full diff see [`1.11.0...1.12.0`][1.11.0...1.12.0].

### Added

- Added support for the `bug/` and `enhancement/` branch prefixes to `github/pull-request/add-label-based-on-branch-name` ([#251]), by [@localheinz]

## [`1.11.0`][1.11.0]

For a full diff see [`1.10.0...1.11.0`][1.10.0...1.11.0].

### Added

- Added a `prerelease` input to `github/release/create` to allow creating prereleases ([#224]), by [@ellisvalentiner]

### Changed

- Started exposing a `RELEASE_HTML_URL` environment variable after publishing a release with `actions/github/release/publish` ([#183]), by [@localheinz]

## [`1.10.0`][1.10.0]

For a full diff see [`1.9.3...1.10.0`][1.9.3...1.10.0].

### Added

- Added `github/release/publish` to allow publishing a release ([#215]), by [@localheinz]

### Changed

- Added a `draft` input to `github/release/create` to allow creating releases in draft mode ([#214]), by [@localheinz]

## [`1.9.3`][1.9.3]

For a full diff see [`1.9.2...1.9.3`][1.9.2...1.9.3].

### Fixed

- Updated `actions/cache` ([#207], [#208], [#209]), by [@dependabot]

## [`1.9.2`][1.9.2]

For a full diff see [`1.9.1...1.9.2`][1.9.1...1.9.2].

### Fixed

- Expose `PULL_REQUEST_BRANCH_NAME` instead of overwriting `PULL_REQUEST_NUMBER` environment variable when adding label based on branch name ([#194]), by [@jaymecd]

## [`1.9.1`][1.9.1]

For a full diff see [`1.9.0...1.9.1`][1.9.0...1.9.1].

### Fixed

- Fixed invalid attempt to calculate cache key for `phars.xml` with `hashfiles()` function ([#197]), by [@lotyp]

## [`1.9.0`][1.9.0]

For a full diff see [`1.8.0...1.9.0`][1.8.0...1.9.0].

### Changed

- Started exposing a `RELEASE_HTML_URL` environment variable after creating a release with `actions/github/release/create` ([#183]), by [@localheinz]

## [`1.8.0`][1.8.0]

For a full diff see [`1.7.0...1.8.0`][1.7.0...1.8.0].

### Added

- Added composite action `phive/install` for installing dependencies with [`phive`](https://phar.io) ([#142]), by [@localheinz]

## [`1.7.0`][1.7.0]

For a full diff see [`1.6.0...1.7.0`][1.6.0...1.7.0].

### Added

- Added composite actions `oh-dear/check/request-run` for requesting a check run on [ohdear.app](https://ohdear.app) ([#124]), by [@localheinz]

## [`1.6.0`][1.6.0]

For a full diff see [`1.5.1...1.6.0`][1.5.1...1.6.0].

### Added

- Added composite actions `oh-dear/maintenance-period/start` and `oh-dear/maintenance-period/stop` for starting and stopping maintenance periods on [ohdear.app](https://ohdear.app) ([#123]), by [@localheinz]

## [`1.5.1`][1.5.1]

For a full diff see [`1.5.0...1.5.1`][1.5.0...1.5.1].

### Fixed

- Fixed a condition in `github/pull-request/add-label-based-on-branch-name` ([#96]), by [@localheinz]

## [`1.5.0`][1.5.0]

For a full diff see [`1.4.1...1.5.0`][1.4.1...1.5.0].

### Added

- Added composite action `composer/determine-root-version` ([#87]), by [@localheinz]

### Fixed

- Required a value for the `working-directory` input of the composite action `composer/determine-cache-directory` ([#82]), by [@localheinz]

## [`1.4.1`][1.4.1]

For a full diff see [`1.4.0...1.4.1`][1.4.0...1.4.1].

### Fixed

- Captured response in the composite action `github/release/create` ([#82]), by [@localheinz]

## [`1.4.0`][1.4.0]

For a full diff see [`1.3.2...1.4.0`][1.3.2...1.4.0].

### Changed

- Updated `actions/github-script` ([#79]), by [@localheinz]
- Started exposing `RELEASE_ID` and `RELEASE_UPLOAD_URL` environment variable in the composite action `github/release/create` ([#80]), by [@localheinz]

## [`1.3.2`][1.3.2]

For a full diff see [`1.3.1...1.3.2`][1.3.1...1.3.2].

### Fixed

- Fixed a condition ([#76]), by [@localheinz]

## [`1.3.1`][1.3.1]

For a full diff see [`1.3.0...1.3.1`][1.3.0...1.3.1].

## [`1.3.0`][1.3.0]

For a full diff see [`1.2.1...1.3.0`][1.2.1...1.3.0].

### Added

- Added composite action `github/pull-request/add-assignee` ([#59]), by [@localheinz]
- Added composite action `github/pull-request/approve` ([#60]), by [@localheinz]
- Added composite action `github/pull-request/merge` ([#64]), by [@localheinz]
- Added composite action `github/pull-request/add-label-based-on-branch-name` ([#67]), by [@localheinz]
- Added composite action `github/release/create` ([#72]), by [@localheinz]
- Added composite action `github/pull-request/request-review` ([#73]), by [@localheinz]

## [`1.2.1`][1.2.1]

For a full diff see [`1.2.0...1.2.1`][1.2.0...1.2.1].

### Fixed

- Added missing dash when specifying `working-dir` option ([#54]), by [@localheinz]

## [`1.2.0`][1.2.0]

For a full diff see [`1.1.0...1.2.0`][1.1.0...1.2.0].

### Added

- Added a `working-directory` input for the `composer/determine-cache-directory` action ([#52]), by [@localheinz]

## [`1.1.0`][1.1.0]

For a full diff see [`1.0.0...1.1.0`][1.0.0...1.1.0].

### Added

- Added a `working-directory` input for the `composer/install` action ([#49]), by [@localheinz]

## [`1.0.0`][1.0.0]

For a full diff see [`ca7f15d...1.0.0`][ca7f15d...1.0.0].

### Added

- Added composite actions for determining the `composer` cache directory and installing dependencies with `composer` ([#47]), by [@localheinz]

[1.0.0]: https://github.com/ergebnis/.github/releases/tag/1.0.0
[1.1.0]: https://github.com/ergebnis/.github/releases/tag/1.1.0
[1.2.0]: https://github.com/ergebnis/.github/releases/tag/1.2.0
[1.2.1]: https://github.com/ergebnis/.github/releases/tag/1.2.1
[1.3.0]: https://github.com/ergebnis/.github/releases/tag/1.3.0
[1.3.1]: https://github.com/ergebnis/.github/releases/tag/1.3.1
[1.3.2]: https://github.com/ergebnis/.github/releases/tag/1.3.2
[1.4.0]: https://github.com/ergebnis/.github/releases/tag/1.4.0
[1.4.1]: https://github.com/ergebnis/.github/releases/tag/1.4.1
[1.5.0]: https://github.com/ergebnis/.github/releases/tag/1.5.0
[1.5.1]: https://github.com/ergebnis/.github/releases/tag/1.5.1
[1.6.0]: https://github.com/ergebnis/.github/releases/tag/1.6.0
[1.7.0]: https://github.com/ergebnis/.github/releases/tag/1.7.0
[1.8.0]: https://github.com/ergebnis/.github/releases/tag/1.8.0
[1.9.0]: https://github.com/ergebnis/.github/releases/tag/1.9.0
[1.9.1]: https://github.com/ergebnis/.github/releases/tag/1.9.1
[1.9.2]: https://github.com/ergebnis/.github/releases/tag/1.9.2
[1.9.3]: https://github.com/ergebnis/.github/releases/tag/1.9.3
[1.10.0]: https://github.com/ergebnis/.github/releases/tag/1.10.0
[1.11.0]: https://github.com/ergebnis/.github/releases/tag/1.11.0
[1.12.0]: https://github.com/ergebnis/.github/releases/tag/1.12.0
[1.13.0]: https://github.com/ergebnis/.github/releases/tag/1.13.0
[1.13.1]: https://github.com/ergebnis/.github/releases/tag/1.13.1
[1.13.2]: https://github.com/ergebnis/.github/releases/tag/1.13.2
[1.13.3]: https://github.com/ergebnis/.github/releases/tag/1.13.3
[1.13.4]: https://github.com/ergebnis/.github/releases/tag/1.13.4
[1.14.0]: https://github.com/ergebnis/.github/releases/tag/1.14.0
[1.15.0]: https://github.com/ergebnis/.github/releases/tag/1.15.0

[ca7f15d...1.0.0]: https://github.com/ergebnis/.github/compare/ca7f15d...1.0.0
[1.0.0...1.1.0]: https://github.com/ergebnis/.github/compare/1.0.0...1.1.0
[1.1.0...1.2.0]: https://github.com/ergebnis/.github/compare/1.1.0...1.2.0
[1.2.0...1.2.1]: https://github.com/ergebnis/.github/compare/1.2.0...1.2.1
[1.2.1...1.3.0]: https://github.com/ergebnis/.github/compare/1.2.1...1.3.0
[1.3.0...1.3.1]: https://github.com/ergebnis/.github/compare/1.3.0...1.3.1
[1.3.1...1.3.2]: https://github.com/ergebnis/.github/compare/1.3.1...1.3.2
[1.3.2...1.4.0]: https://github.com/ergebnis/.github/compare/1.3.2...1.4.0
[1.4.0...1.4.1]: https://github.com/ergebnis/.github/compare/1.4.0...1.4.1
[1.4.1...1.5.0]: https://github.com/ergebnis/.github/compare/1.4.1...1.5.0
[1.5.0...1.5.1]: https://github.com/ergebnis/.github/compare/1.5.0...1.5.1
[1.5.1...1.6.0]: https://github.com/ergebnis/.github/compare/1.5.1...1.6.0
[1.6.0...1.7.0]: https://github.com/ergebnis/.github/compare/1.6.0...1.7.0
[1.7.0...1.8.0]: https://github.com/ergebnis/.github/compare/1.7.0...1.8.0
[1.8.0...1.9.0]: https://github.com/ergebnis/.github/compare/1.8.0...1.9.0
[1.9.0...1.9.1]: https://github.com/ergebnis/.github/compare/1.9.0...1.9.1
[1.9.1...1.9.2]: https://github.com/ergebnis/.github/compare/1.9.1...1.9.2
[1.9.2...1.9.3]: https://github.com/ergebnis/.github/compare/1.9.2...1.9.3
[1.9.3...1.10.0]: https://github.com/ergebnis/.github/compare/1.9.3...1.10.0
[1.10.0...1.11.0]: https://github.com/ergebnis/.github/compare/1.10.0...1.11.0
[1.11.0...1.12.0]: https://github.com/ergebnis/.github/compare/1.11.0...1.12.0
[1.12.0...1.13.0]: https://github.com/ergebnis/.github/compare/1.12.0...1.13.0
[1.13.0...1.13.1]: https://github.com/ergebnis/.github/compare/1.13.0...1.13.1
[1.13.1...1.13.2]: https://github.com/ergebnis/.github/compare/1.13.1...1.13.2
[1.13.2...1.13.3]: https://github.com/ergebnis/.github/compare/1.13.2...1.13.3
[1.13.3...1.13.4]: https://github.com/ergebnis/.github/compare/1.13.3...1.13.4
[1.13.4...1.14.0]: https://github.com/ergebnis/.github/compare/1.13.4...1.14.0
[1.14.0...1.15.0]: https://github.com/ergebnis/.github/compare/1.14.0...1.15.0
[1.15.0...1.16.0]: https://github.com/ergebnis/.github/compare/1.15.0...1.16.0
[1.16.0]: https://github.com/ergebnis/.github/releases/tag/1.16.0
[1.16.0...1.17.0]: https://github.com/ergebnis/.github/compare/1.16.0...1.17.0
[1.17.0]: https://github.com/ergebnis/.github/releases/tag/1.17.0
[1.17.0...1.17.1]: https://github.com/ergebnis/.github/compare/1.17.0...1.17.1
[1.17.1]: https://github.com/ergebnis/.github/releases/tag/1.17.1
[1.17.1...1.18.0]: https://github.com/ergebnis/.github/compare/1.17.1...1.18.0
[1.18.0]: https://github.com/ergebnis/.github/releases/tag/1.18.0
[1.18.0...main]: https://github.com/ergebnis/.github/compare/1.18.0...main

[#47]: https://github.com/ergebnis/.github/pull/47
[#49]: https://github.com/ergebnis/.github/pull/49
[#52]: https://github.com/ergebnis/.github/pull/52
[#54]: https://github.com/ergebnis/.github/pull/54
[#59]: https://github.com/ergebnis/.github/pull/59
[#60]: https://github.com/ergebnis/.github/pull/60
[#64]: https://github.com/ergebnis/.github/pull/64
[#67]: https://github.com/ergebnis/.github/pull/67
[#72]: https://github.com/ergebnis/.github/pull/72
[#73]: https://github.com/ergebnis/.github/pull/73
[#76]: https://github.com/ergebnis/.github/pull/76
[#79]: https://github.com/ergebnis/.github/pull/79
[#80]: https://github.com/ergebnis/.github/pull/80
[#82]: https://github.com/ergebnis/.github/pull/82
[#87]: https://github.com/ergebnis/.github/pull/87
[#96]: https://github.com/ergebnis/.github/pull/96
[#123]: https://github.com/ergebnis/.github/pull/123
[#124]: https://github.com/ergebnis/.github/pull/124
[#142]: https://github.com/ergebnis/.github/pull/142
[#183]: https://github.com/ergebnis/.github/pull/183
[#194]: https://github.com/ergebnis/.github/pull/194
[#197]: https://github.com/ergebnis/.github/pull/197
[#207]: https://github.com/ergebnis/.github/pull/207
[#208]: https://github.com/ergebnis/.github/pull/208
[#209]: https://github.com/ergebnis/.github/pull/209
[#214]: https://github.com/ergebnis/.github/pull/214
[#215]: https://github.com/ergebnis/.github/pull/215
[#224]: https://github.com/ergebnis/.github/pull/224
[#251]: https://github.com/ergebnis/.github/pull/251
[#253]: https://github.com/ergebnis/.github/pull/253
[#255]: https://github.com/ergebnis/.github/pull/255
[#256]: https://github.com/ergebnis/.github/pull/256
[#257]: https://github.com/ergebnis/.github/pull/257
[#258]: https://github.com/ergebnis/.github/pull/258
[#259]: https://github.com/ergebnis/.github/pull/259
[#261]: https://github.com/ergebnis/.github/pull/261
[#262]: https://github.com/ergebnis/.github/pull/262
[#263]: https://github.com/ergebnis/.github/pull/263
[#264]: https://github.com/ergebnis/.github/pull/264
[#265]: https://github.com/ergebnis/.github/pull/265
[#287]: https://github.com/ergebnis/.github/pull/287
[#291]: https://github.com/ergebnis/.github/pull/291
[#292]: https://github.com/ergebnis/.github/pull/292
[#293]: https://github.com/ergebnis/.github/pull/293
[#294]: https://github.com/ergebnis/.github/pull/294
[#295]: https://github.com/ergebnis/.github/pull/295
[#312]: https://github.com/ergebnis/.github/pull/312
[#322]: https://github.com/ergebnis/.github/pull/322
[#324]: https://github.com/ergebnis/.github/pull/324
[#325]: https://github.com/ergebnis/.github/pull/325
[#326]: https://github.com/ergebnis/.github/pull/326
[#327]: https://github.com/ergebnis/.github/pull/327
[#328]: https://github.com/ergebnis/.github/pull/328
[#329]: https://github.com/ergebnis/.github/pull/329
[#334]: https://github.com/ergebnis/.github/pull/334
[#358]: https://github.com/ergebnis/.github/pull/358

[@dependabot]: https://github.com/dependabot
[@ellisvalentiner]: https://github.com/ellisvalentiner
[@jaymecd]: https://github.com/jaymecd
[@localheinz]: https://github.com/localheinz
[@lotyp]: https://github.com/lotyp
[@staabm]: https://github.com/staabm
