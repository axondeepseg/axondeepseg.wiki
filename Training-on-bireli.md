This guideline shows how to train a model on GPU in **bireli**.

##  How to connect to bireli
```
ssh your_username@bireli.neuro.polymtl.ca
```

##  How to install TensorFlow with GPU support in bireli

* Note that the standard *AxonDeepSeg* installation only supports CPU use as most users do not have access to a GPU. You need to install a TensorFlow version that supports GPU in order to train in rosenberg.
* You may need to uninstall the CPU TensorFlow that was automatically installed with the *AxonDeepSeg* package before installing the GPU version. You can use the `pip uninstall tensorflow` command to do that.
* Run the following line to install the GPU version:
```
pip install tensorflow-gpu==1.3.0
```


## How to work with Jupyter notebooks on bireli

* Bireli does not have a graphical interface, which means that Jupyter notebooks that you launch in bireli cannot be directly visualized. You will need to display them in your local station instead.

* Launch a jupyter notebook on bireli:
```
jupyter notebook --no-browser --port=8889
```
* On your local station, establish an SSH tunnel to display the bireli notebook on your station:
```
ssh -N -f -L localhost:8889:localhost:8889 your_username@bireli.neuro.polymtl.ca
```
* Then, on your station, paste the localhost link with the right port on a web server:
```
http://localhost:8889/
```
* Note: if it asks for a password or token to connect (for security issues), configure a password on bireli by using the following command:
```
jupyter notebook password
```
* You can then relaunch the notebook and use that password to access it on the local station.
Then, use that password to access the localhost on your station.

##  How to select a specific GPU on bireli

* Bireli has 2 GPUs. When you run a training, you may specify the GPU that you want to use (make sure you book that GPU in the computer resources calendar before). When you launch your jupyter notebook (see previous section), you have to specify the GPU at the same time by using the `CUDA_VISIBLE_DEVICES` variable. For example, to train on GPU 0, you can run the following line:
```
CUDA_VISIBLE_DEVICES=0 jupyter notebook --no-browser --port=8889
```

##  How to check the status of GPUs in bireli

* You can use the following command to check the status of the GPUs and make sure that you are using the right GPU:
```
nvidia-smi
```
## Other useful tips when working on bireli

* Move a folder from your local station to bireli when you are in bireli (e.g. copy training dataset to bireli):
```
scp -r your_username@your_station.neuro.polymtl.ca:SRC_FOLDER_PATH_IN_YOUR_STATION DEST_FOLDER_PATH_IN_BIRELI
```
* Move a folder from bireli to your local station when you are in your local station (e.g. copy trained model to your local station):
```
scp -r your_username@bireli.neuro.polymtl.ca:SRC_FOLDER_PATH_IN_ROSENBERG DEST_FOLDER_PATH_IN_YOUR_STATION
```










