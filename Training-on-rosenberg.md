##  Connect to rosenberg
```
ssh your_username@rosenberg.neuro.polymtl.ca
```

## Work with Jupyter notebooks on rosenberg
Launch the jupyter notebook on rosenberg:
```
ipython notebook --no-browser --port=8889
```
On your local station, establish a ssh tunnel to display the rosenberg notebook on your station:
```
ssh -N -f -L localhost:8889:localhost:8889 your_username@rosenberg.neuro.polymtl.ca
```
Then, on your station, paste the localhost link with the right port on a web server:
```
http://localhost:8889/
```
Note: if it asks for a password or token to connect (for security issues), configure a password on rosenberg by using the following command:
```
jupyter notebook password
```
Then, use that password to access the localhost on your station.

