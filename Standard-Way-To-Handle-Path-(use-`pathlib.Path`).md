# Path Handling
The old way to handle path is by using `os.path` from the `os` module. The problem is that path object are still string and it's a little bit cumbersome to deal with the different OS syntaxes for paths (Windows, Posix, etc.). To overcome those issues, we use the `pathlib` library. `pathlib` treats paths as object and will automatically adapt the path syntax to the OS on which the program is running.

# General Conventions
Path is a very important concept when coding. We read, load, save, and log information, parameters, and results through files save on the current machine. Therefore, AxonDeepSeg needs to interact with the filesystem of the current machine. When coding or modifying AxonDeepSeg, paths variables should be easy to recognize because common errors, such as `FileNotFound`, `FileAlreadyExists`, and so on, can be solved by modifying a path variable. Therefore, we recommend that:
***
**Rule 1: path variables must have the word `path` within their name. For instance: `image_folder_path` or `path_to_model`.**
***

## Absolute versus relative path
According to Wikipedia [1](https://en.wikipedia.org/wiki/Path_(computing)): 
> An absolute or full path points to the same location in a file system, regardless of the current working directory. To do that, it must include the root directory.
> By contrast, a relative path starts from some given working directory, avoiding the need to provide the full absolute path.
This might be handy when trying to understand `pathlib` methods.

# Why `pathlib`?
Here's a quick article that compares bad, old, and better habits for handing paths for python 3: [link here](https://medium.com/@ageitgey/python-3-quick-tip-the-easy-way-to-deal-with-file-paths-on-windows-mac-and-linux-11a072b58d5f).

To summarize, `pathlib` is easier because you don't need to care about which OS the code is going to run. It's prettier because it overload some operators ("/") so when you need less to declare variables. It's powerful because it implements a lot of methods to deal with path such as `resolve()`, `glob()`, `match()`, or also the `stem` attribute (for more details, read the official [documentation](https://docs.python.org/3/library/pathlib.html).



