# Notes 
From 2021-11-22 Saalfeld lab meeting.

## Named Spaces

* A named space is set of named axes
* There is a default named space for "raw" data
* Do we allow a named space to be (S \cross T) where S and T are named spaces?

## Transforms

* A transformation's inputs are points in one named space, and its outputs are points in another
  * so a transform specifies its input and output spaces
  * dimensionality must match of course
* Transforms should have an id (and/or name).
  * Likely should allow referencing of transformations
  * already need this if we store transform parameters as binary data in ngff datasets for precision purposes

### Applying transforms and order

In many cases, a stack of transforms can be applied in sequence.

Example:
The raw data `ijk` are converted to `xyt` through two transforms, one that maps `S: ij -> xy`, and the other 
that maps `T: k -> t`. In this case, because the input / output dimensions are orthogonal, the composed transforms `S after T` or `T after S`.  These transforms need to be aware of which axes they operate on, slice their inputs appropriately, and write their output to the appropriate dimensions.

This is not the case in general though - if dimensions are mixed, then order matters. Having a sequence of transforms is a useful thing.

Another case to consider - order will matter when performing gamma transforms of color followed by Linear interpolation over space, even though the dimensions these transforms work on are orthogonal. 

# See also
* https://github.com/ome/ngff/pull/63#discussion_r729998007