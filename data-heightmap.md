Heightmap object defines the displacement applied on the shape to change its geometry. Used in conjunction with a detail map controller the appearance of the body can be modified depending on the height and the slope.

### Common parameters

* **type**: Type of the heightmap, default is *procedural*.
* **max-height**: Height scale of the maximum displacement, optional, default is 1.
* **max-height-units**: Units of the height scale, optional, default is Metres.
* **scale-length**: Length of the largest feature, optional, default is the perimeter of the body (2 * pi * radius)
* **scale-length-units**: units of scale length, optional, default is Metres.
* **median**: *true* if the heightmap has positive and negative values, *false* if it's only positive, optional, default value is *true*.
* **interpolator**: Filtering applied on the heightmap to avoid artifacts in the generated normal map or flat levels. Values are : *nearest*, *bilinear*, *improved-bilinear*, *quintic*, *bspline*. Optional, default is *bilinear*.
* **max-lod**: Maximum number of split, optional, default is 100.

## Procedural heightmap

### Parameters

* **type**: *procedural*
* **size**: Size of the displacement map generated, optional, default is 256.
* **func**: Function to generate the heightmap, mandatory.

### Example

```yaml
- planet:
    name: Planet Demo
    radius: 6000
    surfaces:
     - heightmap:
         max-height: 16000
         interpolator: bspline
         func:
           aliases:
             perlin: gpunoise:perlin
           func:
             add:
             - type: fbm
                 noise: perlin
                 octaves: 8
                 length: 10000
             - type: fbm
                 noise:
                   ridged: perlin
                 octaves: 12
                 length: 20.0
                 min: -3200
                 max: 3200
```

## Data heightmap

### Parameters

* **type**: *texture*
* **data**: Data source for the heightmap, mandatory.

### Example

```yaml
- planet:
    name: Mars
    radius: 3396.2
    surfaces:
     - heightmap:
         type: texture
         data:
           file: textures/mars-heightmap.ctx
           attribution: usgs
         max-height: 32768
```
