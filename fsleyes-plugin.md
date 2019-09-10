## How to test the plugin script in debug mode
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

## How to add a new button to the GUI
* Open the `ads_plugin.py` file:
  * If you want to debug the adding/positioning of the buttons, edit the file which is copied under the fsleyes config folder (see above)
  * Once you are happy with the buttons arrangement, overwrite the content of the file into the `ads_plugin.py` located in the ADS github repository.
* The buttons are declared and added to the GUI in the `__init__` method. To add another button, you simply need to declare it, link a method that will be called once the button is pressed and add it to the boxSizer (`sizer_h`). 
* Here is an example :
```
example_button = wx.Button(self, label="Example button") # Declare the button
example_button.Bind(wx.EVT_BUTTON, self.on_example_button) # Link the button to a method. In this case, the on_example_button method will be called if the button is pressed 
example_button.SetToolTip(wx.ToolTip("This is an example button")) # Add a tooltip to the button. This is optional.
sizer_h.Add(example_button, flag=wx.SHAPED, proportion=1) # Add the button to the boxSizer
```
* For more information, refer to the [wxPython documentation](https://wxpython.org/).

## Updating the plugin version
Everytime the file `ads_plugin.py` is updated, the `VERSION` variable needs to be changed, according to convention: MAJOR.MINOR.PATCH.