*This page is a template for the README.md file that should be added along every new model created for ADS.*

~~~

# full_model_name
---
## Model overview
(image of segmentation obtained from this model)

brief description

## Dependencies
- [ivadomed](https://ivadomed.org/) commit: XXX
- [axondeepseg](https://axondeepseg.readthedocs.io/en/latest/) commit: XXX

## Segment (ADS)
To segment an image using this model, use
```
axondeepseg -t <MODALITY> -i <IMG_PATH> -m <path_to_model_folder> -s <PIXEL_SIZE>
```

## Train and test (ivadomed)

### Clone this repository
In order to train this model, you will need the json configuration file located in this repo.
```
git clone MODEL_REPO_URL
```

### Get the data
- git@data.neuro.polymtl.ca:datasets/dataset-used-to-train-the-model
- commit XXX

```
git clone git@data.neuro.polymtl.ca:datasets/dataset-used-to-train-the-model
cd dataset-used-to-train-the-model
git annex get .
```

### Train this model
To train the model, please first update the following fields in the training config file:
- `fname_split`: full path to the split_dataset.joblib file
- `path_data`: full path to training data
- `gpu_ids`: specific to your hardware
- `path_output`: where the model will be saved
- `bids_config`: full path to the custom bids config located in `ivadomed/config/config_bids.json`

Then, you can train the model with
```
ivadomed --train -c path_to_config_file.json
```

### Test this model
To test the model, use
```
ivadomed --test -c path_to_config_file.json
```

~~~