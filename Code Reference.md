# Nodes
## `Form`: `Control`
Manages form submission and is intended to contain the form elements and contains the is_input() method.

### Properties

#### `submit_button`: [`Submit`](#submit-button)
Calls the `submit()` function when pressed.
#### `protocol`: [`Protocol`](#protocol-resource)
Handles the submission of the form.

### Methods

#### `submit`
Submits the form data to the protocol if the data is valid.

#### `generate_fields_dict`
-> `Dictionary` <br>
Generates a dictionary of the form data. <br>
If a key with the same name already exists, the instance id is joined with an underscore to the key. <br>
Example of a key with instance id: `"Input_29460792527"` <br>

##### Parameters:
- `include_labels` := `false` <br>
```
if include_labels:
	return { { "label": ..., "input": ... }, ... }
else:
	return { input, ... }
```
- `subject`: `Node` = `self` <br>
The node to generate the dictionary from. <br>
This is mainly used for recursion.
- `fields` := `{}` <br>
The dictionary to add the fields to. <br>
This is mainly used for recursion. <br>

### `generate_unique_key`
 -> `StringName`
Generates a unique key for the subject to be used in the object.
#### Parameters:
- `subject`: `Node`
- `object`: `Dictionary`

#### `is_input`
-> `bool` <br>
Returns whether the given node is an input. <br>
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

## `Submit`: `Button`
Button that submits the form data.
> This class only exists to avoid having to rename a button and to have an icon in the editor

## `ValidatableLineEdit`: `LineEdit`
LineEdit with a [validator](#validator-resource)

### Properties
#### `validator`: [`Validator`](#validator-resource)

### Methods
#### `_init`
Assigns the style from the [validator](#validator-resource) if it exists.

## `ValidatableTextEdit`: `TextEdit`
TextEdit with a [validator](#validator-resource)

### Properties
#### `validator`: [`Validator`](#validator-resource)

### Methods
#### `_init`
Assigns the style from the [validator](#validator-resource) if it exists.

## `FormLabel` : `Label`
Label for input controls

### Properties
#### `input_path`: `NodePath`
Path to input control <br>
Allowed types:
* `CheckBox`
* `CheckButton`
* `OptionButton`
* `Submit`
* `LineEdit`
* `TextEdit`
* `ItemList`
* `Slider`
* `SpinBox`
* `GraphEdit`

#### `_input_path`: `NodePath`
Internal storage for input_path

#### `input`: `Control`
Input control to label <br>
Must be an input according to [`Form.is_input`](#is_input) or `null`

#### `input_required`:= `false`
_Input must not be empty_

#### `invalid_style`: `StyleBox`
The style to apply to the input if invalid

#### `valid_style`: `StyleBox`
The style to apply to the input if valid

#### `_valid_style`: `StyleBox`
Internal storage for valid_style

#### `required_hint`:= `"*"`
String to append to label if input_required

#### `Mode`: `enum`
* SEPARATE <br>
Display the text as the `label.text`
* IN_INPUT <br>
Hide the label and overwrite [`input`](#input-control).`placeholder_text` or for lack thereof, `input.text`
* HIDDEN <br>
Hide the label
#### `mode`:= `Mode.SEPARATE`
How to display the label

### Methods
#### `enter_tree`
-> `void` <br>
Sets the label text to the input's name if it is empty and runs necessary setters

#### `indicate_required`
-> `void` <br>
Add or remove the required_hint if input_required

#### `indicate_validity`
-> `bool` <br>
Change style based on validity and return validity or default if input is not validatable

#### `validate_on_input`
-> `void` <br>
Indicate validity when the input node recieves a GUI input

##### Parameters:
`default` := `true`
the default value to return if input is not validatable

#### `has_property`
-> `bool` <br>
Return validity of "Subject has property_name and it is not a method"

##### Parameters:
`subject` := `Object`
`property_name` := `String`

#### `_on_gui_input`
-> `void` <br>
Indicate validity on GUI input if event is relevant and validate_on_input
##### Parameters:
`event` := `InputEvent`

# Resources
## `Protocol`: `Resource`
Handles form submission and response.

### Properties
#### `SHELL_BLACKLIST`: `String`
Characters other than escape characters that can do bad things within a quoted shell command argument.

#### `SHELL_WHITELIST`: `String`
Characters that are probably fine inside a quoted shell command argument.

#### `Sanitization`: `enum`
* NONE <br>
No sanitization is performed.
Only do this if you are holding your user at gunpoint to ensure they don't do anything malicious.
* SHELL_ESCAPE <br>
Metacharacters that work inside quotes are escaped.
This might not be completely safe.
* SHELL_BLACKLIST <br>
Metacharacters that work inside quotes are removed.
* SHELL_WHITELIST <br>
Only definetly safe characters are kept.
See SHELL_WHITELIST
* ALPHANUMERIC <br>
Only Alphanumeric characters are kept.

### Methods
#### `submit`
-> `int` <br>
Submits form data and returns HTTP status code of the response.
##### Parameters:
- `fields`: `Dictionary` <br>
The output of [`Form.generate_fields_dict`](#generate_fields_dict)

#### `get_value`
-> `Variant` <br>
Finds the value of the given Node based on its type. <br>
Throws an error if the type is unknown. <br>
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

#### `sanitize`
-> `Variant` <br>
Sanitizes subject according to the selected sanitization method.
- `subject`: `Variant` <br>
Any Variant that needs to be sanitized. <br>
Dictionaries and Arrays are sanitized recursively. <br>
Any other type will be returned as is. <br>
- `jail` := `[]` <br>
Stores every instance of every character that was caught by the sanitization in order of appearance.
- `sanitization_override` := `sanitization` <br>
The sanitization method to use.
- `sanitize_keys` := `false` <br>
Whether to sanitize Dictionary keys. Note that this is passed down recursively.

## `Validator`: `Resource`
Validates Text Input according to rules about length and content.

### Properties
#### `REGEX_LIB`: `Array[String]`
A collection of predefined regular expression patterns. <br>
Items correspond to the `PredefinedRegex`

#### `required`:= `false`
_Input must have a value._ <br>
[`min_length`](#min_length-0) will be adjusted if needed.

#### `_prev_min_length`:= `0`
temporary storage of min_length used by the setter of required

#### `min_length`:= `0`
Minimum length of the input.

#### `word_range`: [`Boundaries`](#boundaries-resource)
Minimum and Maximum number of matches for \w+ allowed

#### `whitelist`: [`ListFilter`](#listfilter-resource)
List of allowed strings.

#### `blacklist`: [`ListFilter`](#listfilter-resource)
List of prohibited strings.

#### `PredefinedRegex`: `enum`
<ol start="-1">
	<li>NONE</li>
	<li>ALPHABETICAL</li>
	<li>NUMERICAL</li>
	<li>ALPHANUMERICAL</li>
	<li>EMAIL_ADDRESS</li>
	<li>PHONE_NUMBER</li>
</ol>

#### `predefined` := `PredefinedRegex.NONE`
Predefined pattern to match against.

#### `Behavior`: `enum`
0. MUST_MATCH_BOTH <br>
Input must match both the predefined and the custom regex (if both are set)
1. CAN_MATCH_EITHER <br>
Input can match either the predefined or the custom regex (if at least one is set)
#### `behavior` := `Behavior.ALLOW`
How predefined and custom regexes are checked against in relation to each other.

#### `custom` := `".*"`
Custom Pattern to match against.
#### `normalise` := `false`
Normalise the case before matching.
#### `require_single_match` := `false`
Don't allow any more than one match.

### Methods

#### `_init`
-> `void` <br>
Compiles the custom regex

#### `_on_text_changed`
-> `void` <br>
Validates given text and updates valid property.
##### Parameters:
- `new_text`: `String` <br>
New content of the input

#### `validate`
-> `bool` <br>
Validates given text against all rules and returns validity
##### Parameters:
- `subject`: `String` <br>
Text to validate

## `Boundaries`: `Resource`
An upper and lower bound of an integer value.

### Properties
#### `min`: `int`
Lower bound
#### `max`: `int`
Upper bound

### Methods
#### `has`
-> `bool` <br>
Determines if the subject is within the boundaries.
##### Parameters:
- `subject`: `int`


## `ListFilter`: `Resource`
A filter with a blacklist or whitelist of strings
### Properties
#### `Match`: `enum`
1. ALL <br>
All elements must be present
0. AT_LEAST_ONE <br>
At least one element must be present
#### `match` : `Match`
Match requirement

#### `elements`: `Array[String]`
The blacklist or whitelist

### Methods

#### `is_represented_in`
-> `bool` <br>
Returns wether the subject is represented in the list
##### Parameters:
- `subject`: `String`

#### `size`
-> `int` <br>
Returns the output of `elements.size()`


# Protocols

# `FileProtocol`: [`Protocol`](#protocol-resource)
Handles form submission to a JSON file.
# Properties

## `target_dir`
Directory to save responses to.

## `file_name_scheme`
File name scheme. Available variables:
- `{hash}`: Hash of the form data.
- `{id}`: Number of existing files in the target directory + 1.
- `{year}`: Current year.
- `{month}`: Current month.
- `{day}`: Current day.
- `{weekday}`: Current weekday.
- `{hour}`: Current hour.
- `{minute}`: Current minute.
- `{second}`: Current second.

# Methods

## `submit(fields: Dictionary) -> int`
Saves form data to a new file according to the `file_name_scheme` and returns 200.

### Parameters
- `fields`: Dictionary - The output of `Form.generate_fields_dict()`.

## `NetworkProtocol`: [`Protocol`](#protocol-resource)
Handles form submission and response over the network.
### Properties
#### `host` := `localhost`
Target hostname
#### `port` := `-1`
Target port
-1 means "use default port"
#### `use_host_authentication` := `false`
Use authentication for [target](#host--localhost)
#### `host_username` := `""`
Username at [target](#host--localhost)
#### `host_password` := `""`
Password at [target](#host--localhost)
#### `host_keyfile` := `""`
Path to private key file

### Methods
#### `_init`
-> `void` <br>
Tries to set [`host_username`](#host_username) based on environment var, if not already set.


## `HttpProtocol`: [`NetworkProtocol`](#networkprotocol-protocol)
Handles form submission and response over the network using HyperText Transfer Protocol <br>
Web export is not supported. <br>
Based on tutorial [Godot Docs > Tutorials > Networking > HTTP Client Class](https://docs.godotengine.org/en/stable/tutorials/networking/http_client_class.html#http-client-class)
### Properties
#### `encrypt` := `true`
Use HTTPS
#### `path` := `"/"`
Target path
#### `Method`: `enum`
* GET
* HEAD
* POST
* PUT
* DELETE
* OPTIONS
* TRACE
* CONNECT
* PATCH
#### `method` := `Method.POST`
HTTP Method
#### `headers` := `{}`
HTTP Headers

#### `http` := `HTTPClient.new()`
HTTP Client

#### `base_url`: `String`
{protocol}://{host}

### Signals
#### `response_received`
##### Parameters:
- `code` : `int` <br>
HTTP Status Code
- `headers` : `Dictionary`
- `body` : `PackedByteArray`

### Methods
#### `_init`
-> `void` <br>
Sets the port to 443 if [`encrypt`](#encrypt) is true, otherwise 80, if it is set to -1.

#### `submit`
Submits form data and returns HTTP status code of the response. <br>
Web export is not supported.

##### Parameters:
- `fields`: `Dictionary`

#### `http_client_status_to_string`
-> `String` <br>
Returns a string representation of the HTTPClient.STATUS_. or "Status: {status}" if the status is not one of the following: <br>
2. Error resolving host {[host](#host--localhost)} <br>
4. Error connecting to host {[host](#host--localhost)}:{[port](#port---1)} <br>
8. Error in HTTP connection <br>
9. Error in TLS handshake <br>

##### Parameters:
- `status`: `int` <br>
Status returned by HTTPClient.get_status()


## `MailProtocol`: [`NetworkProtocol`](#networkprotocol-protocol)
Handles form submission and response over the network using E-Mail.

### Properties
#### `BodyFormat`: `enum`
* HTML <br>
Stylable HyperText Markup Language Form with disabled inputs
* PLAIN_TEXT <br>
{key}: {value}
* JSON <br>
JavaScript Object Notation
#### `body_format` := `BodyFormat.HTML`

#### `css` := `"{addon_path}/styles/default.css"`
Path to CSS file to use for styling regardless of [`body_format`](#bodyformat-enum)

#### `from_name`: `String`
Sender name
#### `from_address`: `String`
Sender address
#### `to_address`: `String`
Recipient address
#### `subject`: `String`
Subject line

### Methods
#### `submit`
-> `int` <br>
Submits form data in an E-Mail to the recipient and returns HTTP status code of the response.
##### Parameters:
- `fields`: `Dictionary`

#### `generate_body`
-> `String` <br>
Generates the body for the E-Mail
##### Parameters:
- `fields`: `Dictionary` <br>
Output of Form.generate_fields_dict() to populate body

#### `type_to_string`
-> `String` <br>
Converts a type to a string for use in HTML form. <br>
TYPE_STRING -> "text" <br>
TYPE_BOOL -> "checkbox" <br>
TYPE_INT -> "number" <br>
TYPE_FLOAT -> "number" <br>
TYPE_ARRAY -> "select" <br>
TYPE_NIL -> "text"
##### Parameters:
- `type`: `int`
Output of typeof()

#### `get_value`
-> `String` <br>
Returns the value of a node as a string for use in the E-Mail body.

##### Parameters:
- `subject`: `Node`


## `SmtpMailProtocol`: [`MailProtocol`](#mailprotocol-protocol)
Handles form submission and response over the network using Simple Mail Transfer Protocol

### Properties
#### `SecurityType`: `enum`
0. NONE
465. SSL
587. TLS
#### `security_type` := `SecurityType.NONE`
Security Type
Adjusts the port if it is 0, 465 or 587.

#### `use_authentication` := `true`
Authenticate with the mail server
#### `username`: `String`
Username at the mail server
#### `password`: `String`
Password at the mail server

### Methods
#### `_init`
-> `void` <br>
Sets the port based on the security type if it is -1.

#### `submit`
-> `int` <br>
Returns [handle_smtp](#handle_smtp)([generate_body](#generate_body)(fields)).
##### Parameters:
- `fields`: `Dictionary` <br>
Output of Form.generate_fields_dict() to populate body

#### `handle_smtp`
-> `int` <br>
Handles the SMTP request and returns the status code.
##### Parameters:
- `body`: `String` <br>
E-Mail body

## `MailsendSmtpMailProtocol`: [`SmtpMailProtocol`](#smtpmailprotocol-protocol) <br>
Handles form submission and response over the network using [mailsend](https://github.com/muquit/mailsend-go).<br>
Mailsend must be installed.

### Properties
#### `mailsend_executable_path` := `"mailsend-go"`

#### `debug` := `false`
Print debug messages

#### `verifyCert` := `false`
Verify the certificate in connection

#### `log` := `""`
Write log messages to this file

### Methods
#### `handle_smtp`
-> `int` <br>
Calls [mailsend](#mailsend_executable_path--mailsend-go) with the given body and parameters based on the properties and returns the status code.
##### Parameters:
- `body`: `String` <br>
E-Mail body