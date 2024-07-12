
Below explains the components needed to configure the Ace Table Plugin
 
- [Ace Table Manager](#Ace%20Table%20Manager)
- Constants
- Column Definitions
- Data

## Ace Table Manager

The AceTableManager is how you will create your table in your project. It consists of the following two methods

### createTable
Creates the Table object, adds it to the scene and returns a reference to the table that can be used after initialization. If data is provided, the table will be prepopulated with that data.

#### Inputs
- **plugin** - reference to the node in the scene when the Ace Table node was selected
- **colDefs**(see Column Definitions) - a dictionary of column definitions that describe the type of column and how it will render its data. The key is a string columnId and the value is an object with a list of values that can be customized
- **data**(see Data) - an array of Dictionaries that contain the row data for the table. The keys of the objects are the columnIds that were defined in the column definitions

```gdscript
	func createTable(plugin: AceTablePlugin, colDefs: Dictionary, data: Array[Dictionary]) -> Table:
```
### setTableData
replaces the existing table data with the submitted data
#### Inputs
- **table** - the table node that was returned from the [createTable](#createTable) function
- **data**(see Data) - an array of Dictionaries that contain the row data for the table. The keys of the objects are the columnIds that were defined in the column definitions

```gdscript
	func setTableData(table: Table, data: Array)
```


### Example
This example assumes that your Scene Tree looks like this

[[/images/DemoSceneTree.png]]

```gdscript

```