## To generate a new Binder link

* Main link: https://mybinder.org/.

### Specify the following:

* **GitHub repository:** put the URL of the github axondeepseg repository.
```
https://github.com/neuropoly/axondeepseg
```
* **Branch:** specify the branch for which you want to create a Binder link (should always be master).
```
master
```
* **Jupyter notebook path:** You can specify a relative path to a Jupyter notebook. The Binder will launch that notebook by default after finishing the compilation and building of the project. 
```
notebooks/getting_started.ipynb
```

## To manage the current Binder link

### The following requirements in the axondeepseg code:

* **requirements.txt:** put here all the dependencies (packages) of axondeepseg.
* **runtime.txt:** to indicate the python version (here, python 2.7).
* **postBuild:** bash script of instructions to be automatically launched on the Binder server after installing. We want to be able to automatically compile the wheel of the project, and then install it on the Binder server allocated.
```
pip install wheel
python setup.py bdist_wheel --universal
pip install dist/AxonDeepSeg*.whl
```
* If you modify the postBuild script, make sure you compile it as executable after:
```
python postBuild.txt install
```
* **Note:** when the master branch of the repository will be updated, the Binder will have to re-launch the installation and compilation procedure. This is done automatically by Binder.

You can find more detailed information on the requirements for the Binder here: https://mybinder.readthedocs.io/en/latest/preparing.html.