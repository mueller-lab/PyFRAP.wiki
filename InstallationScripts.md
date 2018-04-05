## Installing PyFRAP (short version) <a name="short"></a>

We provide PyFRAP installation scripts for the three major operating systems Linux, OSX, and Windows. This section describes how to install PyFRAP using these scripts. This assumes that your computer does not have any specific python installations running. Moreover, it will automatically download Gmsh. Note that the installation can take a while depending on the download speed. 

It is important to execute the following steps exactly as described to guarantee a working PyFRAP installation. 

### Linux

This describes how to install PyFRAP on Debian-based operating systems such as Ubuntu. Linux generally already comes with a Python installation, and it is therefore not necessary to install Anaconda. The following instructions only work with a native Python installation.

1. [Download](../archive/master.zip) and unzip PyFRAP to your computer.
2. Open a terminal and navigate to the folder containing PyFRAP.
3. Type

```bash
sudo ./install_linux.sh
```

4. Type

```bash
./runPyFRAP.sh
```	
	
### OSX

Even though OSX comes with a Python installation, we highly recommend using Anaconda instead. The following instructions only work with Anaconda. 

1. Install the Java Development Kit (download jdk-8u161-macosx-x64.dmg from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html; double-click on the downloaded jjdk-8u161-macosx-x64.dmg for installation).
2. Install Anaconda version 4.4.0 to obtain Python 2.7 (download Anaconda2-4.4.0-MacOSX-x86_64.pkg from https://repo.continuum.io/archive/; double-click on the downloaded Anaconda2-4.4.0-MacOSX-x86_64.pkg for installation).
3. If you have not yet accepted the Xcode license agreement on your computer, open a terminal (can be found in Applications/Utilities/Terminal) and type
```bash
sudo xcodebuild -license accept
```	
4. Type your administrator password and hit enter.
5. [Download](../archive/master.zip) and unzip PyFRAP to your computer.
6. In Finder, navigate to your PyFRAP folder.
7. Simultaneously press *Control* and click on *install_osx.command* to open (this allows running apps from anywhere; see [here](https://support.apple.com/kb/ph18657?locale=en_US)).
8. Run PyFRAP by simultaneously pressing *Control* and clicking *runPyFRAP.command* to open (this allows running apps from anywhere; see [here](https://support.apple.com/kb/ph18657?locale=en_US)).
6. You can now run PyFRAP and analyze FRAP experiments. A tutorial on how to use PyFRAP's GUI to do so can be found [here](FirstSteps).

Optional: If you want to use some of PyFRAP's more complicated meshing options, you will need to install openscad. 

10. Download and install openscad from [here](http://www.openscad.org/downloads.html).
11. In PyFRAP, go to settings and adjust the path (*FolderContainingPyFRAP\pyfrp\executables\openscad\openscad.app*).

### Windows

In order for PyFRAP to run properly, you must ensure during the installation of all components to only select file paths that do not contain any spaces. A good directory for installation compatible with proper running of PyFRAP is *C:\FRAP* 

1. Install the Java Development Kit (for 64-bit systems: download jdk-8u161-windows-x64.exe from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html; double-click on the downloaded jdk-8u161-windows-x64.exe for installation).
2. Install Anaconda version 4.4.0 to obtain Python 2.7 (download Anaconda2-4.4.0-Windows-x86_64.exe from https://repo.continuum.io/archive/; double-click on the downloaded Anaconda2-4.4.0-Windows-x86_64.exe for installation; in the Advanced Installation Options, check the *Add Anaconda to my PATH environment variable* option).
3. Download the Microsoft Visual C++ Compiler for Python 2.7 from https://www.microsoft.com/en-us/download/details.aspx?id=44266 and install the program.
4. [Download](../archive/master.zip) and unzip PyFRAP to your computer.
5. In explorer, navigate to your PyFRAP folder.
6. Double-click on *install_win.bat*.
7. Run PyFRAP by double-clicking *runPyFRAP.bat*.
8. You can now run PyFRAP and analyze FRAP experiments. A tutorial on how to use PyFRAP's GUI to do so can be found [here](FirstSteps) .
	
Optional: If you want to use some of PyFRAP's more complicated meshing options, you will need to install openscad. 

9. Download and install openscad from [here](http://www.openscad.org/downloads.html).
10. In PyFRAP, go to settings and adjust the path (*FolderContainingPyFRAP\pyfrp\executables\openscad\openscad.exe*).
