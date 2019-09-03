Note : These instructions were tested with the PyCharm IDE.
* Open your IDE and load your conda environment.
* After you select the ads_plugin.py into FSLeyes, a copy is made under the config folder of FSLeyes. The location is as follows:
  * OSX: `~/.fsleyes/plugins/ads_plugin.py`
  * Linux: `~/.config/fsleyes/plugins`
* Open this `ads_plugin.py` file within your IDE. You can place breakpoints inside this file.
* Open: `MINICONDA_PATH/envs/ENVIRONMENT_NAME(usually: ads_venv)/lib/python3.6/site-packages/fsleyes/__main__.py`
* Run `__main__.py` in debug mode.
* Go to `Settings -> Ortho View -> ADScontrol`
* If you try to use the plugin now, the execution should break at the breakpoints you added in the `ads_plugin.py` file.
