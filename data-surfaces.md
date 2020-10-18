## Surfaces 

The surface object is what combine together the shape, the appearance, the lighting model, the optional heightmap, the detail map of the visible object.
A stellar body can have several surfaces which can be selected by the user.

### Parameters

* **type**: *surface*
* **name**: Name of the surface, optional.
* **category**: Category of the surface, optional.
* **resolution**: Resolution of the surface texture, optional.
* **attribution**: Source of the surface assets, optional.
* **shape**: Shape of the surface, optional, see the [[shapes|data-shapes.md]] page.
* **heightmap**: Heightmap of the surface, optional, see the [[heightmap|data-heightmap.md]] page.
* **appearance**: Appearance of the surface, optional, see the [[appearances|data-appearances.md]] page.
* **lighting-model**: Lighting model of the surface, optional, see the [[lighting models|data-lighting-model.md]] page.
* **shader-appearance**: Appearance of the surface if generated in the shader, optional, see the [[raymarching|data-raymarching.md]] page.
* **control**: Heightmap based appearance control, optional, see the [[texture controls|data-texture-controls.md]] page.

### Example

#### Multi surfaces body

```yaml
- moon:
    name: Phobos
    radius: 27
    albedo: 0.071
    surfaces:
     - category: visible
       attribution: thomas
       shape:
         mesh:
           model: phobos-thomas.ply
           create-uv: true
         appearance:
           texture: textures/phobos-bw-stooke.png
         lighting-model: lunar-lambert
     - category: topographic
        attribution: thomas
        appearance:
          texture: phobos-topographic-thomas.jpg
        lighting-model: flat
    orbit: phobos
    rotation: phobos
```

#### Heightmap surface

```yaml
- moon:
    name: [Nix, Pluto II]
    axes: [50, 35, 33]
    albedo: 0.35
    surfaces:
      - category: uniform
        heightmap: asteroid
        appearance:
            diffuse-color: [0.3, 0.3, 0.3, 1]
        lighting-model: lunar-lambert
    orbit: nix
    rotation: chaotic
```