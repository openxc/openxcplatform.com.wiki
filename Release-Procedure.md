## Dependencies

* Many of the projects use [Fabric](http://docs.fabfile.org/en/1.8/) to
automate as much of the process as possible. Fabric is a command line tool
(`fab`) that runs short tasks written in Python from a file `fabfile.py` in the
root of the project. You can install Fabric with pip: `pip install fabric`

## Required Accounts

* A personal GPG key, one that will be picked up if you run `gpg -s`
* PyPI
   * New users create an account on [PyPI](https://pypi.python.org/pypi)
   * Existing owner adds the required permission for that user on the package's settings page
* readthedocs.org
   * Create an account and an OpenXC maintainer add your as a maintainer to the
     openxc-python and vi-firmware docs. The released docs are updated
     automatically whenever you push to 'master' even if you don't have access
     to the readthedocs account, but it'd be good to have access.

## Versioning

* Use [semantic versioning](http://semver.org/)
* Prefix the Git tag with `v`, e.g. `v1.0.0`
* After making a release, bump tag one patch level (e.g. `v5.0.0` to `v5.0.1`) and add a `-dev` suffix, e.g. `v5.0.1-dev`

## All projects

* Merge all unmerged and working feature and bugfix branches into `next`
* Run the test suite
* Update the changelog, review the Git log to find the major changes
   * This is a handy git function to view the changes: https://github.com/peplin/dotfiles/blob/master/git/functions/glog
      * Just run `git log master..next` to see the new commits
   * Preface any breaking changes that force a major API level bump with `BREAKING CHANGE:`

## openxc-android

* Bump the version using [semantic versioning](http://semver.org/) in
   * `CHANGELOG.mkd`
   * `*/pom.xml`
   * (AndroidManifest files will be updated automatically with the version from the pom)
* Run mvn package once for all sub-projects to get the AndroidManifests to update, then commit.
* Make sure Bugsnag API key is defined in enabler/res/values/tokens.xml (this file is not committed to Git to keep the key private)
* Checkout master, merge next into master
* Run fab release to run tests, tag and make the APK file for the Enabler
* Checkout next, merge in master - bump to next development version.
* Confirm APK installs and runs on various emulators (2.3.4, 4.1.1, 4.4.2, 5.0)
* Confirm openxc-start app works.
* Attach openxc-enabler-release-<version>.apk from the `releases` directory to the release on GitHub
* Deploy the same APK to Google Play

## openxc-python

* Bump the version using [semantic versioning](http://semver.org/) in
   * `CHANGELOG.mkd`
   * `README.mkd`
   * `openxc/version.py`
   * `docs/index.rst`
   * the `GENERATED_CODE_VERSION` in `openxc/generator/coder.py` should match the released version of the vi-firmware repo
* Checkout master, merge next into master
* run `fab release`, say yes to the tag and use the format `v0.9.1`
   * This will run the test suite, tag, push to GitHub and upload a new release
     to the Python package index
* Checkout the next branch, and edit the same files to change the version to the
  next development release (one patch release up with the `-dev` suffix, e.g.
  `v0.9.2-dev`

## vi-firmware

* Make sure you release the Python library first if there are any updates
* Update `script/bootstrap/ci-requirements.txt` to use released version at PyPI (i.e. the requirement should be `openxc==<latestversion>`)
* Bump the version using [semantic versioning](http://semver.org/) in
   * `CHANGELOG.mkd`
   * `README.mkd`
   * `src/config.cpp`
   * `docs/index.rst`
   * `docs/conf.py`
* Checkout master, merge in next
* Run 'fab release', say yes to the tag and use the format `v0.9.1`
   * This will run the test suite, tag, and push to GitHub
* Checkout the next branch, and edit the same files to change the version to the
  next development release (one patch release up with the `-dev` suffix, e.g.
  `v0.9.2-dev`
* Also change `script/pip-requirements.txt` back to using the development
  version from Git: `-e
  git+https://github.com/openxc/openxc-python.git@next#egg=openxc`
* Go to https://github.com/openxc/vi-firmware/releases and promote the tag you
  just created to a new release - copy and paste the changelog into the
  description.
    * Attach the `openxc-vi-firmware-*.zip` from the `releases` directory
      to the release on GitHub
