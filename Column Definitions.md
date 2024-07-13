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
==Mandatory==
Unique identifier for the column
## columnName
==Mandatory==
Display name for the column 
## columnType
==Mandatory==
Defines type of column. 
- **Label** - renders as a Label Node
- **Button** - renders as a Base Button Node
- **TextureRect** - renders a TextureRect Node

## columnSort
*Default: false*
Boolean that determines whether the column can be sorted
## columnSortButtons
If provided 
## columnImage

## columnCallable
## columnAlign
## columnNode

 