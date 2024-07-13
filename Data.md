Below is an example of the data that the table expects. It will be an array of dictionaries where the keys are the same as the column ids defined in the [Column Definitions](Column%20Definitions.md). Using the the example below this is what one piece of data would look like
## ColumnDef
``` gdsscript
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


## Data
``` gdscript
[
  {
    "foo":"10",
    "bar":"Press Me",
    "foobar": "res://icon.png"
  }
]
```
