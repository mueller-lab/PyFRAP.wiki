## Installing PyFRAP (advanced version) <a name="long"></a>

If you have *setuptools* installed, you can install PyFRAP via:

	python setup.py install --user
	
We highly recommend installing with the *--user* option, since PyFRAP needs to read/write data files in the installation folder. 
In some cases, this might lead to file permission issues. 

### Installing external packages automatically

PyFRAP installation can automatically download and install Gmsh and Fiji when executing *setup.py* and automatically link the two executables with
PyFRAP. For this to work, you need to install [*wget*](https://pypi.python.org/pypi/wget). To install *wget*, type

	pip install wget
	
or if you use the *Ananconda* distribution

	conda install pywget

#### Obtaining Gmsh   <a name="Gmsh"></a>

PyFRAP relies heavily on [Gmsh](http://gmsh.info/) for its generation of finite element meshes that are used for PDE 
simulations. If you want Gmsh to be installed automatically, expand your installation command by the *--gmsh* flag:

	python setup.py install --user --gmsh

#### Obtaining Fiji   <a name="Fiji"></a>

[Fiji](http://www.fiji.sc/) is a image processing package wrapping *ImageJ* with tons of useful plugins and scripts. PyFRAP uses it 
mostly to handle microscope image formats. If you want Fiji to be installed with PyFRAP automatically, expand your installation command by the *--gmsh* flag:

	python setup.py install --user --fiji

#### Want to know more?

If you are interested about details of the `setup.py` and want to learn more about all the options, check out the PyFRAP `setup.py` 
[API](http://pyfrap.readthedocs.org/en/latest/setup.html) .
	
## Manual installation of packages in custom build <a name="custom"></a>

PyFRAP relies on a bunch of non-standard python packages. Here we describe how to install them for all three major OSs.

### Linux

Generally, all Linux distributions come with a proper installation of Python2.7, so installing it will not be required.
If you are using a Debian-based Linux distribution such as Ubuntu, most of the packages that PyFRAP requires are in the package
manager. So to install them, type (you will need *sudo* rights):
	
	sudo apt-get install python-numpy
	sudo apt-get install python-scipy
	sudo apt-get install python-matplotlib
	sudo apt-get install python-qt4
	sudo apt-get install python-skimage
	sudo apt-get install python-vtk
	
Installation instruction for all remaining packages can be found [here](#necessary).	
	
### OSX	
	
Even though OSX comes with a native Python2.7 installation, we do not recommend using it. Either use *Anaconda* , see [here](Installation#Python) ,
or *homebrew*, a great package manager for OSX. A good installation guide for Python via *homebrew* can be found 
[here](http://docs.python-guide.org/en/latest/starting/install/osx/). 

Having installed *homebrew* and Python, check if you installed Python properly (that means that you added your new Python to PATH and
restarted your terminal) by typing

	which python

Your output should be
	
	/usr/local/bin/python

Now we can install all other packages using either homebrew or pip. 

#### PyQT

For PyFRAP's GUI, download and install PyQT4 and SIP by typing into the Terminal
	
	brew install sip
	brew install pyqt
	brew linkapps

#### Numpy / Scipy	
	
Numpy is the main numerical python library. Download and install it by typing into the Terminal
	
	pip install cython
	pip install nose
	brew install numpy 
	brew link numpy

Sometimes NumPy can also be found by typing into the Terminal

	brew install homebrew/python/numpy
	brew link numpy

Download and install SciPy by typing into the Terminal

	pip install scipy

or 

	brew install scipy

#### Matplotlib	
	
Download and install Matplotlib by typing into the Terminal

	pip install python-dateutil
	pip install pyparsing 
	brew install matplotlib

#### Pysparse

For a better performance during the FRAP simulations we recommend using the *pysparse* package. Currently it seems that this package
is corrupted in pip (might change in the next update), so building it from source is necessary. To do so, go [here](http://sourceforge.net/projects/pysparse/) and download the 
latest version of pysparse. Unpack the downloaded file and go to the folder containing the unpacked files by typing

	cd path/to/unpacked_files
Build the pyparse package by typing 
	python setup.py install

Installation instructions for all additionally necessary packages can be found [here](#necessary)

#### Vtk

If you are using *Anaconda*, you should look [here](#vtk). If not, use

	brew install --with-python --with-qt vtk7

### Windows	

Windows is not shipped with any version of Python2.7. Hence you must install it either using [Anaconda](Installation#Python) (recommended), or
install Python and all packages manually. Most of the packages come with installers, however some packages might need some powershell
commands. Here we guide you through the most basic steps:

#### Python

Download and install the current version of [Python 2.7x](https://www.python.org/download/releases/).

#### PyQT

Download and install the current version of [*PyQt4*](http://www.riverbankcomputing.co.uk/software/pyqt/download).
The Windows installer will also install the required package SIP an all necessary QT libraries.

#### Scipy-stack

Download and install the current version of [*scipy-stack*](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy-stack). 
*scipy-stack* includes important Python packages such as nose, numpy, scipy and matplotlib. If you want to install the
packages separately because there is no suitable installation binary of *scipy-stack* available, you can use the
following links. However, we recommend using *scipy-stack*:

- [Numpy](http://sourceforge.net/projects/numpy/files/NumPy/) if you are running a 32bit system, or 
   [here](http://www.kfd.uci.edu/~gohlke/pythonlibs/) for a 64 bit system. 
- [Scipy](http://sourceforge.net/projects/scipy/files/scipy/)
- [Matplotlib](http://matplotlib.org/downloads.html)
- [Nose](https://nose.readthedocs.org/en/latest/)
- [Ipython](https://github.com/ipython/ipython/releases)

All packages on [http://www.lfd.uci.edu/~gohlke/pythonlibs](http://www.lfd.uci.edu/~gohlke/pythonlibs) are provided as
wheel (.whl) format. To install a wheel package, type 

	pip install wheelpackage . whl

#### Scikit-image
	
Download and install the current version of [scikit-image](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scikit-image).

#### Pysparse

*Pysparse* is a Python wrapper for solvers of sparse matrices. Download it and install the current version \
of [pyparse](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pysparse). In case of a 64bit system, there is a mistake in the 
file *pysparse* package that is easy to fix. The code of the function *addAt* in the file pysparseMatrix.py needs to be changes
to:

```python
	def addAt(self, vector, id1, id2):
		import numpy as np
		id1=id1.astype(np.int32)
		id2=id2.astype(np.int32)
    
		self.matrix.update_add_at(vector, id1, id2) 
```

#### Vtk

Download and install the current version of [vtk](http://www.lfd.uci.edu/~gohlke/pythonlibs/#vtk).

## Manual installation of necessary packages <a name="necessary"></a>	

### FiPy  <a name="fipy"></a>

[*FiPy*](http://www.ctcms.nist.gov/fipy/index.html) is a Python based PDE simulation toolbox. FiPy can be found in the Python Package index ( *pip* ) and thus installed via

	pip install fipy

### Scikit image <a name="skimage"></a>

[*Scikit image*](http://scikit-image.org/) is a image manipulation library based on *scipy*. PyFRAP uses it to load image data and apply denoising and smoothening 
filters. It can be installed via

	pip install -U scikit-image

### meshio <a name="meshio"></a>

[*meshio*](https://pypi.python.org/pypi/meshio) is a neat little package being able to convert between mesh formats. PyFRAP uses it to convert Gmsh files into *.vtk* files
for mesh plots. It can be installed via

	pip install meshio

### vtk <a name="vtk"></a>

[*vtk*](http://www.vtk.org/download/) is a visualization toolkit used by PyFRAP to draw meshes. If you are using *Anaconda*, type

	conda install -c https://conda.anaconda.org/anaconda vtk

If you are not using *Anaconda*, look to the OS specific installation instructions on how to install *vtk*.


