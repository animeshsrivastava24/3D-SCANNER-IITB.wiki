[Open-source project release checklist](http://radek.io/2015/11/23/release-checklist/)
# What should I know before I get started?
## 3D-SCANNER and Packages
***
A 3D scanner is a device that analyses a real-world object or environment to collect data on its shape and       possibly its appearance (e.g. colour). The collected data can then be used to construct digital three-dimensional models.So to start with 3D Scanner you just need to have the knowledge of following technologies & some packages.
***
[Packages](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/wiki/II.-Software-Version-Requirement)

### 1.Python
You just need to know the Python GUI Programming.you can learn it from here 
[PythonGUI](https://www.tutorialspoint.com/python/python_gui_programming.htm)
### 2.PyOpenGl
PyOpenGL is the most common cross platform Python binding to OpenGL and related APIs.To know more about it 
[Pyopengl](http://pyopengl.sourceforge.net)
### 3.OpenCV 3.2.0
To start with OPenCV just read a documentation [OpenCV](http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_setup/py_intro/py_intro.html)
### 4. Numpy 
NumPy is the fundamental package for scientific computing with Python.Besides its obvious scientific uses, NumPy can also be used as an efficient multi-dimensional container of generic data. Arbitrary data-types can be defined. This allows NumPy to seamlessly and speedily integrate with a wide variety of databases.NumPy is licensed under the BSD license, enabling reuse with few restrictions. [Numpy](http://www.numpy.org)
### 5.Matplotlib 
matplotlib is a plotting library for the Python programming language and its numerical mathematics extension NumPy. It provides an object-oriented API for embedding plots into applications using general-purpose GUI toolkits like Tkinter, wxPython, Qt, or GTK+.To know more about it check [Matplotlib](https://pythonprogramming.net/matplotlib-python-3-basics-tutorial/)
### 6. Pygame
Pygame is a cross-platform set of Python modules designed for writing video games. It includes computer graphics and sound libraries designed to be used with the Python programming language.Learn [Pygame](https://www.pygame.org/wiki/tutorials)
### 7.Python Imaging Library
Python Imaging Library (abbreviated as PIL) (in newer versions known as Pillow) is a free library for the Python programming language that adds support for opening, manipulating, and saving many different image file formats. It is available for Windows, Mac OS X and Linux. [PIL](http://effbot.org/imagingbook/pil-index.htm)
### 8.Pyserial
PySerial is a library which provides support for serial connections ("RS-232") over a variety of different devices. 
[Pyserial](https://media.readthedocs.org/pdf/pyserial/latest/pyserial.pdf)

## 3D-SCANNER Design Decisions
# How Can I Contribute?
Firstly you need a local fork of the the project, so go ahead and press the "fork" button in GitHub. This will create a copy of the repository in your own GitHub account and you'll see a note that it's been forked underneath the project name:
***
yourname/3D-SCANNER
***
Now you need a copy locally, so find the "SSH clone URL" in the right hand column and use that to clone locally using a terminal:
***
$ git clone git@github.com:yourname/3D-SCANNER.git
***
Change into the new project's directory:

$ cd 3D-SCANNER

Finally, in this stage, you need to set up a new remote that points to the original project so that you can grab any changes and bring them into your local copy. Firstly clock on the link to the original repository – it's labeled "Forked from" at the top of the GitHub page. This takes you back to the projects main GitHub page, so you can find the "SSH clone URL" and use it to create the new remote, which we'll call upstream.

$ git remote add upstream git@github.com:zendframework/3D-SCANNER.git
You now have two remotes for this project on disk:

    origin which points to your GitHub fork of the project. You can read and write to this remote.
    upstream which points to the main project's GitHub repository. You can only read from this remote.
### Branch!

The number one rule is to put each piece of work on its own branch. If the project is using git-flow, then it will have both a master and a develop branch.
For more details follow this link: [beginner'sGuide](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/)

### Reporting Bugs
Issues can be used to keep track of bugs, enhancements, or other requests.Any GitHub user can create an issue in a public repository where issues have not been disabled.
     On GitHub, navigate to the main page of the repository.
     Issues tab Under your repository name, click Issues.
     New Issues buttonClick New issue.
     A Sample issue Type a title and description for your issue.
If you're a project maintainer, you can assign the issue to someone, add it to a project board, associate it with a milestone, or apply a label.
When you're finished, click Submit new issue.

### Suggesting Enhancements
### Your First Code Contribution
### Pull Requests
***
On GitHub, navigate to the main page of the repository.

Branch dropdown menuIn the "Branch" menu, choose the branch that contains your commits.

Pull Request buttonTo the right of the Branch menu, click New pull request.

Drop-down menus for choosing the base and compare branchesUse the base branch dropdown menu to select the branch you'd like to merge your changes into, then use the compare branch drop-down menu to choose the topic branch you made your changes in.

Pull request title and description fields Type a title and description for your pull request.
Create pull request button Click Create pull request
***
For more help follow this link: [PullRequest](https://help.github.com/articles/creating-a-pull-request/)
# Styleguides

    Git Commit Messages
    Documentation Styleguide

# Additional Notes

    Issue and Pull Request Labels
