
The AceTableManager is how you will create your table in your project. It consists of the following two methods

## createTable
Creates the Table object, adds it to the scene and returns a reference to the table that can be used after initialization. If data is provided, the table will be prepopulated with that data.

### Inputs
- **plugin** - reference to the node in the scene when the Ace Table node was selected
- **colDefs**(see Column Definitions) - a dictionary of column definitions that describe the type of column and how it will render its data. The key is a string columnId and the value is an object with a list of values that can be customized
- **data**(see Data) - an array of Dictionaries that contain the row data for the table. The keys of the objects are the columnIds that were defined in the column definitions

```gdscript
	func createTable(plugin: AceTablePlugin, colDefs: Dictionary, data: Array[Dictionary]) -> Table:
```
## setTableData
replaces the existing table data with the submitted data
### Inputs
- **table** - the table node that was returned from the [createTable](#createTable) function
- **data**(see Data) - an array of Dictionaries that contain the row data for the table. The keys of the objects are the columnIds that were defined in the column definitions

```gdscript
	func setTableData(table: Table, data: Array)
```


## Example
This example assumes that your Scene Tree looks like this

[[/images/DemoSceneTree.png]]

```gdscript
#Demo.gd
extends Control


var tablePlugin
# Called when the node enters the scene tree for the first time.
func _ready():
	tablePlugin = $AceTable #Grab reference to the plugin node
	
	var textRect = TextureRect.new()
	textRect.stretch_mode = TextureRect.STRETCH_KEEP_ASPECT_CENTERED
	textRect.size_flags_horizontal = SIZE_EXPAND_FILL
	textRect.set_texture(load("res://icon.svg"))
	
	#Define column definition
	var colDefs = {
		"foo":{
			"columnId": "foo",
			"columnName": "Foo",
			"columnSort": true,
			"columnType": AceTableConstants.ColumnType.LABEL,
			"columnAlign": AceTableConstants.Align.CENTER
		},
		"bar":{
			"columnId": "bar",
			"columnName": "Bar",
			"columnSort": true,
			"columnType": AceTableConstants.ColumnType.BUTTON,
			"columnImage": "res://icon.svg",
			"columnFunc": button_pressed.bind("Test"),
			"columnAlign": AceTableConstants.Align.CENTER
			
		},
		"foobar":{
			"columnId": "foobar",
			"columnName": "FooBar",
			"columnType": AceTableConstants.ColumnType.TEXTURE_RECT,
			"columnAlign": AceTableConstants.Align.CENTER,
			"columnNode": textRect
			
		},
	}
	# Define Data
	var data = [
		{
			"foo":"12",
			"bar":"Press Me",
			"foobar": "res://icon.svg"
		},
		{
			"foo":"15",
			"bar":"Old Me",
			"foobar": "res://icon.svg"
		},
		{
			"foo":"10",
			"bar":"Press Me",
			"foobar": "res://icon.svg"
		},
		{
			"foo":"17",
			"bar":"New Me",
			"foobar": "res://icon.svg"
		}
	]
	# Call createTable
	AceTableManager.createTable(tablePlugin, colDefs, data)
	

func button_pressed(var1: String):
	print("Arg1 from Button: %s" % [var1])
```