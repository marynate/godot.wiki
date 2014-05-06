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
var gold = 150 # I have lots of gold!
var f = File.new()
var err=f.open("user://some_data_file",File.WRITE) #TODO: handle errors and such!
# Note: You could probably just use store_var() for many purposes
f.store_8(5) # store an integer
f.store_string("some gold") # store a string
f.store_var(gold) # store a variable
f.store_line("gold="+str(gold)) # store a line
f.close() # we're done writing data, close the file
```

* **How to load data from file system**
```python
var my_num
var my_string
var my_gold
var save_file = "user://some_data_file"
var f = File.new()
if f.file_exists(save_file): # check if the file exists
	f.open(save_file, File.READ) # try opening it with read access
	if f.is_open(): # we opened it, let's read some data!
		my_num = f.get_8() # retrieve the number
		my_string = f.get_string() # retrieve the string
		my_gold = f.get_var() # retrieve the gold variable
		my_line = f.get_line()
		f.close() # data's all here, close the file
		print("Data loaded.") # debug message
	else: # failed to open the file - maybe a permission issue?
		print("Unable to read file!")
else: # file doesn't exist, probably set vars to some defaults, etc.
	print("File does not exist.")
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

* **How to set a global variable**
```python
Globals.set("my_global", 6)
```

* **How to get a global variable**
```python
print ( Globals.get("my_global") )
```

* **How to quit the game**
```python
get_scene().quit()
```