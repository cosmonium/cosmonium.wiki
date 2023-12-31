## Version 0.2.1.1

## Bugfixes

* Critical bugfix release for Windows 10 20H2 (see https://github.com/cosmonium/cosmonium/issues/21 and https://tinyurl.com/y3dm3h86)


## Version 0.2.1

## Features

* Italian translation
* Improve editor layout
* Add overlap support for heightmap and textures
* Make heightmap scale and offset more user friendly
* Separate data interpolator and filter configurations
* Add navigation controller
* Support configuration of the home system and start body in the config file
* Add track body camera controller
* Make the ship rotation more reactive
* Rework camera controller API
* Add basic support for texture reference
* Allow override of body scale in the surface description
* Add more advanced options in the preference panel
* Separate orientation and position interpolation in autopilot
* Add basic plugin support
* Add galaxy and atmosphere in cel render flags
* Add position and anchor in cel print command
* Add setsurface cel command
* Add options in set cel command to change the ship, navigation controller or camera mode
* Add support of UTC date in cel time command

## Bugfixes

* Fix crash of editor and preference panels
* Fix bad performance due to runaway task
* Fix shadows of single planets and nested systems
* Clean up frame configuration
* Keep untranslated names for scripts
* Timed cel commands should not run when other commands are active
* Fix orbit cel command
* Load cel scripts as UTF-8 by default
* Correctly copy and update named orbits and rotations
* Fix disappearing ring shadows when switching surfaces
* Fix disappearing sphere self shadows when switching surfaces
* Use distance to surface iso distance to centre when searching for nearest body
* Use lonlat reference frame when moving on the surface

## Version 0.2.0

### Features

* PBR rendering
* Integrated Chromium browser
* Replace PyYAML by ruamel.yaml
* Optional C code for octree traversal, orbits and rotation models
* Texture array support
* Stereoscopic rendering support (Side by side, Red-Cyan, ...)
* Procedural rings generation
* Parabolic and hyperbolic orbits support
* glTF model support
* Preferences panel
* Improve specular reflections
* New noise functions
    * Spiral noise
    * Sincos noise
    * Rotation noise
    * IQ gradient noise
    * Min, max, exp, ...
    * Rotate
* Body parameters editor
    * Orbit
    * Rotation
    * Shape
    * Atmosphere
    * Noise parameters
    * Shadows
    * Galaxy parameters
* Improve galaxy rendering
* Point object picking
* Improve point rendering
* Improve addon loading
* Support texture based heightmap
* Add surface reference frame
* Shadow for non-spherical bodies
* Emissive texture support
* Add body controller support
* Add Python body plugin support
* Add ship and cockpit
* Add new camera mode : follow and look-around
* Improve shadows rendering (Snap camera, PCF kernel, adaptive bias)
* +Improve oblate planet shadows and atmosphere
* Add 32-bits builds
* Add O'Neil scattering with lookup table and add basic extinction support
* Apply atmospheric scattering on object inside the atmosphere
* Apply atmospheric extinction on object behind the atmosphere
* Prepare Bullet Physics support
* Add volumetric and SDF raymarching engines
* Add internationalization support and French translation
* Add Set time dialog
* Add dialog to configure screenshot directory
* Add dialog to load CEL script
* Increase supported CEL commands

### Astro

* Add missing irregular moons
* Add interstellar bodies
* Add analytical and semi-analytical orbits :
    * VSOP87 : Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus and Neptune
    * ELP2000-82 : Moon
    * Dourneau : Saturn major moons
    * GUST86 : Uranus major moons
    * HTC20 : Saturn moons Helene, Telesto and Callisto
    * RCKIN : All known precessing orbits
* Add WGCCRE 2015 rotation models
* Improve effective temperature calculation
* Add Sersic profile parameter for galaxies
* Add lost moon category
* Star catalogue redone using SIMBAD
* Add basic atmospheres to Mars, Jupiter and Saturn
* Correct various parameters

### Bugfixes

* Many crash fixes
* Reduce z-fighting issues
* Fix various rendering issues
* Don't use setTextColor()
* Fix alpha blending
* Point colors are now in sRGB
* Fix various label related bugs
* Fix bugs in terrain quadtree
* Workarounds for video synching on Linux
* Fix various tangent and binormal calculations
* Fix orientation of Venus and Uranus
* Improve oblate planet atmosphere and shadows

### Debug

* Add patch boundaries display
* Add shader debug options

## Version 0.1.1

### Features

* Add analytic shadows for spherical occluders (moons)
* Add analytic shadows for rings
* Add shadow on atmosphere and clouds
* Add Oren-Nayar diffuse model
* Add cel:// url support
* Add menubar
* Add neighbor patch level adaptation to spherical shapes
* Add skirts to patches and tiles
* Improve OpenGL capabilities detection
* Improve octree performance
* Add more noise functions (Voronoi, const, 
* Use both vertex size and texture size for LOD control
* Smooth camera distance change
* Add Celestia atmosphere support in YAML config
* Add Celestia VT texture support in YAML config
* Add heigtmap interpolation configuration (bilinear,  improved, quintic, bspline) 
* Add Space Engine texture detection
* Add basic custom shader support
* Add basic self-shadowing for spherical shapes
* Rework objects populator and add frustum culling
* Use asynchronous texture loading for detail map
* Add basic backlit for rings
* Show attribution in the Info box
* Add License and about box
* Many improvements to Ralph demo (free cam mode, more configuration, ...)
* ...

### Bugfixes

* Fix wrong PyYAML import
* Fix neighbor patch level adaptation bugs
* Fix patches merge/split state machine
* Fix terrain patch bounding box
* Fix terrain distance estimation
* Fix detection of specular mask in surface texture
* Fix camera zoom
* Fix O'Neil atmospheric scattering artifacts
* Fix unwanted transparent pixels when using binary transparency
* Fix wrong detail texture orientation in Ralph demo
* Fix crashes when root texture is not found
* Fix clouds artifacts on the horizon
* Improve galaxy rendering
* Fix annotations display
* ...

## Version 0.1.0

First public version
