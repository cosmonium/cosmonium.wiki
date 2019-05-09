## Technical features

### Shapes

|Shape|Simple|Patched|Displacement|
|-----|:----:|:-----:|:----------:|
|UVSphere|Y|Y|Y|
|IcoSphere|Y||Y|
|Deformed cube|Y|Y|Y|
|Mesh|Y|||

Supported mesh format: 3DS, OBJ, PLY, DAE, Blend,...  See assimp [documentation](https://github.com/assimp/assimp/blob/master/Readme.md) for the full list.
### Textures

* Simple texture supported format : PNG, JPEG, DDS, BMP, ...
* Celestia virtual textures (CTX)
* Space Engine textures

### Heightmap

Todo

### Orbits

* Fixed position
* Circular orbit
* Elliptical orbit

### Rotations

* Fixed rotation
* Uniform rotation

## Feature parity with Celestia

### Shapes

* Sphere : OK
* CMOD : Not supported
* CMS : Not supported

### Textures

* Simple textures : OK
* Virtual textures : 90 % (BaseSplit not supported)
* Normal Map : OK
* Bump Map : Not supported
* Night Map : OK
* Specular Map : OK
* Overlays : Not supported

### Orbits

Todo

### Rotations

Todo

### Reference frames

Todo
