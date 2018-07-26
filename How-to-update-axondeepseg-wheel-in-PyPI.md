## When you submit a package to PyPI

* Create an account on PyPI (https://pypi.python.org/pypi).
* Send email to zaimialdo@gmail.com with your username and ask to be added as maintainer to the AxonDeepSeg PyPI package.
* Install twine to submit the package to PyPI:
```
pip install twine
```
* To create a wheel of your package:
```
pip install wheel

cd axondeepseg
python setup.py bdist_wheel --universal
```
* When the wheel is ready to submit:
```
cd axondeepseg
twine upload dist/*
```
* **Verify that the submitted wheel is working as expected (test installation on a new virtual env.).** It may take several hours before the uploaded version is available for installation through `pip`. 
* For more information, follow the instructions (https://packaging.python.org/tutorials/distributing-packages/).
* **Note:** By submitting a wheel of your package to PyPI, users can directly download your package by using 'pip install'.