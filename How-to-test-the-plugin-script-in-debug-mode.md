Note : These instructions were tested with the PyCharm IDE.
* Open your IDE and load your conda environment.
* After you select the ads_plugin.py into FSLeyes, a copy is made under the config folder of FSLeyes. The location is as follows:
  * OSX: `~/.fsleyes/plugins/ads_plugin.py`
  * Linux: `~/.config/fsleyes/plugins`
* Open the `ads_plugin.py` file you just found in your IDE. You can place breakpoints inside this file.
* Locate the `__main__.py` file. This file can be ran to launch FSLeyes.
  * It is usually found in `miniconda/envs/(your_environment_name)/lib/python3.6/site-packages/fsleyes`
* Open the `__main__.py` file you juste found in your IDE.
* Run the `__main__.py` file in debug mode.
* Go to `Settings -> Ortho View -> ADScontrol`
* If you try to use the plugin now, the execution should break at the breakpoints you added in the `ads_plugin.py` file.
