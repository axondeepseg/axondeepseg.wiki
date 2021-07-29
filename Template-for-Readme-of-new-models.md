This page is a template for the README.txt file that should be added along with every new model that is created for ADS.

~~~
Steps to train this model
=========================

1. Get ADS version: [Enter the git commit hashtag that was used to train the model]
2. Get the data: [Enter the github URL pointing to the data-- make sure to include the proper tag name]
3. Run the notebook "guide_dataset_building.ipynb" to perform a split into training and validation set. 
4. Go to "training_guideline.ipynb" notebook and make necessary changes required in paths, URL’s and config. Finally run all the cells of the notebook.
5. After successfully running all the cells, the trained model file will be saved under the directory: AxonDeepSeg/axondeepseg/models/
6. Name the model according to this convention: https://github.com/ivadomed/ivadomed/wiki/repositories

Upload on Github
================
1. Create a repository on Github's ADS organization (https://github.com/axondeepseg). Name the repository as: model-XXX, with XXX being the name of the model (see step 6 above). 
2. Add this README.txt file alongside the model and upload the uncompressed folder on the Github repository. 
3. Create a new release. The creation of a release generates a ZIP package of the model. 
4. Copy the URL of the ZIP package and add it to ADS's function download_model.py. 
~~~