## Static shapes

### Sphere

* **type**: sphere
No other parameters

### Icosphere

* **type**: icosphere
* **subdivisions** : Number of subdivisions, optional, default is 3.

## Patched shapes

### Sphere 

* **type**: patched-sphere
No other parameters

#### Spherified cube (using norm)

* **type**: cube-sphere
No other parameters
 
### Spherified cube (less distortion)

* **type**: sqrt-sphere
No other parameters

## Mesh

* **type**: mesh
* **model**: Path to the mesh model, mandatory.
* **create-uv**: Generate cylindrical mapping UV map, optional, default is **false**.
