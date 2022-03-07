*This page is a template for the README.md file that should be added along every new model created for ADS.*

~~~

# full_model_name
---
## Model overview
(image of segmentation obtained from this model)

brief description

## Segment (ADS)
To segment an image using this model, use the following command in an `axondeepseg` virtual environment:
```
axondeepseg -t <MODALITY> -i <IMG_PATH> -m <path_to_model_folder> -s <PIXEL_SIZE>
```

## Train and test (ivadomed)
This model was trained and tested with [ivadomed](https://ivadomed.org/). We recommend you install ivadomed in a virtual environment to reproduce the original training steps. The specific revision hash of the version used for training is documented in the _version_info.log_ file.

### Clone this repository
You will need the model's JSON configuration file named <FILENAME.json> located in this repo.
```
git clone MODEL_REPO_URL
```

### Get the data
(mention where the dataset is hosted)
The specific dataset revision hash used for training is documented in the version_info.log file.

### Train this model
To train the model, please first update the following fields in the training config file:
- `gpu_ids`: specific to your hardware
- `path_output`: where the model will be saved
- `loader_parameters:path_data`: path to training data
- `loader_parameters:fname_split`: full path to the split_dataset.joblib file
- `bids_config`: path to the custom bids config usually located in ivadomed/config/config_bids.json

Then, you can train the model with
```
ivadomed --train -c path_to_config_file.json
```
The trained model file will be saved under the `path_output` directory. For more information about training models in `ivadomed`, please refer to the following [tutorial](https://ivadomed.org/tutorials/two_class_microscopy_seg_2d_unet.html).

### Evaluate this model
To test the performance of this model, use
```
ivadomed --test -c path_to_config_file.json
```
The evaluation results will be saved in `"path_output"/results_eval/evaluation_3Dmetrics.csv`

~~~