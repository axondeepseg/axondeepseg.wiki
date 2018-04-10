## Create a virtual env for the project
```
virtualenv ads_venv
activate ads_venv/bin/activate
```
## Clone the repository
```
git clone https://github.com/neuropoly/axondeepseg.git
cd axondeepseg
```
## First time:
```
cd axondeepseg
pip install -e .
```
## When you update the repo from the remote:
```
cd axondeepseg
git pull
pip install -e .
```