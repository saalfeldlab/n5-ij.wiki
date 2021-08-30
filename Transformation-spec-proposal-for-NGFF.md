## Coordinate space

Right-handed coordinate system (x→, y↓, z↗), positive rotation angles rotate clock-wise (↻).  Index according to axis index (x:0, y:1, z:2, ...).

## Transformations

Transformations are specified as forward transformations, i.e. a transformation transforms a vector from source into target space, a sequence of transformations is applied from first to last element.  Rendering transformed images or volumes typically goes through the inverse of a transformation and some transformations cannot be inverted easily.  If the sole purpose of a transformation is to be inverted (as in for rendering an image or volume), then its inverse can be explicitly defined as `inverse_of` an otherwise undefined transformation.

### JSON elements

Each transformation has a `String:type` property from the below list and defines how other fields are interpreted.  More transformations and their fields will be added to the list as they become available.

### Transformation types

| type | fields | description |
|-|-|-|
| `identity` |  | identity transformation, is the default transformation and is typically not explicitly defined |
| `sequence` | `Transformation[]:transformations` | sequence of transformations, an empty sequence is the `identity` |
| `translation` | `number[]:translation` | translation vector, length of vector defines number of dimensions |
| `scale` | `number[]:scale` | scale vector, length of vector defines number of dimensions |
| `affine` | `number[]:affine` | affine transformation matrix defined as list consisting of n sets of n + 1 scalar numbers, n is number of dimensions |
| `d_field` | `String:url`<br>`String:path(null)`<br>`boolean:interleaved(true)` | deformation / displacement field storing one offset for each grid coordinate, `url` points to the data container (e.g. "/field.hdf5" or "/field.tif" and `path` points to the dataset if the container can hold multiple datasets or is empty for single dataset containers |
| `p_field` | `String:url`<br>`String:path(null)`<br>`boolean:interleaved(true)` | position field storing one absolute position for each grid coordinate, `url` points to the data container (e.g. "/field.hdf5" or "/field.tif" and `path` points to the dataset if the container can hold multiple datasets or is empty for single dataset containers |
| `inverse_of` | `Transformation:transformation` | inverse of a transformation |

### Examples
<details>
<summary>translation</summary>

```json
{
  "type" : "translation",
  "translation" : [-1, 2.2, 0]
}
```
</details>

<details>
<summary>inverse_of / scale</summary>

```json
{
  "type" : "inverse_of",
  "transformation" : {
    "type" : "scale",
    "scale" : [1.1, 2.2, 3.3]
  }
}
```
</details>

<details>
<summary>affine (2d)</summary>

```json
{
  "type" : "affine",
  "affine" : [2.0, 0.1, 10, -0.1, 2.0, -10]
}
```
</details>


<details>
<summary>affine (3d)</summary>

```json
{
  "type" : "affine",
  "affine" : [2.0, 0.1, -0.01, 10.0, -0.1, 2.0, 0.01, -10.0, 0.0, 0.0, 1.0, 5.0]
}
```
</details>

<details>
<summary>sequence</summary>

```json
{ 
  "type" : "sequence",
  "transforms" : [
    { 
      "type" : "translation",
      "translation" : [ -1, 2.2, 0 ]
    },
    { 
      "type" : "scale",
      "scale" : [ 1.2, 1, 2.2 ]
    }
  ]
}
```
</details>

<details>
<summary>displacement / deformation field hdf5</summary>

[see this specification](https://github.com/saalfeldlab/template-building/wiki/Hdf5-Deformation-fields)
```json
{
   "type" : "d_field",
   "url" : "/path/to/my/JRC2018F_FCWB.h5",
   "path" : "/0/dfield"
}
```
</details>

<details>
<summary>displacement / deformation field nrrd</summary>

```json
{
   "type" : "d_field",
   "url" : "file:///path/to/my/JRC2018F_FCWB.nrrd,
}
```
</details>

## Axis types

**This section is preliminary.**

Axes may also be tagged with a type that describes the kind of domain (time, space, wavelength, amino-acid residue).

This should be stored in an `axes` field in a datasets attributes. The value of this field must be an array of
length to the dataset's dimensionality. Each element of the array should be an axis object as described below.

Example:

```json
"axes": [
{
  "label": "x",
  "type": "space",
  "unit": "µm"
},
{
  "label": "y",
  "type": "space",
  "unit": "µm"
},
{
  "label": "c",
  "type": "channels",
  "unit": null
}
{
  "label": "z",
  "type": "space",
  "unit": "µm"
}
{
  "label": "t",
  "type": "time",
  "unit": "ms"
}

```

Each axis object has the following fields:

* `label`: `string`
    * an arbitrary string label / name for the axis
* `type`: `string`
    *  the type of domain of the axis. e.g. ( `space`, `time`,`channel` )
* `unit`: `string`
    * the unit of the domain, or one of (`pixel`, `px`, or `null`) if arbitrary or not applicable. e.g. ( `mm`, `microns`, `seconds`)
