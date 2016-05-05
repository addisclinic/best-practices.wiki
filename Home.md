## Best practices for repo management

### Standard Branches

* Master
* Dev - > Branched from Master
* version/&lt;name&gt;
* version/&lt;name&gt;-dev -> Branched from version/&lt;name&gt;

### Bug Fixes

* Create bug-fix/&lt;name&gt; branch
* Submit merge request for review with bug fix notes
* Review merge request and merge branch

### New Features

* Create feature/&lt;name&gt; branch
* Submit merge request for review with feature notes
* Review feature request and merge branch

## Future Plans

* Pre-commit hooks for formatting tests, etc.
* Automated testing run from github
* Automated deployment