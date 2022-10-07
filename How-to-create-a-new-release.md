### Checklist for creating a new release

- Make sure to create a **milestone** for the new release and to include it in all relevant PRs.
- Make sure that PRs [labels](https://github.com/neuropoly/axondeepseg/blob/master/CONTRIBUTING.rst#pr-labels) are correct.
- Start off from latest master branch: `git checkout master; git pull`
- Create and switch to temp branch: `git checkout -b jca/vX.Y.Z`
- `git clean -xdf`: Gets rid of all the files that are not part of the git repos, incl. the ones in .gitignore (that's the "x" flag), so we get a "clean" build.
- Update `CHANGES.md` using [NeuroPoly's changelog tool](https://github.com/neuropoly/changelog) (installed with `pip install changelog-neuropoly`), by running the following commands and then copy/pasting the content of the output file `CHANGELOG.md`
  ~~~
  changelog neuropoly/axondeepseg
  ~~~
- Assign the new release version in `AxonDeepSeg/__init__.py`
  - The X.Y.Z version uses the following convention: MAJOR.MINOR.PATCH.
    - MAJOR version when there are major incompatible API changes
    - MINOR version when there are minor API changes or new functionality in a backwards-compatible manner, or when there are alteration to Python's modules or data/binaries
    - PATCH version when there are backwards-compatible bug fixes or enhancements, without alteration to Python's modules or data/binaries
- Git commit and push the branch.
- Create a PR and have it reviewed for merging into the master branch.

**Steps on Github after the PR is merged**
- On [GitHub/releases](https://github.com/neuropoly/axondeepseg/releases): create new release (new tag will be created automatically)
  - Tag name: vX.Y.Z
  - Target: `master`
  - Name of release: "AxonDeepSeg vX.Y.Z"
  - Description: Copy/paste the following:
    ~~~
    [Release notes and Changelog](https://github.com/neuropoly/axondeepseg/blob/master/CHANGELOG.md)
    ~~~

- Advertise new release:
  - TODO (forum)
  - Link to Forum post on Mattermost BrainHack

**Steps on ReadTheDocs**
- Go to ReadTheDocs page of AxonDeepSeg (http://readthedocs.org/projects/axondeepseg/) and verify that the newly built doc version pointed by ```stable``` (http://axondeepseg.readthedocs.io/en/stable/) renders the doc of the new tagged version.
- Note that you must have permissions to change these ReadTheDocs settings – please contact one of the owners of this ReadTheDocs project to get permission; they are listed [here](https://readthedocs.org/projects/axondeepseg/).

**Steps on PyPI**

See: [How to update axondeepseg wheel in PyPI](https://github.com/neuropoly/axondeepseg/wiki/How-to-update-axondeepseg-wheel-in-PyPI)

**After release**

TODO: confirm name of the dev version on master
- After releasing the new version, update (increment) the AxonDeepSeg package version in the [init.py file](https://github.com/neuropoly/axondeepseg/blob/master/AxonDeepSeg/__init__.py) to explicit that this is a development version. For instance, when version 3.4.0 is released, increment the version of the init.py to dev so the next changes of the master will be considered for the next version.
