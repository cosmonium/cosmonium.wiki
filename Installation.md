## Installation

### Windows

Download the installer from [[Download]] and run it.

Optionally download the HD (and the UHD) package from [here](https://github.com/cosmonium/cosmonium/wiki/Download#extra-textures) and extract the content of the texture packages directly in C:\Program Files\Cosmonium

### Linux

Download the archive from [[Download]] and extract it.

Optionally download the HD (and the UHD) package from [here](https://github.com/cosmonium/cosmonium/wiki/Download#extra-textures) and extract the content of the texture packages directly in the toplevel directory of Cosmonium

### macOS

Download the archive from [[Download]] and extract it. Move cosmonium.app into your Applications folder.

Optionally download the HD (and the UHD) package from [here](https://github.com/cosmonium/cosmonium/wiki/Download#extra-textures).
Right click on cosmonium.app and select "Open package".
Extract the content of the texture packages into Resources/

## Run

### Windows

Start the Cosmonium application from your app menu.

### Linux

Enter the cosonium folder and run `cosmonium`.

### macOS

Start cosmonium.app from your application folder.

## Command line

Cosmonium can also be run from the command line.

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

