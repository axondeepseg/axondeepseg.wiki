# TL; DR
Use [pathlib.Path](https://docs.python.org/3/library/pathlib.html).

# Path Handling
The old way to handle path is by using `os.path` from the `os` module. The problem is that path objects are still string objects and it's cumbersome to deal with the different OS syntaxes for paths (Windows, Posix, etc.) or extracting the file's name from the directory path. To overcome those issues, we use the `pathlib` library. 
`pathlib` treats paths as objects and will automatically adapt the path syntax to the OS on which the program is running.

# General Conventions
Paths are a very important notion when coding. We read, load, save, and log information, parameters, and results through files that are stored or saved on the current machine. When coding or modifying AxonDeepSeg, paths variables should be easy to recognize because common errors such as: `FileNotFound`, `FileAlreadyExists`, and so on. Those runtime errors can be solved by modifying a path variable somewhere in the code. Therefore path should be easy to find with a search program.
We recommend that:
***
**Rule: path variables must have the word `path` within their name. For instance: `image_folder_path` or `path_to_model`.**
***

## Absolute versus relative path
According to Wikipedia [1](https://en.wikipedia.org/wiki/Path_(computing)): 
> An absolute or full path points to the same location in a file system, regardless of the current working directory. To do that, it must include the root directory.
> By contrast, a relative path starts from some given working directory, avoiding the need to provide the full absolute path.
This might be handy when trying to understand `pathlib` methods.

# Why `pathlib`?
Here's a quick article that compares bad, old, and better habits for handing paths for python 3: [link here](https://medium.com/@ageitgey/python-3-quick-tip-the-easy-way-to-deal-with-file-paths-on-windows-mac-and-linux-11a072b58d5f).

To summarize, `pathlib` is easier because you don't need to care about which OS on which AxonDeepSeg is going to run. It's prettier because it provides meaningful methods and overloads some operators (i.e., "/") and therefore your need less syntax to operate on paths. It's also powerful and direct, look at the `resolve()`, `glob()`, `match()` methods, or also the `stem` attribute (details provided in the official [documentation](https://docs.python.org/3/library/pathlib.html).

## `pathlib` is not `os`
`pathlib` covers most of the functionalities of `os.path` and offers even more. Yet, `pathlib` is not `os`. For instance, there is no method to change the current directory or get the OS's name, we still need to use `os.chdir()` and `os.name`.
   
# Common operation for AxonDeepSeg
Here's some code we used for AxonDeepSeg

* `path = "/home/img.png"` is now `path = Path("/home") / "img.png"`
* Get current file absolute path: `file_path = Path(__file__).resolve().parent`
* Separate all elements of a path and return a list: `p = a_path.parts` (instead of `a_path.split(os.sep)`)
* Convert Path object to string: `str(Path(“.”))`
* List files and folders in a directory: `a_path.itertools()` or `a_path.rglob("*.py")`
* Get extension : a_path.suffix, get filename without extension : `a_path.stem`
* Regex: `a_path.match(“.png”)`
* Test if the path is a directory and it exists: `a_path.is_dir()`
* Delete a file: `path_to_a_file.unlink()`

**NB:** To delete a directory tree we still need to use `shutil.rmtree(pathdir)`


