## How to test the plugin script in debug mode

**Requirements**
* [PyCharm](https://www.jetbrains.com/pycharm/)

**Instructions**
* Clone AxonDeepSeg to a local directory and checkout your working branch.
* Create a virtual environment and install all the required dependencies.
  * **If you are using a Mac**, you will also need to install wxPython (using `pip`).
* Open FSLeyes from the command line (within your virtual environment), and load the plugin (File -> Load plugin -> Select the ads_plugin.py file in your cloned repo).
* Close FSLeyes.
* Open PyCharm.
* `Open` the cloned AxonDeepSeg folder.
* Configure PyCharm to use your virtual environment in this project.
  * `Pycharm` -> `Preferences` -> `Project: axondeepseg` -> `Project Interpreter`
  * Click the cog symbol to the far right of the line for "Project Interpreter".
  * Click `Add...`.
  * Click the `Conda Environment` tab.
  * Click `Existing environment`.
  * Click `...` to the far right of the line for "Interpreter:".
  * Browse to the bin/ folder of your conda environment. For example, in my case (MacOSX), it was located at `/Users/mathieuboudreau/anaconda3/envs/ads_fsl/bin`
  * Select `python` in the list of files in this folder.
    * **If you are using a Mac**, you will instead need to select `pythonw`. This is to use wxPython, which is needed because FSLeyes is a GUI software.
  * Click `Ok`, `Ok`, then on the initial Preferences window click `Apply`, then `Ok.`
* Open the FSLeyes `ads_plugin.py` file within your PyCharm.
  * After you select the ads_plugin.py into FSLeyes, a copy is made under the config folder of FSLeyes. The location is as follows:
    * OSX: `~/.fsleyes/plugins/ads_plugin.py`
    * Linux: `~/.config/fsleyes/plugins`
  * Note that because these are in hidden folders, you may need to find them on your operating system's native file browser and drag them into PyCharm, as PyCharm doesn't show hidden files and folders in its browser by default.
* You can place breakpoints inside this file by clicking directly to the right of the line numbers (a red circle will appear).
* Once you are ready to debug the plugin (i.e. after selecting breakpoints), open the file `CONDA_PATH/envs/ENVIRONMENT_NAME(i.e. ads_venv)/lib/python3.6/site-packages/fsleyes/__main__.py` inside PyCharm (either through the PyCharm browser or drag and dropping into it).
* Run `__main__.py` in debug mode by right clicking the `__main__.py` tab, and selecting `Debug __main__.py`
* In FSLeyes, go to `Settings -> Ortho View -> ADScontrol`.
* If you try to use the plugin now, the execution should pause at the first break point you added in the `ads_plugin.py` file.
* To go to the next break point, click the "Resume program" button (green button with a vertical line and a sideways triangle).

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