The behavior of [`N5ScalePyramidExporter`](https://github.com/saalfeldlab/n5-ij/blob/2c78393604361e38425a560cff8b4ca765149ff6/src/main/java/org/janelia/saalfeldlab/n5/ij/N5ScalePyramidExporter.java) with regard to data overwriting.

## Overwrite warnings

An overwrite warning will be displayed if:

* The `Overwrite` option is unselected **AND**
   1. A dataset exists in the container at the selected path **OR**
   2. A dataset exists in the container at a parent selected path **OR**
   3. A dataset exists in the container at a child of the selected path

## Second overwrite warning

A second overwrite warning will be displayed if:

* A user option to skip this warning is set to `false` (see below) **AND**:
   1. A dataset exists in the container at the selected path **OR**
   2. A dataset exists in the container at a parent selected path **OR**
   3. A dataset exists in the container at a child of the selected path

Note that this is independent of the `Overwrite` checkbox.

### The user option to skip this warning

The user option determines if this second warning should be skipped. It is set to `false` by default. It may
be set to `true` by checking the box labelled _"Do not show this warning again"_.

* [This script](https://github.com/saalfeldlab/n5-ij/blob/master/scripts/setOverwriteWarningOption.groovy) sets the value of the user option directly.
* [This script](https://github.com/saalfeldlab/n5-ij/blob/master/scripts/getOverwriteWarningOption.groovy) displays the current value of the user option directly.

