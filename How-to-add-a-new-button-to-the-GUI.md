* Open the `ads_plugin.py` file:
  * If you want to debug the adding/positioning of the buttons, edit the file which is copied under the fsleyes config folder (see above)
  * Once you are happy with the buttons arrangement, overwrite the content of the file into the `ads_plugin.py` located in the ADS github repository.
* The buttons are declared and added to the GUI in the `__init__` method. To add another button, you simply need to declare it, link a method that will be called once the button is pressed and add it to the boxSizer (`sizer_h`). 
* Here is an example :
```
exemple_button = wx.Button(self, label="Exemple button") # Declare the button
exemple_button.Bind(wx.EVT_BUTTON, self.on_exemple_button) # Link the button to a method. In this case, the on_exemple_button method will be called if the button is pressed 
exemple_button.SetToolTip(wx.ToolTip("This is an exemple button")) # Add a tooltip to the button. This is optional.
sizer_h.Add(exemple_button, flag=wx.SHAPED, proportion=1) # Add the button to the boxSizer
```
* For more information, refer to the [wxPython documentation](https://wxpython.org/).