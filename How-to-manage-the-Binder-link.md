## When generating a new Binder link

* Main link: https://mybinder.org/.
* 


``

## To manage the current Binder link

### The following requirements in the axondeepseg code:

* requirements.txt: put here all the dependencies (packages) of axondeepseg.
* runtime.txt: to indicate the python version (here, python 2.7).
* postBuild: bash script of instructions to be automatically launched on the Binder server after installing. We want to be able to automatically compile the wheel of the project, and then install it on the Binder server allocated.
```
pip install wheel
python setup.py bdist_wheel --universal
pip install dist/AxonDeepSeg-0.1-py2.py3-none-any.whl
```
You can find more information on the requirements for the Binder here: https://mybinder.readthedocs.io/en/latest/preparing.html.