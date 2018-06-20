This guideline shows how to train a model on GPU in **rosenberg**.

##  How to connect to rosenberg
```
ssh your_username@rosenberg.neuro.polymtl.ca
```

##  How to install TensorFlow with GPU support in rosenberg

* Note that the standard *AxonDeepSeg* installation only supports CPU use as most users do not have access to a GPU. You need to install a TensorFlow version that supports GPU in order to train in rosenberg.
* You may need to uninstall the CPU TensorFlow that was automatically installed with the *AxonDeepSeg* package before installing the GPU version. You can use the `pip uninstall tensorflow` command to do that.
* Run the following line to install the GPU version:
```
pip install tensorflow-gpu==1.3.0
```


## How to work with Jupyter notebooks on rosenberg

* Rosenberg does not have a graphical interface, which means that Jupyter notebooks that you launch in rosenberg cannot be directly visualized. You will need to display them in your local station instead.

* Launch a jupyter notebook on rosenberg:
```
jupyter notebook --no-browser --port=8889
```
* On your local station, establish an SSH tunnel to display the rosenberg notebook on your station:
```
ssh -N -f -L localhost:8889:localhost:8889 your_username@rosenberg.neuro.polymtl.ca
```
* Then, on your station, paste the localhost link with the right port on a web server:
```
http://localhost:8889/
```
* Note: if it asks for a password or token to connect (for security issues), configure a password on rosenberg by using the following command:
```
jupyter notebook password
```
* You can then relaunch the notebook and use that password to access it on the local station.
Then, use that password to access the localhost on your station.

##  How to select a specific GPU on rosenberg

* Rosenberg has 8 GPUs. When you run a training, you may specify the GPU that you want to use (make sure you book that GPU in the computer resources calendar before). When you launch your jupyter notebook (see previous section), you have to specify the GPU at the same time by using the `CUDA_VISIBLE_DEVICES` variable. For example, to train on GPU 2, you can run the following line:
```
CUDA_VISIBLE_DEVICES=0 jupyter notebook --no-browser --port=8889
```

##  How to check the status of GPUs in rosenberg

* You can use the following command to check the status of the GPUs and make sure that you are using the right GPU:
```
nvidia-smi
```
## Other useful tips when working on rosenberg

* Move a folder from your local station to rosenberg when you are in rosenberg (e.g. copy training dataset to rosenberg):
```
scp -r your_username@your_station.neuro.polymtl.ca:PATH_OF_FOLDER_IN_ROSENBERG /Users/alzaia/

```
* Move a folder from rosenberg to your local station (e.g. copy trained model to your local station):
```
TODO
```

# copy model folder from coltrane to helios when you are in helios-----------------------------------------------------------------------

scp -r alzaia@coltrane.neuro.polymtl.ca:/Users/alzaia/axondeepseg/models/mp_d4_c2_k3_p10-10-1 /axondeepseg/models/







