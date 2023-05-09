### example data

<details>
<summary>arr.json</summary>

```json
[0,1,2,3,4]
```

</details>

<details>
<summary>obj.json</summary>

```json
{
    "one" : 1,
    "two" : 2,
    "twelve" : 12
}
```

</details>

### basics

Index and slice an array

```
jq '.' arr.json
jq '.[2]' arr.json
jq '.[0:2]' arr.json
jq '.[1] + .[3]' arr.json
jq '.[]' arr.json
jq '.three?' arr.json
jq '. + [12] | .[1] + .[5]' arr.json
```

Index and slice an object

```
jq '.' obj.json
jq '.["one"]' obj.json
jq '.one' obj.json
jq '.one + .twelve' obj.json
jq '.[]' obj.json
jq '.three?' obj.json
```

Simple string manipulation
```
jq -n '"hello" + "world"'
jq -n '["hello","world"] | join("_")'
```