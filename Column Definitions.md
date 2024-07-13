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
## columnName
## columnType

## columnSort
## columnSortButtons
## columnImage

## columnCallable
## columnAlign
## columnNode

 