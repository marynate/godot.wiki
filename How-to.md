####Scripting How-to

* **How to clone a node**

```Python
var orig = get_node("SomeNode")
var copy = orig.duplicate()
add_child(copy) // copied node has to be add to scene tree manually

