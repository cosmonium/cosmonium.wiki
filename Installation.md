## Application

### From binary

Download the package for your platform from [[Download]] and extract the content of the package file.

### From source

1. Clone the repository and the linked repositories :

    git clone --recursive https://github.com/cosmonium/cosmonium.git

1. Install dependencies :

Cosmonium requires the following dependencies Panda3D, numpy and pywin32 (Windows only). You can install them easily using pip:

    cd cosmonium
    pip install -r requirements.txt

## Extra textures

Download the HD (and optionally the UHD) package from [[Download]] and extract the content of the package file directly in the cosmonium directory.

## Usage

### From binaries

    On Windows : enter the cosmonium directory and open cosmonium.exe
    On MacOs : enter the cosmonium directory and open cosmonium.app
    On Linux : enter the cosmonium directory and execute cosmonium

### From source

    cd cosmonium
    ./main.py

The optional parameters are :

<pre>
usage: main.py [-h] [--celestia [CELESTIA]] [--common COMMON] [--main MAIN]
               [--default DEFAULT] [--extra EXTRA [EXTRA ...]]
               [script|url]

positional arguments:
  script                CEL script to run at start up
  url                   cel:// URL to open at start up

optional arguments:
  -h, --help            show this help message and exit
  --celestia [CELESTIA]
                        Load data from Celestia
  --common COMMON       Path to the file with the basic common configuration
  --main MAIN           Path to the file with the universe configuration
  --default DEFAULT     Default body to show when there is no start up script
  --extra EXTRA [EXTRA ...]
                        Extra configuration files or directories to load
</pre>

