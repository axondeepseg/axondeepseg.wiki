**Template for Readme.txt file can be found [here](https://github.com/neuropoly/axondeepseg/wiki/Template-for-Readme-of-new-models)**

# Instructions
1. Upload the newly trained model files onto a new repository in organization https://github.com/axondeepseg/ (or submit PR to existing repository to update a model)

2. Create a new release for the updated repository with the following tag_name convention: `rYYYYMMDD` (e.g. **r20210101**)

3. In **[download_model.py](https://github.com/neuropoly/axondeepseg/blob/vs_data_aug_keras/AxonDeepSeg/models/download_model.py)** script, update the model's URL to keep AxonDeepSeg in sync with the newly trained model on github storage. For instance, if you want to replace the old `r19990101` release with the new `r19990102` one for a given model, all you should need to do is change the tag_name in the URL:

>*before* 
>```
>https://github.com/axondeepseg/a-given-model/archive/refs/tags/r19990101.zip
>                                                                ^^^^^^^^^
>```
>*after*
>```
>https://github.com/axondeepseg/a-given-model/archive/refs/tags/r19990102.zip
>                                                                ^^^^^^^^^
>```

4. Inside the *Readme.txt* file, update the **git commit hashtag** in step 1 of instructions.