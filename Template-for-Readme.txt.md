This page is a template for the README.txt file that should be added along with every new model that is created for ADS.

~~~
Steps to train this model
=========================

1. Get ADS version: [Enter the git commit hashtag that was used to train the model]
2. Get the data: [Enter the OSF URL pointing to the data-- make sure to include the version]
3. Run the notebook "guide_dataset_building.ipynb" to perform a split into training and validation set. 
4. Go to "training_guideline.ipynb" notebook and make necessary changes required in paths, URL’s and config. Finally run all the cells of the notebook.
5. After successfully running all the cells, the trained model file will be saved under the directory: AxonDeepSeg/axondeepseg/models/

Upload on OSF
=============
Add this README.txt file along with the model and zip the folder. 
Model is saved in OSF under the models/ directory. Example:
AxonDeepSeg/models/default_SEM_model_v1.zip
~~~