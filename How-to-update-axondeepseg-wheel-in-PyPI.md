# How to update axondeepseg wheel in PyPI

## When you submit a package to PyPI

* Create an account on PyPI (https://pypi.python.org/pypi).
* Contact a project admin (eg mathieuboudreau)
* Install the build tools to create and submit the package to PyPI:
```bash
pip install build twine
```

* To create a wheel of your package:
```bash
cd axondeepseg
python -m build
```

This will create both a wheel (.whl) and source distribution (.tar.gz) in the `dist/` directory.

* When the wheel is ready to submit:
```bash
cd axondeepseg
twine upload dist/*
```

* **Verify that the submitted wheel is working as expected (test installation on a new virtual env.).** It may take several hours before the uploaded version is available for installation through `pip`.
* For more information, follow the instructions (https://packaging.python.org/tutorials/distributing-packages/).
* **Note:** By submitting a wheel of your package to PyPI, users can directly download your package by using 'pip install'.

## Important notes for pyproject.toml-based projects

This project uses `pyproject.toml` instead of the legacy `setup.py` configuration. Key differences:

* **Old approach (deprecated):** `python setup.py bdist_wheel --universal`
* **New approach:** `python -m build`

The `build` package automatically reads configuration from `pyproject.toml` and creates distribution files according to modern Python packaging standards. There is no need for the `--universal` flag as wheel compatibility is defined in the pyproject.toml configuration.

Make sure your `pyproject.toml` includes the build system configuration:
```toml
[build-system]
requires = ["setuptools>=45", "wheel", "setuptools_scm[toml]>=6.2"]
build-backend = "setuptools.build_meta"
```