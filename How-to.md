####Scripting How-to

* **How to clone a node**

```python
var orig = get_node("SomeNode")
var copy = orig.duplicate()
add_child(copy) # copied node has to be add to scene tree manually
```

* **How to use JSON in GDScript**

```python
var d={}
var err = d.parse_json(json_string)
if (err!=OK):
    print("error parsing json")
```

* **How to use multi-dimension array**
```python
var a =[[1,2],[3,4]]
```


* **How to save data to file system**
```python
var f = File.new()
var err=f.open("user://some_data_file",File.WRITE)
f.store_var(5) # store a number
f.store_var("some gold") # store a string
f.store_var(gold) # store a variable
f.store_line("gold="+str(gold)) # store a line
```

* **How to set a function's parameter default**
```python
func my_function(my_param="default value"):
```

* **How to display fps**
```python
extends Label # attach me to a label

func _ready():
	set_process(true)

func _process(d):
	set_text(str(OS.get_frames_per_second()))
```
