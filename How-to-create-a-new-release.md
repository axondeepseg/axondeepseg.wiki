* Ensure that you've updated the changelogs in `CHANGELOG.MD` and `docs/source/documentation.rst`.

* Assign the new release version in `AxonDeepSeg/__init__.py`
  * Note that you should only increment a release version when you are ready to push it to PyPI. Once uploaded, a release version [can never be reused again in PyPI](http://comments.gmane.org/gmane.comp.python.distutils.devel/22739), even if deleted on the website. Make sure to only do small increments, as PyPI will always point to the largest number by default (e.g. X.33 > X.6).
  * The first number in the X.X version should be used for substantially major changes in API, whereas the secondary numbering is to be used for minor fixes and added functionality.
  * If you are still under a development stage, or recently pushed a release, use `X.Xdev` syntax instead of `X.X`

* On GitHub, [tag the new version](https://github.com/neuropoly/axondeepseg/releases) of the package.
    * For example for version 3.4, you add the tag ```v3.4``` to the branch/commit.

* Go to ReadTheDocs page of AxonDeepSeg (http://readthedocs.org/projects/axondeepseg/) and verify that the newly built doc version pointed by ```stable``` (http://axondeepseg.readthedocs.io/en/stable/) renders the doc of the new tagged version.

* After releasing the new version, update (increment) the AxonDeepSeg package version in the [init.py file](https://github.com/neuropoly/axondeepseg/blob/master/AxonDeepSeg/__init__.py). For instance, when version 3.4 is released, increment the version of the init.py to 3.5 so the next changes of the master will be considered for the next version.
  * Note that you must have permissions to change these ReadTheDocs settings – please contact one of the owners of this ReadTheDocs project to get permission; they are listed [here](https://readthedocs.org/projects/axondeepseg/).

* Create a wheel package and uploaded it to PyPI. Wiki: [How to update axondeepseg wheel in PyPI](https://github.com/neuropoly/axondeepseg/wiki/How-to-update-axondeepseg-wheel-in-PyPI)