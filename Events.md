# Events

Blockly events are block containers that execute the blocks contained in them when their corresponding event is triggered. These blocks can be used to react to events as soon as they happen.

# Blocks

## GlobalVariables

![Global Variables](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/GlobalVariables.png?raw=true)

The blocks contained in this block are executed when the application loads and executed before any other blockly code. This block is typically used to initialize states that should be set to an initial state before use, most notably certain variables.

## simpleEvent

Each UI element has events associated with it. When that event is triggered for that specific instance, it executes the blocks inside.

### Canvas/Panel Events

![Canvas Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/CanvasEvents.png?raw=true)
![Panel Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/simpleEvent-Panel.png?raw=true)

Canvas and Panels do not have any events associated with them.

### Button Events

![Button Event](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/simpleEvent-Button.png?raw=true)

Buttons have three events: click, long press, and media select.

Click is triggered when the button is clicked.

Long press is triggered when the button is held down for one second.

### Date Input Field Events

![Date Input Field](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/DateInputFocusEvents.png?raw=true)

Date input field has two events: GotFocus and LostFocus.

GotFocus is triggered when a new date is selected.

LostFocus is triggered when the input field is currently selected and another UI element is selected.

### Dropdown Event

![Dropdown Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/DropdownEvents.png?raw=true)

Dropdown has one event: ItemSelected, which is triggered when an item is selected in the dropdown.

### Input Field Events

![Input Field Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/InputFieldEvents.png?raw=true)

Input Field has two events: GotFocus and LostFocus,

GotFocus is triggered when new input is entered in the input field.

LostFocus is triggered when the input field is deselected.

### Map Events

![Map Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/MapEvents.png?raw=true)

Map has one event: LocationClicked.

LocationClicked is triggered when the user clicks on a set location.

### PopupEvents

![Popup Gauge Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/PopupGaugeEvents.png?raw=true)
![Popup Table Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/PopupTableEvents.png?raw=true)
![Popup Text Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/PopupTextEvents.png?raw=true)
![Popup Yes No Menu Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/PopupYesNoEvents.png?raw=true)

Popup Gauge, Table, Text, and Yes No Events have two events: Close and Show.

Close is called when the popup is closed.

Show is called when the popup is displayed.

![Popup Video Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/PopupVideoEvents.png?raw=true)

In addition to Close and Show, Popup Videos also have the Play, Pause, and Stop events.

Play is called when the video starts or resumes playback.

Pause is called when the video is paused.

Stop is called when the video finishes.

### Search Input Field Events

![Search Input Field Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/SearchInputFieldEvents.png?raw=true)

Search Input Field has two events: Type and ItemSelect.

TODO: Type

ItemSelect is called when an item is selected.

### Slider Events

![Slider Events](https://github.com/jituhooda/blocklyhelp/blob/main/Images/EventBlocks/SliderEvents.png?raw=true)

Slider has one event: ValueChange

ValueChange is called when the slider's value is changed by moving it.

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