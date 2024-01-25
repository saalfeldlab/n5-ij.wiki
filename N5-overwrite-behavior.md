# Behavior of "overwrite" in exporter 

## Warning the user

If the `overwrite` option is not selected in the dialog, the exporter will determine if the
write operation would overwrite or invalidate existing data. If so, it prompts the user with a
warning dialog, asking if data should be overwritten. 

Data could be overwritten if:

* the path where data will be written already exists and contains data. 
* a parent of the path where data will be written already exists and contains data. 
    * here, the newly written data would be inaccessible, because data arrays must be leafs of the hierarchy tree.

If the `overwrite` option is selected in the initial dialog, the user will not be prompted, but
data will be overwritten if needed as explained below.
    
### Example 1

A dataset exists at `/image`. User attempts to write data into `/image`. This warns the user
about overwriting because an array already exists at that location.

### Example 2

A dataset exists at `/data/s0`. User attempts to write data into `/data` using N5Viewer metadata.
This warns the user about overwriting because when writing N5Viewer metadata, the plugin will 
write the full resolution level of the multiscale pyramid at location `/data/s0`, but an array
already exists at that location.

## Overwriting behavior

If the user decides to overwite data the N5 exporter will completely (array data and metadata)
remove any groups that cause conflicts before writing the new data.

* If a dataset already exists at a path where new data will be written, then all data at that path will be removed.
* If a dataset already exists at a parent path where new data will be written, then all data at that parent path will be removed.

### Example 3

A dataset exists at `/image`. User attempts to write data into `/image/channel0`. This warns
the user about overwriting because the newly written data would be a child path of existing
data, and therefore be invalid. If the user decides to overwrite, all data at `/image` will be
removed before writing the new data to `/image/channel0`.
