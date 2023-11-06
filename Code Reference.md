# Nodes
## `FormContainer`: `Container`
Manages form submission and is intended to contain the form elements.

### Properties

#### `submit_button`: [`Submit`]
Calls the `submit()` function when pressed.
#### `protocol`: [`Protocol`]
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

# Resources