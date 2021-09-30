# N5 Container Tree

A container tree represents the metadata for all groups and datasets in a container. This structure is useful
for metadata translation when the translation method needs 

## Tree Node

The container tree is made up of nodes. Each node corresponds to a group or dataset belonging to the n5
container.  Each node is a json object with two keys: `attributes` and `children` like so:

```json
{
    "attributes": {}
    "children" : {}
}
```

the value corresponding to `"attributes"` is a JSON object that contains the metadata for this group or dataset 
(i.e. the contents of `attributes.json`).  The value for `"children"` is a JSON object whose keys are the paths of this node's
children (if they exist), and whose values are the corresponding tree nodes.

Momentarily putting aside attributes, to represent a container with the group / dataset structure: 

```
└─ <root>
    ├── c0
        ├─ s0
        └─ s1 
    └─ c1 
        ├── s0
        └─ s1 
```

we use the json:

```json
{
    "children" : {
        "c0" : {
            "children" : {
                "s0" : { "children" : {} }
                "s1" : { "children" : {} }
            }
        }
        "c1" : {
            "children" : {
                "s0" : { "children" : {} }
                "s1" : { "children" : {} }
            }
        }
    }
}
```

adding the `"attributes"` we get:

```json
{
    "attributes" {},
    "children" : {
        "c0" : {
            "attributes" {},
            "children" : {
                "s0" : { 
                    "attributes" : {},
                    "children" : {}
                },
                "s1" : { 
                    "attributes" : {},
                    "children" : {}
                }
            }
        },
        "c1" : {
            "attributes" {},
            "children" : {
                "s0" : { 
                    "attributes" : {},
                    "children" : {}
                },
                "s1" : { 
                    "attributes" : {},
                    "children" : {}
                }
            }
        }
    }
}
```

where the attributes values were left empty for brevity.

## Large example

The full container tree for the [test.n5 container](https://github.com/saalfeldlab/n5-ij/tree/translation-metadata/src/test/resources/test.n5)
is given by this [json representation](https://raw.githubusercontent.com/wiki/saalfeldlab/n5-ij/testContainerTree.json).

The structure of the container
```
└─ test.n5 
    ├── c0
        ├─ s0
        └─ s1 
    ├── cosem
    ├── cosem_ms
        ├─ s0
        ├─ s1
        └─ s2 
    ├── n5v_ds
    ├── n5v_pr
    ├── n5v_pr-ds
    ├── n5v_pra
    ├── n5v_pra-ds
    └─ others 
        ├─ res
        └─ resOff 
```
