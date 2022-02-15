Notes on how the implmentation deals with crop and macro parameters.

## 2.0.0
[version 2.0.0](https://github.com/saalfeldlab/n5-ij/tree/bb2a1680ba8b453355b63c9665fd62f9f5da8e24)
* run called with `isMacro=false` and `isCrop=false` [here](https://github.com/saalfeldlab/n5-ij/blob/bb2a1680ba8b453355b63c9665fd62f9f5da8e24/src/main/java/org/janelia/saalfeldlab/n5/ij/N5Importer.java#L192-L193)
* after "OK", callback is called and `cropOption = true` if box selected [here](https://github.com/saalfeldlab/n5-ij/blob/bb2a1680ba8b453355b63c9665fd62f9f5da8e24/src/main/java/org/janelia/saalfeldlab/n5/ij/N5Importer.java#L321-L324)
* `processWithCrops` calls [run again, but now with options](https://github.com/saalfeldlab/n5-ij/blob/bb2a1680ba8b453355b63c9665fd62f9f5da8e24/src/main/java/org/janelia/saalfeldlab/n5/ij/N5Importer.java#L513)
* enters [this section of `run` code](https://github.com/saalfeldlab/n5-ij/blob/bb2a1680ba8b453355b63c9665fd62f9f5da8e24/src/main/java/org/janelia/saalfeldlab/n5/ij/N5Importer.java#L223-L291)
