# UI Blocks


# Blocks

## updateProperty
![updateProperty](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/updateProperty.png?raw=true)

Sets the selected value of the selected UI element to the given input.

## MovePosition
![MovePosition](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/MovePosition.png?raw=true)

Moves the given UI element by the given vector according to the selected option.

Options
* By
  * Moves the local position by the selected vector away from the original position.
* To
  * Moves the local position to the local position specified by the input in the parent container.

## GlidePosition

![GlidePosition](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/GlidePosition.png?raw=true)

Glides the given UI element by the given vector according to the selected option over the period of time specified by the "seconds" input field.

Options
* By
  * Moves the local position by the selected vector away from the original position.
* To
  * Moves the local position to the local position specified by the input in the parent container.

## newUpdateProperty
![newUpdateProperty](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/newUpdateProperty.png?raw=true)

Returns the selected property of the UI element.

## Date
![Date](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/Date.png?raw=true)

Returns the selected date.

This block can be clicked on to show a date picker.

## DateEvalBlock
![DateEvalBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/DateEvalBlock.png?raw=true)

Returns a date after performing a math operation on it.

Input

Left-hand side: A date or date-time block Operator: + or -.

+: shifts a date towards the future
-: shifts a date towards the past Right-hand side: A number to change date by the selected time option.
Time options

Day
Week
Month
Year
Hour
Minute
Second

## GetCloudLinkBlock
![GetCloudLinkBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/GetCloudLinkBlock.png?raw=true)

Uploads to the cloud with the contents from the content input with the specified file name, and returns the resulting URL.

## GetMediaContentFromURLBlock
![GetMediaContentFromURLBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/GetMediaContentFromURLBlock.png?raw=true)

Downloads the content from the selected URL and returns it as a string.

## OpenInBrowserBlock
![OpenInBrowserBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/OpenInBrowserBlock.png?raw=true)

Opens the input link in the web browser in either a new or the current tab.

Window Options
* Current
  * If in WebGL, this option will change the current webpage, meaning that the user will leave the Emachine web page.
* New
  * Opens a new tab.

## DateInputBlock
![DateInputBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/DateInputBlock.png?raw=true)

Returns the selected date.

## EncodeDecodeBlock
![EncodeDecodeBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/EncodeDecodeBlock.png?raw=true)

* Encodes the input text to an encoded UTF-8 string
* Decodes the encoded UTF-8 string 

## EncodeDecodeListBlock
![EncodeDecodeListBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/EncodeDecodeListBlock.png?raw=true)

* Encodes the input text to an encoded UTF-8/ASCII/HEX string
* Decodes the encoded UTF-8/ASCII/HEX/Byte string 

## EscapeBlock
![EscapeBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/EscapeBlock.png?raw=true)

Returns a string after performing a Regex operation on the input text.

Options
* Escape
  * Escapes a minimal set of characters (\, *, +, ?, |, {, [, (,), ^, $, ., #, and white space) by replacing them with their escape codes. This instructs the regular expression engine to interpret these characters literally rather than as metacharacters.
* UnEscape
  * Reverses the transformation performed by the [Escape](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.escape?view=net-9.0) method by removing the escape character ("\") from each character escaped by the method. These include the \, *, +, ?, |, {, [, (,), ^, $, ., #, and white space characters. In addition, the [Unescape](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.unescape?view=net-9.0) method unescapes the closing bracket (]) and closing brace (}) characters.

## BeautifyStringBlock
![BeautifyStringBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/BeautifyStringBlock.png?raw=true)

Returns a "beautified" formatted version of the input string

Options
* JSON
* XML
* Java
  * **NOT IMPLEMENTED**
* Python
  * **NOT IMPLEMENTED**

## ShowContentWithFileBlock
![ShowContentWithFileBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/ShowContentWithFileBlock.png?raw=true)

Downloads a file from a URL in the content input field with the file name specified in the file name input field.

If the file is an image, shows it as a popup.

If the file is a video, shows it as a popup.

## MapFeatureAdditonBlock
![MapFeatureAdditionBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/MapFeatureAdditionBlock.png?raw=true)

Adds the location feature to the selected map.

## MapLocationAddBlock
![MapLocationAddBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/MapLocationAddBlock.png?raw=true)

Adds the address to the map.

## CallElement
![CallElement](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/CallElement.png?raw=true)

Calls the Show/Destroy/Close action on PopUpText/PopUpYesNo/PopUpVideo/PopUpTable/PopUpGauge/LocationMap

## SendElement
![SendElement](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/SendElement.png?raw=true)

Sends an email to the recipient.

## SendEmailBlock
![SendEmailBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/SendEmailBlock.png?raw=true)

Sends an email to the recipient.

## Elements
![Elements](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/Elements.png?raw=true)

Returns the technical name of the given element.

## XYVECTOR
![XYVector](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/XYVECTOR.png?raw=true)

Returns a Vector with x and y coordinates.

## XYZVECTOR
![XYZVECTOR](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/XYZVECTOR.png?raw=true)

Returns a vector with x, y, and z coordinates.

## updateReplicateProperty
![updateReplicateProperty](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/SetAllReplicatedBlock.png?raw=true)

Updates the selected property (in the example, the property is Attributes), for all replicated objects that were made from the original selected object.

## ReplicationBlock
![ReplicationBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/ReplicationBlock.png?raw=true)

Replicates the given game object. The replication will automatically be a sibling of the original game object until its parent is changed.

## ReplicationContainerBlock
![ReplicationContainerBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/ReplicationContainerBlock.png?raw=true)

Replicates the given game object inside of the given container.

## IterateReplicationBlock
![IterateReplicationBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/ForEachReplicated.png?raw=true)

Loops through each replicated object that was created from the selected object. While inside this loop, all references to the selected object and its children will select the current replicated object.

## CreatePDFFromTemplateBlock
![CreatePDFFromTemplateBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/CreatePDFFromTemplateBlock.png?raw=true)

Create a PDF from the given template.

Properties
* From template - The content of another PDF. The style of this PDF will be used for the new PDF.
* Read only - If set to true, the result PDF will be read only. 
* with values - The given keys will attempt to update input fields within the PDF with the corresponding values.

## DownloadBlock
![DownloadBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/DownloadBlock.png?raw=true)

Takes the input data and downloads it with the input file name.

Valid input types
* URL
  * Downloads the data from this URL and uses that as the file content
* AssetTable
  * Converts the table contents into a CSV format
* Plain text
* Excel files (.xls, .xlsx)

Returns the internal file path of the resulting file.

## DownloadWithoutHeadersBlock
![DownloadWithoutHeadersBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/DownloadWithoutHeadersBlock.png?raw=true)

Takes the input data and downloads it with the input file name.

Valid input types
* URL
  * Downloads the data from this URL and uses that as the file content
* AssetTable
  * Converts the table contents into a CSV format
* Plain text
* Excel files (.xls, .xlsx)

If the file content was originally a table, this block will remove the headers from the result CSV.

If the file content was originally a CSV, this block will remove the first line (the headers).

Returns the internal file path of the resulting file.

## DownloadableBlock
![DownloadableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/DownloadableBlock.png?raw=true)

Takes the input data and downloads it with the input file name.

Valid input types
* URL
  * Downloads the data from this URL and uses that as the file content
* AssetTable
  * Converts the table contents into a CSV format
* Plain text
* Excel files (.xls, .xlsx)

Returns the file data of the resulting file.

## DownloadableWithoutHeadersBlock
![DownloadableWithoutHeadersBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/DownloadableWithoutHeadersBlock.png?raw=true)

Takes the input data and downloads it with the input file name.

Valid input types
* URL
  * Downloads the data from this URL and uses that as the file content
* AssetTable
  * Converts the table contents into a CSV format
* Plain text
* Excel files (.xls, .xlsx)

If the file content was originally a table, this block will remove the headers from the result CSV.

If the file content was originally a CSV, this block will remove the first line (the headers).

Returns the file data of the resulting file.

# AnimationBlock

The AnimationBlock can be used to change the selected property to an end value over a period of time. The property will change/loop until the execution of the blocks it contains is completed, then it will reset the property to its original value.

![AnimationBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/AnimationBlock.png?raw=true)

## Animation Speed

Determines how fast the animation gets to its endpoint.

* Very Slow - 2 seconds
* Slow - 1 second
* Medium - 0.5 seconds
* Fast - 0.3 seconds
* Very Fast - 0.1 seconds

## Animation Effects
* Color
  * Type: Color
  * Tweens the color property of the object to the input color
* Fade
  * Type: Number between 0.0 and 1.0
    * 0 is transparent. 1 is opaque.
  * Tweens the transparency of the color
* Jump
  * Type: Vector2
  * Additional Properties
    * Num of Jumps
      * Type: Integer
      * How many times the element should jump before reaching its endpoint
    * Jump Power
      * Type: Number
      * How high the element should go per jump
  * Changes the absolute position to the endpoint by "jumping" to it
* Local Jump
  * Type: Vector2
  * Additional Properties
    * Num of Jumps
      * Type: Integer
      * How many times the element should jump before reaching its endpoint
    * Jump Power
      * Type: Number
      * How high the element should go per jump
  * Changes the local position to the endpoint by "jumping" to it
* Local Move
  * Type: Vector2
  * Changes the local position to the endpoint
* Local Move X
  * Type: Number
  * Changes the local X position to the end value
* Local Move Y
  * Type: Number
  * Changes the local Y position to the end value
* Move
  * Type: Vector2
  * Changes the absolute position to the endpoint
* Move X
  * Type: Number
  * Changes the absolute X position to the end value
* Move Y
  * Type: Number
  * Changes the absolute Y position to the end value
* Punch Position
  * Type: Vector2
  * Moves the absolute position to the end value before bouncing back to its original position
* Punch Rotation
  * Type: Number
  * Moves the angle to the end value before quickly bouncing back to its original rotation
* Punch Scale
  * Type: Vector2
  * Changes the scale to the end value before quickly bouncing back to its original scale
* Rotate
  * Type: Number (angle in degrees)
  * Loops until inner blocks are complete
  * Changes the angle of the element
* Scale
  * Type: Vector2
  * Changes the scale of the element
* Scale X
  * Type: Number
  * Changes the horizontal scale of the element
* Scale Y
  * Type: Number
  * Changes the vertical scale of the element
* Shake Position
  * Type: Number
  * Loops until inner blocks are complete
  * Additional properties
    * Vibrato
      * Type: Number
      * How quickly the element shakes
    * Fade out
      * Type: Boolean
      * If set to true, the shake intensity will get weaker towards the end of the duration
  * Shakes the element's position around the original position with the given intensity for the duration of the animation
* Shake Rotation
  * Type: Number
  * Loops until inner blocks are complete
  * Additional properties
    * Vibrato
      * Type: Number
      * How quickly the element shakes
    * Fade out
      * Type: Boolean
      * If set to true, the shake intensity will get weaker towards the end of the duration
  * Shakes the element's rotation around the original position with the given intensity for the duration of the animation
* Shake Scale
  * Type: Number
  * Loops until inner blocks are complete
  * Additional properties
    * Vibrato
      * Type: Number
      * How quickly the element shakes
    * Fade out
      * Type: Boolean
      * If set to true, the shake intensity will get weaker towards the end of the duration
  * Shakes the element's scale around the original position with the given intensity for the duration of the animation
* Shrink Expand  
  * Type: Vector2
  * Loops until inner blocks are complete
  * Changes the scale to the end value and back to its original value until execution of the inner blocks are complete
* Shrink Expand X
  * Type: Number
  * Loops until inner blocks are complete
  * Changes the scale to the end value and back to its original value until execution of the inner blocks are complete
* Shrink Expand Y
  * Type: Number
  * Loops until inner blocks are complete
  * Changes the scale to the end value and back to its original value until execution of the inner blocks are complete
* Text
  * Type: String
  * Changes the text of the game object to the end value

# UI Element Properties

## Common Properties

* AlignParentSize - **TODO**
* Attributes
  * Type: Any
  * Set an individual attribute for the element
* Attributes-All
  * Type: Dictionary
  * Sets attribute values for each key, if the key matches an attribute name
* Border
  * BorderWidth
    * Type: Number
    * The width of the border in pixels.
  * BorderColor
    * Type: Color/Text (that can be parsed to a color)
    * The color of the border.
* Color
  * Type: Color/Text (that can be parsed to a color)
  * Text color
* CopyFormat
  * Type: Elements block (UI Element) of the same type as the current element
  * When called, the input UI element will set its visual elements to match the properties of the current element. (This does not include text value)
* DestroySiblings
  * Type: Boolean
  * Set to true to destroy siblings
* DestroySelf
  * Type: Boolean
  * Set to true to destroy self
* DestroyParent
  * Type: Boolean
  * Set to true to destroy parent
* DestroyChildren
  * Type: Boolean
  * Set to true to destroy children
* Name
  * Type: Text
  * The internal name of the UI element used for code. This value can't be updated from Blockly.
* LogicName
  * Type: Text
  * The "human-readable" name of the UI element. This value can be updated from Blockly, and it won't affect most core functionality.
* Position
  * Type: Vector2
  * The local position of the element within its parent container
    * Left edge: X position of -0.5
    * Right edge: X position of 0.5
    * Bottom edge: Y position of -0.5
    * Top edge: Y position of 0.5
* Position X
  * Type: Number
  * The local X position of the element within its parent container
    * Left edge: X position of -0.5
    * Right edge: X position of 0.5
* Position Y
  * Type: Number
  * The local Y position of the element within its parent container
    * Bottom edge: Y position of -0.5
    * Top edge: Y position of 0.5
* Absolute Position
  * Type: Vector2
  * The screen position of the element
    * Left edge: X position of -0.5
    * Right edge: X position of 0.5
    * Bottom edge: Y position of -0.5
    * Top edge: Y position of 0.5
* Absolute Position X
  * Type: Number
  * The screen X position of the element
    * Left edge: X position of -0.5
    * Right edge: X position of 0.5
* Absolute Position Y
  * Type: Number
  * The screen Y position of the element
    * Bottom edge: Y position of -0.5
    * Top edge: Y position of 0.5
* ParentContainer
  * Type: Elements block (UI Element)
  * Sets the parent of this UI element
* isBorder
  * **NOT AVAILABLE (as of April 21, 2025)**
  * Type: Boolean  
  * Set to true to display a border around this UI element
* ImageSource
  * Type: Text
  * Downloads an image from the URL and sets the image component of the element to the result
* SourceAsset
  * Type: Text
  * Downloads an image from the URL and sets the image component of the element to the result
* ShowCard
  * Type: Boolean
  * Create a popup card of this UI element
* Font
  * **NOT CURRENTLY AVAILABLE (as of April 21, 2025)**
  * Type: Font
  * Font of text inside the element
* FontSize
  * Type: Number
  * Size of text inside the element
* FontStyle
  * **NOT CURRENTLY AVAILABLE (as of April 21, 2025)**
  * Type: Font Style
  * Style (normal, bold, italic) of text inside the element
* RoundCorner
  * Type: Number (from dropdown)
  * A value from [0, 10], where 0 is a sharp corner and 10 will result in the smallest dimension resembling a circle. Supported UI elements are: Images, Buttons, Dropdowns, Input Fields
* TouchSensitive - **NOTE: Currently does nothing**
* isDraggable
  * Type: Boolean
  * Set to true to allow the element to be dragged on the screen by holding down on it with a finger
* isVisible
  * Type: Boolean
  * Set to false to hide, set to true to show
    * Internally, this sets the scale of the UI element to 0
* isActive
  * Type: Boolean
  * Set to false to hide, set to true to show. If UI element is a canvas, switch to that canvas

## Popups
* PopupResponse - **TODO**
* CallingObject
  * Type: Element
  * The game object that created this popup
* PopupMessage
  * Type: Text
  * The message displayed on the popup element

## Image
* Barcode
  * Type: Text
  * The image will change its picture to a Code 128 barcode if you assign a value to it.
* QR code
  * Type: Text
  * The image will change its picture to a QR code if you assign a value to it.

## Button
* InfoValue - **NOTE: Currently does nothing**
* Clicked
  * Type: Boolean
  * Set to true to select the button and have its "Clicked" event fire
* IsCameraAction
  * Type: Boolean
  * If set to true, opens the camera on button click
* MediaType
  * Type: Text
  * The type of the asset assigned to this button
* MediaContent
  * Type: Text
  * The content of the asset assigned to this button
* MediaName
  * Type: Text
  * The name of the asset assigned to this button

## Date Input Field
* Day
  * Type: Integer
  * Numeric day of the current month
* Date
  * Type: Text
  * A text representation of the date
* DateFormat
  * Type: Text
  * The date format that will be returned for the Date property
  * [This link contains information on supported date formats](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings)
* Month
  * Type: Integer/Text
  * Can be set as either a number between 1-12 or the name of a month
* Year
  * Type: Integer
* WeekStartDate - **NOTE: Currently does nothing**
* WeekEndDate - **NOTE: Currently does nothing**

## Input Field
* Label
  * Type: Text
  * The actual (non-placeholder) text of the input field. This is what the device's keyboard edits.
* TextColor
  * Type: Color/Text (that can be parsed as a color)
  * Color of text
* Color
  * Type: Color/Text (that can be parsed as a color)
  * Color of background
* ReadOnly
  * Type: Boolean
  * Set to true to be read only, set to false to be interactable
* SetFocus
  * Type: Boolean
  * When set to true, immediately selects this input field

## Search Input Field
* ResultList
  * Type: List of Text
  * A list of every option that can be searched through

## Dropdown
* OptionList
  * Type: List of Text
  * Options that the user sees and can select from
* LinkedList
  * Type: List of Text
  * Linked values that correspond to each item and can be access with the 'LinkedAtIndex' property
* LinkedLists
  * Type: Dictionary of LinkedList
  * A dictionary of all linked lists. An individual linked list can be accessed with the assigned key.
* SelectedItem
  * Type: Text
  * The currently selected option
  * You can set this item, if the given input matches an option in the option list, the dropdown will select that item, otherwise it will leave the item alone.
* LinkedItem
  * Type: Text
  * Returns the linked item from the linked list with the 'listKey' key. This item corresponds with the currently selected option.
* SelectedItemAt
  * Type: Integer
  * The index of the currently selected item
* ItemBorderColor
  * Type: Color
  * The color of the separator between the dropdown and the list, and the options in the list
* ItemBorderWidth
  * Type: Number
  * The width of the item separators
* ItemSeparation
  * Type: Number
  * The space in between the dropdown options
* IconList
  * Type: List of Text
  * A list of image URLs that are displayed to the left of the text of the option if icons are enabled. The icons map 1-to-1 to options by index.
* isIcon - **List only, to be implemented** - If set to true, show icons to the left of the option. Otherwise, hide icons.
* DefaultIcon - **List only, to be implemented** - The image URL of default icons for options. If the option doesn't have an icon or the image URL could not be downloaded, use this URL as the icon instead.

## Text
* Label
  * Type: Text
  * The displayed text
* HyperLink
  * Type: Text
  * The link this text takes the user if pressed

## Slider
* HandleColor
  * Type: Color
  * The color of the circular handle
* FilledColor
  * Type: Color
  * The color of the area that the current value goes up to
* Background Color
  * Type: Color
  * The color of the area that the current value does not go up to
* CurrentValue
  * Type: Number
  * The current value of the slider
* MaxValue
  * Type: Number
  * The maximum value of the slider
* MinValue
  * Type: Number
  * The minimum value of the slider
* ReadOnly
  * Type: Boolean
  * If set to true, the slider can't be interacted with

## Toggle
* IsOn
  * Type: Boolean
  * The current value of the toggle
* ReadOnly
  * Type: Boolean
  * If set to true, the slider can't be interacted with

## Map
* isVisible
  * Type: Boolean
  * Set to true to make a new popup map, set to false to close the map
* MapRefresh
  * Type: Boolean
  * Set to true to refresh the map (Note: Will also refresh if set to false)