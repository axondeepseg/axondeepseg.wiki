This page is a template for a file that should be added along with every new model that is created for ADS.

~~~
—————Saving (OSF)—————

Model is saved in OSF storage under given directory

1. For **SEM MODEL** : - 
AxonDeepSeg/models/default_SEM_model_v1.zip

2. For **TEM MODEL**: -
AxonDeepSeg/models/default_TEM_model_v1.zip

OSF Version ID - [Enter the Version ID of the updated models]

————Steps to train SEM / TEM model———

1. Once you obtain raw training data from OSF storage on local machine, run notebook “guide_dataset_building.ipynb” to perform a split into training and validation set. 

2. Go to “training_guideline.ipynb” notebook and make necessary changes required in paths, url’s and config. Finally run all the cells of the notebook.

3. After successfully running all the cells, the trianed SEM / TEM model file will be saved under the directory ( AxonDeepSeg / axondeepseg / models/ )


—————Git Hastag ——————

Models were trained on git commit ([Enter the Git Commit on which the new model files were trained on])
~~~