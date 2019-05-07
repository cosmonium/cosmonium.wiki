Appearance is what define the visible aspects of the body, appearance can be created using textures, imported from the mesh model or procedural data. The appearance can be applied directly on the shape or be used as source for a procedural rendering.

## Textures appearance

The textures appearance is used to apply textures as is on the shape to alter its appearance. Te textures can either be simple texture files, or virtual textures or procedural textures generated on the GPU.

### Parameters

* **type**: *textures*, optional.
* **texture**: Source for the albedo (visible) map, optional. If specular-color is specified, the alpha channel is the specular mask.
* **night-texture**: Source for the night emission map, optional.
* **normalmap**: Source for the normal map, optional.
* **specularmap**: Source for the specular map, optional, ignored if specular-color is not specified.
* **transparency**: *true* if the object has transparency, optional.
* **transparency-level**: Alpha value below which the pixels are discarded, optional, default value is 0.
* **transparency-blend**: Blending mode in case of transparency, 0: None, 1: Alpha, 2: PremultipliedAlpha, 3: Additive, 4: AlphaAdditive, optional, default value is 1 (Alpha)
* **specular-color**: Color (4 components) of the specular reflection, optional, default is None.
* **shininess**: Specular power of the specular reflexion, optional, default value is 1.

### Textures source

#### File source

File source is used for simple texture files or virtual textures.

* **type**: *file*
* **file**: Path to the texture file, mandatory.
* **offset**: Horizontal offset (or axial rotation) to apply to the texture in degrees, optional, default value is 0.

#### Procedural source

Procedural source is used for textures generated on the GPU.

* **type**: *procedural*
* **noise**: Source of the procedural texture, mandatory.
* **size**: Size of the generated texture, optional, default value is 256.
* **offset**: Horizontal offset (or axial rotation) to apply to the texture in degrees, optional, default value is 0.

### Examples

#### Planet appearance

```yaml
- planet:
    name: Earth
    radius: 6378.137
    surfaces:
      - category: visible
        appearance:
          texture: textures/earth-visible-solarsystemscope/earth-visible-solarsystemscope.ctx
          night-texture: textures/earth-night-nasa.png
          normalmap: textures/earth-normal-solarsystemscope/earth-normal-solarsystemscope.ctx
          specularmap: textures/earth-specular-solarsystemscope/earth-specular-solarsystemscope.ctx
          specular-color: [0.8, 0.8, 0.85, 1]
          shininess: 100
```

#### Cloud appearance

```yaml
    clouds:
      appearance:
        texture: textures/earth-clouds-visible-nasa/earth-clouds-visible-nasa.ctx
        transparency: true
```

#### Procedural appearance

```yaml
- planet:
    name: Gas Giant Demo
    radius: 60000
    surfaces:
      - shape: sqrt-sphere
        appearance:
          diffuse-color: [1.0, 0.988, 0.76, 1.0]
          texture:
            type: procedural
            noise:
              aliases:
                perlin: gpunoise:perlin
              noise:
                type: warp
                ...
```

## Model appearance

Implicitly created when the shape is *mesh*.

## Texture dictionary appearance

Textures dictionary is used when the appearance of the shape is controlled by the shader depending on, usually, a heightmap and a detail map which will select which texture to apply on the given patch.

A texture dictionary is a simple list of textures associated with a key, the detail map will use the key to get the texture data when needed.

### Parameters

* **type**: *textures-dict*
* **entries**: List of the textures referenced by their respective key, mandatory.
* **scale**: Scaling factors (2 components) to apply on the textures, optional, default value is [1, 1]

### Example

```yaml
appearance:
  type: textures-dict
  entries:
    grass: textures/grass/GrassGreenTexture0003.jpg
    snow: textures/snow/SnowIceTexture0007.jpg
    rock: textures/rock/SeamlessMixedStone0009.jpg
    gravel: textures/gravel/gravel_01.png
    soil: textures/soil/dirt_02.png
  scale: [0.5, 0.5]
```