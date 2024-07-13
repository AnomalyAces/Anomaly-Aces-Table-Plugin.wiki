Column definitions define the functionality of the columns in your table.  Below are the list of fields a column definition can have

```gdscript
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
```

## columnId
<mark style="background-color: lightblue">Mandatory</mark>

Type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html#string)
Unique identifier for the column
## columnName
<mark style="background-color:darkred">Mandatory</mark>

Type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html#string)
Display name for the column 
## columnType
<mark style="background-color:darkred">Mandatory</mark>

Type: [AceTableConstants.ColumnType](https://github.com/AnomalyAces/Anomaly-Aces-Table-Plugin/wiki/Constants#columntype)
Defines type of column. 
- **LABEL** - renders as a [Label](https://docs.godotengine.org/en/stable/classes/class_label.html#label) Node
- **BUTTON** - renders as a [Base Button](https://docs.godotengine.org/en/stable/classes/class_basebutton.html#basebutton) Node
- **TEXTURE_RECT** - renders a [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html#texturerect) Node

## columnSort
Type: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#bool)
*Default: false*
Boolean that determines whether the column can be sorted
## columnSortButtons
Type: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html#dictionary)
*Default: null*
If provided, if will use the paths in the given dictionary and use those images for the ascending and descending sorts
```gdscript
#Default values used by the plugin
{
	"asc": "res://addons/anomalyAcesTable/Icons/AceTableSortAsc.svg"
	"desc": "res://addons/anomalyAcesTable/Icons/AceTableSortDesc.svg"
}
```
## columnImage
Type: [String](https://docs.godotengine.org/en/stable/classes/class_string.html#string)
*Default: null*
Path to the image to render in the column

## columnCallable
Type: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html#callable)
*Default: null*
Callable that will be called when the button in the table is pressed. If the [columnType](#columnType) is equal to [AceTableConstants.ColumnType.BUTTON](https://github.com/AnomalyAces/Anomaly-Aces-Table-Plugin/wiki/Constants#columntype) and this field is null, it will result in an error in the plugin
## columnAlign
Type: [AceTableConstants.Align](https://github.com/AnomalyAces/Anomaly-Aces-Table-Plugin/wiki/Constants#align)
*Default: [AceTableConstants.Align.CENTER](https://github.com/AnomalyAces/Anomaly-Aces-Table-Plugin/wiki/Constants#align)
Sets the alignment of the items in the column 
## columnNode
Type: Control
Supported Sub Types: [Label](https://docs.godotengine.org/en/stable/classes/class_label.html#label), [Base Button](https://docs.godotengine.org/en/stable/classes/class_basebutton.html#basebutton), [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html#texturerect)
*Default: Creates a default Node of one of the given subtypes above based on [AceTableConstants.ColumnType](https://github.com/AnomalyAces/Anomaly-Aces-Table-Plugin/wiki/Constants#columntype)*
When provided, the table uses this node instead of the default node the plugin provides. The plugin will update the name and text(if applicable) of the custom node but it will **not** set any other fields as it will use the settings provided by the given node