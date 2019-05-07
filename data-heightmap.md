Heightmap object defines the displacement applied on the shape to change its geometry. Used in conjunction with a detail map controller the appearance of the body can be modified depending on the height and the slope.

### Parameters

* **size**: Size of the displacement map generated, optional, default is 256.
* **scale**: Height scale of the maximum displacement, optional, default is 1.
* **scale-units**: Units of the height scale, optional, default is Metres.
* **scale-length**: Length of the largest feature, optional, default is the perimeter of the body (2 * pi * radius)
* **scale-length-units**: units of scale length, optional, default is Metres.
* **scale-noise**: *true* if the min, max, scale and offset value of noise object are to be scaled using *scale*, optional, default is *true*.
* **median**: *true* if the heightmap has positive and negative values, *false* if it's only positive, optional, default value is *true*.
* **filter**: Filtering applied on the heightmap to avoid artifacts in the generated normal map or flat levels. Values are : *none*, *linear*, *quintic*, *bspline*. Optional, default is *none*.
* **noise**: Source to generate the heightmap, mandatory.

### Example

```yaml
- planet:
    name: Planet Demo
    radius: 6000
    surfaces:
     - heightmap:
         scale: 16000
         filter: bspline
         noise:
           aliases:
             perlin: gpunoise:perlin
           noise:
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
