# Events

Blockly events are block containers that execute the blocks contained in them when their corresponding event is triggered. These blocks can be used to react to events as soon as they happen.

# Blocks

## GlobalVariables

![Global Variables](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/GlobalVariables.png?raw=true)

The blocks contained in this block are executed when the application loads and executed before any other blockly code. This block is typically used to initialize states that should be set to an initial state before use, most notably certain variables.

## simpleEvent

TODO

## simpleTouchEvent

![Touch Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/simpleTouchEvent.png?raw=true)

This is executed when the UI element in input 1 overlaps with the UI element in input 2.

## TableRowClickEvent

![Table Row Click Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/TableRowClickEvent.png?raw=true)

This is executed when the user touches a row in a table. This also automatically sets the following Table variables: CellClickedColumn, CellClickedValue, get clicked row as lookup.

## TapEvent

![Tap Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/TapEvent.png?raw=true)

This is executed when the user taps the phone screen with either one finger, or quickly double taps with one finger.

## DragEvent

![Drag Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/DragEvent.png?raw=true)

This is executed when the user slowly drags the screen in the specified direction. Dragging is slower than swiping. For swiping motions, use the Swipe Event instead.

## SwipeEvent

![Swipe Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/SwipeEvent.png?raw=true)

This is executed when the user swipes the screen in the specified direction.

## PinchEvent

![Pinch Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/PinchEvent.png?raw=true)

This is executed when the user pinches the screen with two fingers in the specified direction.

## TwistEvent

![Twist Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/TwistEvent.png?raw=true)

This is executed when the user twists the phone in the specified direction.