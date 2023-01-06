This guideline shows how to use ADS on NeuroPoly's GPU Clusters (**bireli**, **rosenberg** or **romane**).

Additional information can be found in [GPU Clusters documentation](https://intranet.neuro.polymtl.ca/computing-resources/neuropoly/gpus.html) in NeuroPoly Lab Manual.

##  How to connect to the cluster
```
ssh your_username@cluster_name.neuro.polymtl.ca
```

##  How to use AxonDeepSeg with GPU support

* Refer to [AxonDeepSeg's documentation](https://axondeepseg.readthedocs.io/en/latest/documentation.html#installation) to install ADS. The GPU compatible version of the software is installed automatically.

## How to work with Jupyter notebooks

* GPU Clusters don't have a graphical interface, which means that Jupyter notebooks that you launch cannot be directly visualized. You will need to display them in your local station instead.

* Launch a jupyter notebook on the cluster:
```
jupyter notebook --no-browser --port=8889
```
* On your local station, establish an SSH tunnel to display the cluster notebook on your station:
```
ssh -N -f -L localhost:8889:localhost:8889 your_username@cluster_name.neuro.polymtl.ca
```
* Then, on your station, paste the localhost link with the right port on a web server:
```
http://localhost:8889/
```
* Note: if it asks for a password or token to connect (for security issues), configure a password on the cluster by using the following command:
```
jupyter notebook password
```
* You can then relaunch the notebook and use that password to access it on the local station.
Then, use that password to access the localhost on your station.

## How to work with FSLeyes

You can use _X-forwarding_ to open the FSLeyes GUI on your computer display by adding the `-X` flag when you connect in `ssh`:
```
ssh -X your_username@cluster_name.neuro.polymtl.ca
```
Note that the display will be _very_ slow and should only be used for testing FSLeyes with GPUs.


##  How to select a specific GPU

Bireli has 2 GPUs (IDs: 0-1), Rosenberg has 8 GPUs (IDs: 0-7) and Romane has 4 GPUs (IDs: 0-3).
* When segmenting using the [CLI](https://axondeepseg.readthedocs.io/en/latest/documentation.html#syntax), you can use the `--gpu-id` flag to select which GPU to use. 
* When using FSLeyes, you can select the GPU to use in the `Settings` menu.
* When using jupyter notebooks, you have to specify the GPU by using the `CUDA_VISIBLE_DEVICES` variable. For example, to train on GPU 0, you can run the following line:
```
CUDA_VISIBLE_DEVICES=0 jupyter notebook --no-browser --port=8889
```
In all cases, make sure you book that GPU in the computer resources calendar before.

##  How to check the status of GPUs

* You can use the following command to check the status of the GPUs and make sure that you are using the right GPU:
```
nvidia-smi
```

* You can also watch the GPU usage in real time using the following command:
```
watch -n 1 -d nvidia-smi
```

## Other useful tips when working on GPU Clusters

* Move a folder from your local station to the cluster when you are in the cluster (e.g. copy training dataset to cluster):
```
scp -r your_username@your_station.neuro.polymtl.ca:SRC_FOLDER_PATH_IN_YOUR_STATION DEST_FOLDER_PATH_IN_CLUSTER
```
* Move a folder from the cluster to your local station when you are in your local station (e.g. copy trained model to your local station):
```
scp -r your_username@cluster_name.neuro.polymtl.ca:SRC_FOLDER_PATH_IN_CLUSTER DEST_FOLDER_PATH_IN_YOUR_STATION
```
