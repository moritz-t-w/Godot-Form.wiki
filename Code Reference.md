# Nodes
## `FormContainer`: `Container`
Manages form submission and is intended to contain the form elements.

### Properties

#### `submit_button`: [`Submit`]
Calls the `submit()` function when pressed.
#### `protocol`: [`Protocol`](#protocol-resource)
Handles the submission of the form.

### Methods

#### `_ready`
Connects the `submit_button`'s `pressed` signal to the `submit` method if `submit_button` is not null.

#### `submit`
Submits the form data to the protocol.

#### `generate_fields_dict`
-> `Dictionary`
Generates a dictionary of the form data.

##### Parameters:
`subject`: `Node` = `self`
The node to generate the dictionary from.
This is mainly used for recursion.

#### `is_input`
-> `bool`
Returns whether the given node is an input.
Inputs are:
- buttons except MenuButton
- LineEdit
- TextEdit
- ItemList
- Slider
- SpinBox
- GraphEdit
#### Parameters:
- `subject`: `Node`

## `ValidatableLineEdit`: `LineEdit`
LineEdit with a [validator].

### Properties
#### `validator`: [`Validator`]

### Methods
#### `_init`
Assigns the style from the [validator] if it exists.

## `ValidatableTextEdit`: `TextEdit`
TextEdit with a [validator].

### Properties
#### `validator`: [`Validator`]

### Methods
#### `_init`
Assigns the style from the [validator] if it exists.

# Resources
## `Protocol`: `Resource`
Handles form submission and response.

### Properties

### Methods
#### `submit`
-> `int`
Submits form data and returns HTTP status code of the response.
##### Parameters:
- `fields`: `Dictionary`
The output of [`FormContainer.generate_fields_dict`](#generate_fields_dict)

#### `get_value`
-> `Variant`
Finds the value of the given Node based on its type. <br>
Throws an error if the type is unknown.

`BaseButton` -> `button_pressed`: `bool` <br>
`LineEdit` | `TextEdit` -> `text`: `String` <br>
`Slider` | `SpinBox` -> `value`: `float` <br>
`GraphEdit` -> `get_connection_list()`: `Array[Dictionary]` <br>
`ItemList` -> `items`:
```
Array[{
	selected = is_selected(): bool,
	text = get_item_text(): String,
	icon = get_item_icon(): Texture,
	metadata = get_item_metadata(): Variant
}]
```