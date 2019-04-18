![Cosmonium](https://github.com/cosmonium/cosmonium/wiki/images/cosmonium.png)

Cosmonium is a 3D astronomy and space exploration program. 

## Requirements

Cosmonium runs on Windows, Linux or MacOS machine with a graphic card supporting OpenGL 3.0 or better (OpenGL 4.5 is recommended).

## Installation 

### From binary

Download the package for your platform from here : https://github.com/cosmonium/cosmonium/releases

### From source

Clone this repository :

    git clone --recursive https://github.com/cosmonium/cosmonium.git

Install dependencies :

Cosmonium requires Panda3D version 1.10.2 or greater, you can install it manually or use pip :

    cd cosmonium
    pip install -r requirements.txt

## Usage

### Launch 

Using Cosmonium data :

    cd cosmonium
    ./main.py

Using Celestia data :

    cd cosmonium
    ./main.py --celestia

### User interface

Cosmonium user interface is heavily based on Celestia, most of the command and keyboard shortcuts work the same. See the [[Control]] page for an exhaustive list.

### Features

Cosmonium is still in its infancy, but it is already usable to explore the planets and the moons of our solar system and the neighbour stars. See the [[features]] page for a complete list.

## License 

Cosmonium is (C) 2018-2019 LD. 

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details, which you should have received along with this program. If not, request a copy from: Free Software Foundation, Inc. 59 Temple Place - Suite 330 Boston, MA 02111-1307 USA.

Cosmonium uses several third-party libraries which are subject to their own licenses,  see [Third-Party.md](Third-Party.md) for the complete list.

Cosmonium data (textures, models, orbital elements,..) come from many sources. Their respective copyright holder, license and reference are available in the info panel of the displayed object and in the related yaml file.