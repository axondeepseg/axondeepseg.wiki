Note : These instructions were tested with the PyCharm IDE.
* Open your IDE and load your conda environment.
* Once the ads_plugin has been loaded into FSLeyes, locate where the `ads_plugin.py` file is stored within the fsleyes configuration files. By default, these files are hidden from the graphical interface of your OS, but they can be accessed with a terminal.
  * On Linux, the `ads_plugin.py` file is stored in `home/(username)/.config/fsleyes/plugins`
  * (**Need confirmation**) On Mac, the `ads_plugin.py` file is stored `usr/.fleyes/plugins`
* Open the `ads_plugin.py` file you just found in your IDE. You can place breakpoints inside this file.
* Locate the `__main__.py` file. This file can be ran to launch FSLeyes.
  * It is usually found in `miniconda/envs/(your_environment_name)/lib/python3.6/site-packages/fsleyes`
* Open the `__main__.py` file you juste found in your IDE.
* Run the `__main__.py` file in debug mode.
* Go to `Settings -> Ortho View -> ADScontrol`
* If you try to use the plugin now, the execution should break at the breakpoints you added in the `ads_plugin.py` file.
