### Checklist for creating a new release

- Make sure to create a **milestone** for the new release and to include it in all relevant PRs.
- Make sure that PRs [labels](https://github.com/neuropoly/axondeepseg/blob/master/CONTRIBUTING.rst#pr-labels) are correct.
- Start off from latest master branch: `git checkout master; git pull`
- Create and switch to temp branch: `git checkout -b jca/vX.Y.Z`
- `git clean -xdf`: Gets rid of all the files that are not part of the git repos, incl. the ones in .gitignore (that's the "x" flag), so we get a "clean" build.
- Update `CHANGES.md` by running the following commands and then copy/pasting the content of the output file `changelogXXX.md`
  ~~~
  changelog --repo-url neuropoly/axondeepseg
  ~~~
- Assign the new release version in `AxonDeepSeg/__init__.py`
  - Note that you should only increment a release version when you are ready to push it to PyPI. Once uploaded, a release version [can never be reused again in PyPI](http://comments.gmane.org/gmane.comp.python.distutils.devel/22739), even if deleted on the website. Make sure to only do small increments, as PyPI will always point to the largest number by default (e.g. X.33 > X.6).
  - The first number in the X.Y version should be used for substantially major changes in API, whereas the secondary numbering is to be used for minor fixes and added functionality.

**Steps on Github**
- On [GitHub/releases](https://github.com/neuropoly/axondeepseg/releases): create new release (new tag will be created automatically)
  - Tag name: vX.Y
  - Target: `master`
  - Name of release: "AxonDeepSeg vX.Y"
  - Description: Copy/paste the following:
    ~~~
    [Release notes and Changelog](https://github.com/neuropoly/axondeepseg/blob/master/CHANGES.md)
    ~~~

- Advertise new release:
  - TODO (forum)
  - Link to Forum post on Mattermost BrainHack

**Steps on ReadTheDocs**
- Go to ReadTheDocs page of AxonDeepSeg (http://readthedocs.org/projects/axondeepseg/) and verify that the newly built doc version pointed by ```stable``` (http://axondeepseg.readthedocs.io/en/stable/) renders the doc of the new tagged version.
- Note that you must have permissions to change these ReadTheDocs settings – please contact one of the owners of this ReadTheDocs project to get permission; they are listed [here](https://readthedocs.org/projects/axondeepseg/).

**PyPI**
- Create a wheel package and uploaded it to PyPI. Wiki: [How to update axondeepseg wheel in PyPI](https://github.com/neuropoly/axondeepseg/wiki/How-to-update-axondeepseg-wheel-in-PyPI)

**After release**
- After releasing the new version, update (increment) the AxonDeepSeg package version in the [init.py file](https://github.com/neuropoly/axondeepseg/blob/master/AxonDeepSeg/__init__.py) to explicit that this is a development version. For instance, when version 3.4 is released, increment the version of the init.py to 3.5dev so the next changes of the master will be considered for the next version.
