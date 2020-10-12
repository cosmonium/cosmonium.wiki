## Build instructions

Cosmonium is mainly written in Python, but the time critical code sections are written in C++, and so requires compilation.

Note that a fallback Python implementation is provided in case the native code can not be compiled. However the performance are low and not all the functionalities are available.
 
### Fetch source and dependencies

1. Install dependencies

Todo

1. Clone the repository and the linked repositories :

    git clone --recursive https://github.com/cosmonium/cosmonium.git

1. Install Panda3D SDK

Cosmonium requires Panda3D SDK, preferably compiled with double precision floating point support. (A vanilla single presicion SDK is supported but you will encounter some artifacts due to the limited precision).

You can either:

* Compile your own version of the Panda3D SDK, the instructions are given below.
* Use a precompiled Panda3D SDK with double precision support
* Use an official Panda3D SDK from https://www.panda3d.org

1. Install Python dependencies :

Cosmonium requires the following dependencies ruamel.yaml, numpy cefpython3 and pywin32 (Windows only).
You can install them easily using pip:

    cd cosmonium
    pip install -r requirements.txt


### Linux

On Linux the build process is fairly simple, just go to the toplevel directory of your repository and do:

    make


### Windows

Todo

### MacOS

On macOS the build process is also fairly simple, just go to the toplevel directory of your repository and do:

    make

## Panda3D build instructions

Cosmonium recommend a version of Panda3D SDK compiled with double precision float as default float type.

Todo