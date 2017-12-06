* Make sure you have sphinx installed.
```
pip install sphinx
```
* Update the following files in the directory of axondeepseg:
```
/axondeepseg/docs_source/source/documentation.rst
/axondeepseg/docs_source/source/index.rst
```
* When updated, build the html by calling the Makefile with 'html' target:
```
cd /axondeepseg/docs_source
make html
```
* Verify that the outputs under `/axondeepseg/docs_source/build/html` are rendering as expected. You can open the html files in a web application to verify the rendering.
* If the rendering is OK, copy all the files and folders contained under `/axondeepseg/docs_source/build/html` to `/axondeepseg/docs`.
* Push the updated version on the remote repository:
```
cd axondeepseg
git push
```
* Verify that the updated online version works as expected (https://neuropoly.github.io/axondeepseg/).

