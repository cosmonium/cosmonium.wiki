# Build instructions

Cosmonium is mainly written in Python, but the time critical code sections are written in C++, and so requires compilation.

Note that a fallback Python implementation is provided in case the native code can not be compiled. However the performance are low and not all the functionalities are available.

### Panda3D SDK

Cosmonium requires Panda3D SDK, preferably compiled with double precision floating point support. (A vanilla single presicion SDK is supported but you will encounter some artifacts due to the limited precision).

You can either:

* Compile your own version of the Panda3D SDK, the instructions are given below.
* On Windows or macOS, Use a precompiled Panda3D SDK with double precision support from https://github.com/cosmonium/panda3d/releases
* Use an official Panda3D SDK from https://www.panda3d.org
 
## Windows

### Build environment

In order to build Cosmonium on Windows, you need the following tools installed :

* [Visual Studio 2015 C++](https://visualstudio.microsoft.com/vs/older-downloads/) (Unless you have rebuilt your own version of Panda3D using another version of VS)
* [CMake](https://cmake.org/download/)
* MinGW-64 (The prepackaged MSYS2 is the easiest to install : https://www.msys2.org/)
* [NSIS](https://sourceforge.net/projects/nsis/) (Optional)
* git, make, gettext

The last tools can be installed in a MSYS2 terminal using the following command

    pacman -S git make gettext

### Install Panda3D

Run the Panda3D installer and install Panda3D to it's default location (C:\Panda3D-1.10.7-x64)

Download the Panda3D third-party tools from https://www.panda3d.org/download/panda3d-1.10.7/panda3d-1.10.7-tools-win64.zip, extract it and move the folder thirdparty into C:\Panda3D-1.10.7-x64

### Fetch the source

1. Clone the repository and the linked repositories :

    git clone --recursive https://github.com/cosmonium/cosmonium.git

### Install dependencies

Inside the cosmonium directory run the following command to install the Python dependencies :

    C:\Panda3D-1.10.7-x64\python\python.exe -m pip install -r requirements.txt

### Build

Once all the dependencies have been installed, just run the following command in the toplever directory of Cosmonium :

    make

This should build the C++ engine of Cosmonium and the localized files.

### Run from source

If the build is successful, you can launch Cosmonium from the source :

    C:\Panda3D-1.10.7-x64\python\python.exe main.py

### Package

To create a standalone application, use the following command :

    make bapp RELEASE=1

To create an installer, use the following command :

    make bdist RELEASE=1

(Note, this requires the Panda3D SDK build for Cosmonium)

## Linux

### Build environment

In order to build Cosmonium on Linux, you need the following packages installed (The list is probably non exhaustive) :

    sudo apt-get install build-essential cmake python3-dev libeigen3-dev

### Install Panda3D

Due to the number of Linux distributions, it's not possible to have a double precision build for all of them.
So, one must either build Panda3D specifically or use a single precision build.

### Fetch the source

1. Clone the repository and the linked repositories :

    git clone --recursive https://github.com/cosmonium/cosmonium.git

### Install dependencies

Inside the cosmonium directory run the following command to install the Python dependencies :

    pip3 install -r requirements.txt

### Build

Once all the dependencies have been installed, just run the following command in the toplever directory of Cosmonium :

    make

This should build the C++ engine of Cosmonium and the localized files.

### Run from source

If the build is successful, you can launch Cosmonium from the source :

    python3 main.py

### Package

Creating a package requires docker and a manylinux1 container.

To create a standalone application, use the following command :

    make bapp RELEASE=1

To create an installer, use the following command :

    make bdist RELEASE=1

## MacOS

### Build environment

In order to build Cosmonium on macOS, you need :

* [Homebrew](https://brew.sh/)
* macOS SDK 10.9 (Unless you have build your own version of Panda3D using another SDK)

The macOS SDK 10.9 must be extracted from [XCode 6.4](https://developer.apple.com/devcenter/download.action?path=/Developer_Tools/Xcode_6.4/Xcode_6.4.dmg)
and installed into /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs

From Homebrew install Python 3.7 :

    brew install python@3.7

### Install Panda3D

Install Panda3D using the downloaded or build installer

### Fetch the source

1. Clone the repository and the linked repositories :

    git clone --recursive https://github.com/cosmonium/cosmonium.git

### Install dependencies

Inside the cosmonium directory run the following command to install the Python dependencies :

    pip3.7 install -r requirements.txt

### Build

Once all the dependencies have been installed, just run the following command in the toplever directory of Cosmonium :

    make

This should build the C++ engine of Cosmonium and the localized files.

### Run from source

If the build is successful, you can launch Cosmonium from the source :

    python3.7 main.py

### Package

To create a standalone application, use the following command :

    make bapp RELEASE=1

To create an installer, use the following command :

    make bdist RELEASE=1

## Panda3D build instructions

Cosmonium recommend a version of Panda3D SDK compiled with double precision float as default float type.

See https://github.com/panda3d/panda3d for a more comprehensive description on how to build Panda3D.

### Linux

    python3 makepanda/makepanda.py --everything --no-gles --no-gles2 --no-egl --use-sse2 --threads=4 --optimize=4 --override STDFLOAT_DOUBLE=1 --wheel --version $VERSION --installer --lzma

### Windows

    thirdparty/win-python3.7-x64/python.exe makepanda/makepanda.py --everything --arch=amd64 --msvc-version=14 --windows-sdk=7.1 --no-eigen --use-sse2 --threads=4 --optimize=4 --override STDFLOAT_DOUBLE=1 --wheel --installer --lzma

### macOS

    /usr/local/opt/python@3.7/bin/python3 makepanda/makepanda.py --python-incdir /usr/local/Cellar/python/3.7.5/Frameworks/Python.framework/Versions/3.7/include --python-libdir /usr/local/Cellar/python/3.7.5/Frameworks/Python.framework/Versions/3.7/lib --osxtarget=10.9 --everything --use-sse2 --threads=4 --optimize=4 --override STDFLOAT_DOUBLE=1 --wheel --version $VERSION --installer
