* On GitHub, [tag the new version](https://github.com/neuropoly/axondeepseg/releases) of the package.
    * For example for version 3.4, you add the tag ```v3.4``` to the branch/commit.

* Go to ReadTheDocs page of AxonDeepSeg (http://readthedocs.org/projects/axondeepseg/) and verify that the newly built doc version pointed by ```stable``` (http://axondeepseg.readthedocs.io/en/stable/) renders the doc of the new tagged version.

* After releasing the new version, update (increment) the AxonDeepSeg package version in the [init.py file](https://github.com/neuropoly/axondeepseg/blob/master/AxonDeepSeg/__init__.py). For instance, when version 3.4 is released, increment the version of the init.py to 3.5 so the next changes of the master will be considered for the next version.

* Note that you must have permissions to change these ReadTheDocs settings – please contact one of the owners of this ReadTheDocs project to get permission; they are listed [here](https://readthedocs.org/projects/axondeepseg/).