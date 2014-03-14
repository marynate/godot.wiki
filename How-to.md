####Scripting How-to

* **How to clone a node**

```Python
var orig = get_node("SomeNode")
var copy = orig.duplicate()
add_child(copy) // copied node has to be add to scene tree manually
```

* **How to use JSON in GDScript**

```Python
var d={}
var err = d.parse_json(json_string)
if (err!=OK):
    print("error parsing json")
```