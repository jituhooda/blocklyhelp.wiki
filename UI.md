# UI Blocks


# Blocks

## updateProperty
![updateProperty](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/updateProperty.png?raw=true)

Sets the selected value of the selected UI element to the given input.

## MovePosition
![MovePosition](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/MovePosition.png?raw=true)

Moves the given UI element by the given vector.

## newUpdateProperty
![newUpdateProperty](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/newUpdateProperty.png?raw=true)

Returns the selected property of the UI element.

## Date
![Date](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/Date.png?raw=true)

Returns the selected date.

## DateEvalBlock
![DateEvalBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/DateEvalBlock.png?raw=true)

Returns a modified date.

## GetCloudLinkBlock
![GetCloudLinkBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/GetCloudLinkBlock.png?raw=true)

## GetMediaContentFromURLBlock
![GetMediaContentFromURLBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/GetMediaContentFromURLBlock.png?raw=true)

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

## ShowContentWithFileBlock
![ShowContentWithFileBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/ShowContentWithFileBlock.png?raw=true)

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

## ReplicationBlock
![ReplicationBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/UI/ReplicationBlock.png?raw=true)

Replicates the given game object.

# UI Element Properties

## Common Properties

* AlignParentSize
* Color
* DestroySiblings - Set to true to destroy siblings
* DestroySelf - Set to true to destroy self
* DestroyParent - Set to true to destroy parent
* DestroyChildren - Set to true to destroy children
* ParentContainer - Sets the parent of this UI element
* isActive - Set to false to hide, set to true to show. If UI element is a canvas, switch to that canvas
* isBorder - Set to true to display a border around this UI element
* isDraggable - Set to true to allow the element to be dragged on the screen by holding down on it with a finger
* isVisible - Set to false to hide, set to true to show

## Image
* Barcode: the image will change its picture to a Code 128 barcode if you assign a value to it.
* QR code: the image will change its picture to a QR code if you assign a value to it.