# Splunk SDK for JavaScript Release Instructions

These are instructions on the various steps necessary to cut out a new
release of the Splunk SDK for JavaScript. Even though the instructions are public,
these steps are only meant to be taken by the SDK maintainers.

### Prerequisites

* Read through all of these release instructions.
    * Update if necessary. (For example, the version numbers will need updating.)
    * For updates that could apply to other SDKs as well, update the release instructions page for every other SDK.
* Update changelog.
* Run test suite on full test matrix.
* Run all examples.
* Run all dev.splunk.com code samples.
* Remove old temporary branches. This includes feature branches, old release branches, and most branches that have been merged to develop.

### Release Steps

- [ ] Read through all of these release instructions, and update them if necessary. The version numbers at least will often need updating.
- [ ] Remove old temporary branches. This includes feature branches, old release branches, and most branches that have been merged to develop.
- [ ] Create a release branch off of develop. This avoids problems if anyone else is merging code into develop while you are trying to release.
  - git checkout develop
  - git branch release/2.0
  - git checkout release/2.0
- [ ] Update the CHANGELOG.
- [ ] Update the version number wherever it appears in the SDK. The known places are:
  - README.md
  - CHANGELOG.md
  - Properties->Assembly Information for all projects under '1. src'
