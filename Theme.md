When theming there are 5 main components to the Ace Table. You will edit these properties in the Table Properties section of the plugin.

Please see the properties below. And yes, I am aware that my little table will not win design awards

[[/images/AceTableProperties.png]]

- [Header Theme](#Header%20Theme)
- [Header Cell Theme](#Header%20Cell%20Theme)
- [Row Theme](#Row%20Theme)
- [Row Cell Theme](#Row%20Cell%20Theme)
- [Cell Separation](#Cell%20Separation)


Please see the example of the Ace Table below marked by sections

[[/images/AceTableExampleMarked.png]]
## Header Theme

Marked by the green highlight in the above image. This controls the styling of the container of the header cells. In this theme, you need to will need to define a theme with the following nodes
- [PanelContainer](https://docs.godotengine.org/en/stable/classes/class_panelcontainer.html#) - Controls the panel of the header container

## Header Cell Theme

Marked by the red highlight in the above image. This controls the styling of the header cells. In this theme, you need to will need to define a theme with the following nodes
- [Button](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) - Styles the button in the header cell
- [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) - Styles the label in the header cell
- [MarginContainer](https://docs.godotengine.org/en/stable/classes/class_margincontainer.html) - Handles the margins of the header cell
- [PanelContainer](https://docs.godotengine.org/en/stable/classes/class_panelcontainer.html#) - Controls the panel of the header cell


## Row Theme

Marked by the blue highlight in the above image. This controls the styling of the container of the rows. In this theme, you need to will need to define a theme with the following nodes
- [PanelContainer](https://docs.godotengine.org/en/stable/classes/class_panelcontainer.html#) - Controls the panel of the header container

## Row Cell Theme

Marked by the yellow highlight in the above image. This controls the styling of the header cells. In this theme, you need to will need to define a theme with the following nodes
- [Button](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) - Styles the button in the row cell
- [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) - Styles the label in the row cell
- [MarginContainer](https://docs.godotengine.org/en/stable/classes/class_margincontainer.html) - Handles the margins of the row cell
- [PanelContainer](https://docs.godotengine.org/en/stable/classes/class_panelcontainer.html#) - Controls the panel of the row cell

## Cell Separation

This controls the cell separation for the entire table plugin