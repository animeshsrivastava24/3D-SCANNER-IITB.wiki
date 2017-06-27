# This Wiki Section is designed to explain the code in the file -[ValueSelected.py](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/master/ValueSelected.py)
## Tkinter: Python GUI used to create windows
Tkinter is used as the Python GUI toolkit in our code. Tk is an open source multiplatform widget toolkit that is used by many different languages for building GUI Program.Tkinter interface is implemented as a Python module which is just a wrapper around a C extension that uses Tcl/Tk libraries.
**How to install Tkinter in Python?**
Press open your terminal using Ctrl+Alt+t
***
`$ sudo apt-get install python-tk`
Thread: [How to install Tkinter](https://stackoverflow.com/questions/26702119/installing-tkinter-on-ubuntu-14-04)
***
The packages imported in the file are-
Tkinter,[ImageTk](http://pillow.readthedocs.io/en/3.1.x/reference/ImageTk.html)
***
* The ImageTk module contains support to create and modify Tkinter BitmapImage and PhotoImage objects from PIL images.
*  class PIL.ImageTk.PhotoImage(image=None, size=None, **kw) -> A Tkinter-compatible photo image. This can be used everywhere Tkinter expects an image object. If the image is an RGBA image, pixels having alpha 0 are treated as transparent. The constructor takes either a PIL image, or a mode and a size. Alternatively, you can use the file or data options to initialize the photo image object.
***
A [ComboBox](#) combines an entry with a list of choices available to the user. This lets them either choose from a set of values you've provided (e.g. typical settings), but also put in their own value (e.g. for less common cases you don't want to include in the list).
![Combobox](http://www.tkdocs.com/images/w_combobox_all.png).

