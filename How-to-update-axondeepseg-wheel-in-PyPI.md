## When you submit a package to PyPI

* Create an account on PyPI (https://pypi.python.org/pypi) for a new project, or ask to be added as maintainer to the AxonDeepSeg PyPI package. --> 


SENTENCE IS NOT CLEAR. TO BE ABLE TO UPLOAD, WE NEED AN ACCOUNT, SO REMOVE THE "OR". ALSO, I CREATED AN ACCOUNT AND NOW, WHAT SHOULD I DO? PLEASE INDICATE CLEARLY WHAT TO DO, WHO TO ASK, ETC.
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
* **Verify that the submitted wheel is working as expected (test installation on a new virtual env.).**
* For more information, follow the instructions (https://packaging.python.org/tutorials/distributing-packages/).
* **Note:** By submitting a wheel of your package to PyPI, users can directly download your package by using 'pip install'.