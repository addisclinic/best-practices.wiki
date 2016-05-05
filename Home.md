## Best practices for repo management

### Standard Branches

* Master
* Dev - > Branched from Master
* version/<name>
* version/<name>-dev -> Branched from version/<name>

### Bug Fixes

* Create bug-fix/<name> branch
* Submit merge request for review with bug fix notes
* Review merge request and merge branch

### New Features

* Create feature/<name> branch
* Submit merge request for review with feature notes
* Review feature request and merge branch

## Future Plans

* Pre-commit hooks for formatting tests, etc.
* Automated testing run from github
* Automated deployment