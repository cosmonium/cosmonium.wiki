Shapes are what defines the geometry of the body (and the appearance in case of mesh shape). There are three majors categories depending on the purpose of the shape.

## Simple shapes

Simple shape are a single geometry object used to render bodies that does not have close details

### Sphere

#### Parameters

* **type**: *sphere*

No other parameters

### Icosphere

#### Parameters

* **type**: *icosphere*
* **subdivisions** : Number of subdivisions, optional, default is 3.

## Patched shapes

Patched shapes are shapes composed of patches (usually square) that can be created, deleted, split or merged depending on the observer distance and required LOD level.

Different kind of patches and mapping exists to adapt to existing texture or to diminish the mesh distortion.

### Sphere 

#### Parameters

* **type**: *patched-sphere*

No other parameters

#### Spherified cube (using norm)

#### Parameters

* **type**: *cube-sphere*

No other parameters
 
### Spherified cube (less distortion)

#### Parameters

* **type**: *sqrt-sphere*

No other parameters

## Mesh

Mesh shape is used to import more complex shapes like irregular moons, asteroids, spacecrafts, ...

#### Parameters

* **type**: *mesh*
* **model**: Path to the mesh model, mandatory.
* **create-uv**: Generate cylindrical mapping UV map, optional, default is **false**.

#### Example

```yaml
- moon:
    name: Phobos
    surfaces:
    - category: visible
      attribution: thomas
      shape:
          type: mesh
          model: phobos-thomas.ply
          create-uv: true
      appearance:
      texture: textures/phobos-bw-stooke.png
      lighting-model: lunar-lambert
    orbit: phobos
    rotation: phobos
```

## others

#### Raymarching

the raymarching surface is a square billboard always facing the camera.
#### Parameters

* **type**: *raymarching*

No other parameters
 
