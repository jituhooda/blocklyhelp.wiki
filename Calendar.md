# Calendar UI Element

A **Calendar** element provides a comprehensive scheduling interface directly within your application. Like other UI components, it supports **Transform**, **Properties**, and **Attributes** for basic configuration. However, the Calendar also comes with specialized features for **Default View**, **Zoom Level**, and custom styling for **Headers**, **Week**, and **Day** layouts—enabling advanced scheduling and booking functionality.

---

## Key Characteristics

1. **Full-Blown Calendar Interface**  
   - Displays daily, weekly, or monthly views.  
   - Users can easily navigate dates (forward/backward) and see available or booked time slots.

2. **Common Properties**  
   - **Transform**: Control the Calendar’s size and position (px or %). See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Manage visibility, element ID, etc. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes**: Store custom metadata for advanced logic, if needed. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
  - (See the [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for more information.)

3. **Advanced Scheduling**  
   - These settings are done while using the application on cellphone or web browser.
   - Ideal for admins to configure their availability (dates, times, recurring patterns).  
   - Users can book time slots based on admin-defined constraints, preventing double-booking.

---

## Additional Calendar Properties

From the provided screenshots, the Calendar includes extra fields in its configuration panel:

### 1. Default View
- **Description**: A dropdown that sets the initial display mode of the calendar.  
- **Options**: **Month**, **Week**, or **Day**.  
- **Usage**: Choose which view the user sees first when the calendar loads (e.g., a week-at-a-glance vs. the entire month).

### 2. Color Theme
- **Description**: Pick the main color scheme for the calendar’s background or highlight.  
- **Usage**: Choose from a color palette to match your app’s branding.

### 3. Zoom
- **Description**: An integer that determines how “zoomed in” the calendar appears.  
- **Usage**: For a day or week view, a higher zoom might enlarge timeslots. In a month view, it could adjust the overall scale.

### 4. LibraryFeature, GroupFeature, RepeatFeature
- **Description**: Checkboxes enabling advanced scheduling capabilities:
  - **LibraryFeature**: Potentially used to store and reuse event templates or recurring blocks.  
  - **GroupFeature**: May allow multi-user or group scheduling on the same calendar.  
  - **RepeatFeature**: Facilitates repeating events or availability patterns (e.g., every Monday at 9 AM).
- **Usage**: Toggle these on if your application requires these advanced capabilities.  

### 5. Custom Layout Sections
The Calendar has **three** distinct configuration sections for layout and styling: **Headers**, **Week**, and **Day**. Each section lets you set:

- **Background**: A color swatch for the header row, weekly row, or daily timeslot background.  
- **Height**: The vertical space allocated to each portion (e.g., header height = 100px).  
- **Family & Font Styles**: Pick a font family (Arial, etc.), and apply bold, italic, underline, or strikethrough.  
- **Size & Color**: Adjust text size (e.g., 14px) and color.  
- **Alignment**: Set text alignment (left, center, right, justify).

#### Headers
- Controls the top strip where date headings (e.g., “Sun Jan 5”) are displayed.  

#### Week
- Defines how each weekday column (or row) is styled, including background color for that day, text formatting, etc.

#### Day
- Sets the appearance of daily timeslots, including text alignment for hour labels (e.g., “8 AM,” “9 AM”).

---

## Defining Availability & Booking

Beyond visual customization, the **Calendar** element supports:

1. **Admin Availability**  
   - Admins can define open slots across specific dates (e.g., “Next 2 months on Mon/Tue/Thu between 9 AM and 5 PM PST”).  
   - Time slots can be configured in increments (e.g., 30 minutes or 1 hour).  
   - If a slot is booked, it displays as “busy,” preventing double-booking.

2. **User Booking**  
   - Users see only the available slots based on the admin’s schedule.  
   - Clicking an open slot can trigger an event (e.g., show a booking form, call an API) to finalize an appointment.  
   - Once booked, that time slot disappears or is marked unavailable for other users.

3. **Recurring Slots**  
   - If **RepeatFeature** is enabled, the admin can set recurring availability (e.g., “Every Friday for the next year, 2–4 PM”).  
   - Booked occurrences appear consistently in all relevant weeks/days.

4. **Multi-Device Support**  
   - The Calendar is responsive, so it can be used in a **cellphone** environment or a **web** browser with consistent functionality.

---

## Configuration Steps

1. **Drag & Drop Calendar**  
   - From **UI Elements**, drag **Calendar** into a Panel on your canvas.

2. **Adjust Common Properties**  
   - Under **Transform**, position the calendar.  
   - In **Properties**, set visibility, ID, etc., as needed.

3. **Set Additional Properties**  
   - **Default View**: Pick **Month**, **Week**, or **Day**.  
   - **Color Theme**: Select a primary hue for the interface.  
   - **Zoom**: Control how large or small the cells appear.  
   - **LibraryFeature / GroupFeature / RepeatFeature**: Enable if your scenario requires these advanced capabilities.

4. **Customize Headers / Week / Day Layout**  
   - In the configuration panel, switch among **Headers**, **Week**, and **Day** tabs.  
   - Adjust background color, height, font, text size, color, and alignment to your preference.

5. **Define Availability (Admin)**  
   - Inside your app logic or a dedicated screen, you can set blocks of free time for the admin. For instance:  
     - Monday 9 AM–5 PM PST for 1-hour slots.  
     - Repeats every week for 2 months.

6. **Save & Test**  
   - **Save** your changes, launch the **Web Viewer** or open the app on a device.  
   - Confirm the default view is correct and the styling matches your design.  
   - Check that booked slots display as busy and users can’t double-book them.

---

## Best Practices

- **Consistent Time Zone Handling**  
  - If your application has global users, clarify which time zone is being used or implement time zone conversions.

- **Use Zoom Wisely**  
  - If you expect day-long or multi-day events, a moderate zoom prevents the calendar from being too cramped or too large.

- **Encourage Recurring Scheduling**  
  - If your admin frequently has the same hours open each week, enabling the **RepeatFeature** streamlines management.

- **Clarify Booking Mechanism**  
  - Decide what happens when a user selects a free slot (e.g., opens a booking form, calls an API, sends a notification).  
  - Ensure the slot is marked busy upon successful booking, so others cannot select it.

- **Leverage Styling**  
  - Brand your headers, weekdays, and day cells with matching colors, fonts, and layout to create a polished, professional look.

---

By configuring **Default View**, customizing the **Headers**, **Week**, and **Day** sections, and utilizing advanced scheduling features, you can deliver a robust Calendar experience that handles everything from basic date displays to sophisticated availability and booking scenarios. Whether for internal staff scheduling or public-facing reservations, the Calendar UI element provides a versatile and visually appealing solution.

---

## Blocks

### FieldDateBlock
![Image of the FieldDateBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/FieldDateBlock.png?raw=true)

Returns the selected date.

This block can be clicked on to show a date picker.

### FieldDateTimeBlock
![Image of the FieldDateTimeBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/FieldDateTimeBlock.png?raw=true)

Returns the selected date and time.

This block can be clicked on to show a date and time picker.

### FieldTimeBlock
![Image of the FieldTimeBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/FieldTimeBlock.png?raw=true)

Returns the selected time.

This block can be clicked on to show a time picker.

### DateInputBlock
![Image of the DateInputBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/DateInputBlock.png?raw=true)

Returns a **date** in the specified **format**

There is a date dropdown that allows the user to select a type of date.
* Calendar - Allows the user to select a preset date from a date picker
* Today
* Tomorrow
* Yesterday

[See the .NET documentation for more information on date/time format strings.](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings)

### TimeInputBlock
![Image of the TimeInputBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/TimeInputBlock.png?raw=true)

Returns a **time** in the specified **format**.

There is a time option that allows the user to select the type of time.
* NOW
* Time - Allows the user to select a preset time from a time picker

[See the .NET documentation for more information on date/time format strings.](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings)

### DateTimeInputBlock - **NOT IMPLEMENTED**
![Image of the DateTimeInputBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/DateTimeInputBlock.png?raw=true)

Returns a **date-time** in the specified **format**

There is a date-time dropdown that allows the user to select a type of date-time.
* CalendarTime - Allows the user to select a preset date and time from a date picker and time picker
* Now
* Today - The date is set to the current date at run time, but the time is set from Blockly
* Tomorrow - The date is set to the date after the current date at run time, but the time is set from Blockly
* Yesterday - The date is set to the date before the current date at run time, but the time is set from Blockly

[See the .NET documentation for more information on date/time format strings.](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings)

### DateEvalBlock
![Image of the DateEvalBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/DateEvalBlock.png?raw=true)

Returns a **date** after performing a math operation on it.

**Input**

Left-hand side: A **date** or **date-time** block
Operator: **+** or **-**.
  * +: shifts a date towards the future
  * -: shifts a date towards the past
Right-hand side: A **number** to change date by the selected time option.

Time options
* Day
* Week
* Month
* Year
* Hour
* Minute
* Second

### setCalendarProperty

![Image of the SetCalendarEventProperty block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/SetCalendarEventProperty.png?raw=true)

It will set the selected property to the value you set here. The properties that can be changed are the following:

![Image of the SetCalendarEventProperty properties](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/SetCalendarEventProperty2.png?raw=true)

Note: It will not save the event in database after updating it, just updates the cache in app.

### getCalendarProperty
![Image of the getCalendarProperty block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/getCalendarProperty.png?raw=true)

Returns the selected property or sub-property, if applicable of the selected calendar.

* Properties
  * CurrentEvent
    * [See event properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/Calendar#event-properties)
  * Event
    * [See event properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/Calendar#event-properties)
  * Location
    * The location of the event
    * Subproperties
      * OptionList
      * LinkedLists
  * Participants
    * [See event property details for more information.](https://github.com/jituhooda/blocklyhelp/wiki/Calendar#event-properties)
  * Attributes
    * [See common UI element properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/UI#common-properties)
  * Attributes-All
    * [See common UI element properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/UI#common-properties)
  * ParentContainer
    * [See common UI element properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/UI#common-properties)
  * isActive
    * [See common UI element properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/UI#common-properties)
  * isVisible
    * [See common UI element properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/UI#common-properties)
  * LogicName
    * [See common UI element properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/UI#common-properties)

### setCalendarEventBlock
![Image of the setCalendarEventBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/setCalendarEventBlock.png?raw=true)

Sets the value of an event property to the given input.

[See event properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/Calendar#event-properties)

### getCalendarEventBlock
![Image of the getCalendarEventBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/getCalendarEventBlock.png?raw=true)

Gets the value of an event property.

[See event properties for more information.](https://github.com/jituhooda/blocklyhelp/wiki/Calendar#event-properties)

### DeleteCalendarEvent

![Image of the Calendar Event block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/DeleteCanderEventById.png?raw=true)

This block will delete the event associated with provided id (if present) from the database and refresh the calendar.

### GetCalendarRecordsBlock
![Image of the GetCalendarRecordsBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/GetCalendarRecordsBlock.png?raw=true)

Returns a **List of dictionaries**, where each dictionary represents an event with the following key-value pairs:

* id
  * Type: Text
* ownerEmail
  * Type: Text
* title
  * Type: Text
* color
  * Type: Color string
* startDateTime
  * Type: Text with the format "yyyy-MM-dd HH:mm:ss"
* endDateTime
  * Type: Text with the format "yyyy-MM-dd HH:mm:ss"
* duration
  * Type: Number (in minutes)
* selectedTimeZone
  * Type: Text
* notes
  * Type: Text
* repeatMode
  * Type: Text, possible values: None, Daily, Weekly, Monthly, Annually, Weekday
* repeatdetails
  * Type: Text
* isFullDay
  * Type: Boolean
* isGroup
  * Type: Boolean
* groupId
  * Type: Text
* location
  * Type: Text
* inLibrary
  * Type: Boolean
* participants
  * Type: List of Participants
    * [See event property details for more information.](https://github.com/jituhooda/blocklyhelp/wiki/Calendar#event-properties)
* notifications
  * Type: List of Notifications
    * Notification Details
      * Id
        * Type: Text
      * NotificationType
        * Type: Text
          * Values: Notification, Email
      * LengthType
        * Type: Text
          * Values: Minutes, Hours, Days, Weeks
      * LengthCount
        * Type: Number

### CreateCalendarEventBlock

![Image of the Create Calendar Event block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/CreateCalendarEventWithData.png?raw=true)

This block will create a new event from the provided data. The data should be in a dictionary form with at least the following values in them:

1. Title
2. Start Time
3. End Time/Duration

The user calling this block will be marked as the owner of the created event.

### UpdateCalendarEventBlock

![Image of the UpdateCalendarEvent block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/UpdateCalendarEvent.png?raw=true)

It will update the calendar with provided data in database and refresh the calendar. There are 2 options for using this block.
Without id (Above picture): 
1. It will update the event with id provided in the data
2. With id (Picture below): It will take the data from provided field and update that data into the event id provided separately.

![Image of the UpdateCalendarEvent block with the optional ID field](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/UpdateCalendarEventWithId.png?raw=true)

### EventScheduleChangeBlock

![Image of the QuickDuration/TimeAdjustment block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/QuickDurationTimeAdjustment.png?raw=true)

This block allows you to make quick changes to the event time duration or quickly adjust start time. There are 4 modes for this block:
1. Move Down: Move the start time of the event forward by a specific duration. (The duration of event itself remains same)
2. Move Up: Move the start time of the event backward by a specific duration. (The duration of event itself remains same)
3. Stretch: Increase the duration of event by provided value.
4. Squeeze: Decrease the duration of event by provided value.

![Image of the QuickDuration/TimeAdjustment move/adjust options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/QuickDurationTimeAdjustmentOptions.png?raw=true)

The duration for increase/decrease has 3 modes as well:
1. Minutes: Use the given number as minutes
2. Hours: Use the given number as hours
3. Days: Use the given number as days

![Image of the QuickDuration/TimeAdjustment time options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/QuickDurationTimeModes.png?raw=true)

### CalendarClickedEvent

![Image of the GetClickedEvent block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/GetClickedEvent.png?raw=true)

Returns the event of the calendar which is clicked (Will only work with Calendar Event Click Callback)

![Image of the GetClickedEvent callback](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/GetClickedEventCallback.png?raw=true)

### CalendarWhereAndOr
![Image of the CalendarWhereAndOr block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/CalendarWhereAndOr.png?raw=true)

Performs a logical operation on two CalendarWhereOperator blocks or nested CalendarWhereAndOr blocks.

Options
* AND: Returns true if both left and right hand operands evaluate to true, else returns false
* OR: Returns true if either left or right hand operands evaluate to true, else returns false

### CalendarWhereOperator
![Image of the CalendarWhereOperator block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/CalendarWhereOperator.png?raw=true)

Compares the an event property with an input value and returns the result in the form of a boolean.

### OpenEventWithId

![Image of the Create Calendar Event block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/OpenEventDetailsPage.png?raw=true)

This block will open the event details page for the provided event id (if present in database).

### GetAvailableScheduleBlock
![Image of the GetAvailableScheduleBlock block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/GetAvailableScheduleBlock.png?raw=true)

Returns a list of start date times in the format "yyyy-MM-dd HH:mm:ss" where there are no events from the start date time and the end date time

### GetAvailableEventsByUserBlock

![Image of the Create Calendar Event block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/OpenEventBookingPage.png?raw=true)

This block will open the event booking page by using the provided arguments: 
1. Event Owner: With whom you are trying to an event (User Email)
2. Event Name: Which event you are looking to book (Owner provided name. Should have been created by the owner in their calendar manager)

The booking page will open from this only if all the conditions mentioned are met:
1. Owner email exists.
2. Owner has created an event in their calendar manager using the event name.
3. Owner has allowed bookings for the said event name.
4. Owner has created availabilities for the said event name.
5. Owner has free slots available for the said event name.

An error message with relevant error will be displayed if any of the said conditions are not met.

### setPopupStyleBlock

![Image of the Set Calendar Popups Theme block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/SetCalendarPopupsTheme.png?raw=true)

This block allows you to set popup style of the following pages:
1. Participants: Event Booking Page
2. Calendar Admin: Calendar Manager Page

![Image of the Set Calendar Popups Theme block options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/SetCalendarPopupsThemePage.png?raw=true)

You can set the theme of these pages from the popup style modal. You will have these 3 options for themes:
1. Light
2. Dark
3. Custom
a. Participants
![Image of the Set Calendar Popups Theme dark theme with custom options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/SetCalendarPopupsDark.png?raw=true)
b. Calendar Admin
![Image of the Set Calendar Popups Theme light theme with custom options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/CalendarBlocks/SetCalendarPopupsLight.png?raw=true)

## Event Properties

Calendar events in Blockly have their own set of properties.

* Id
  * Type: Text
* Title
  * Type: Text
* Participants
  * Type: Dictionary with the following keys
    * Id
      * Type: Text
    * Email
      * Type: Text
    * Organizer
      * Type: Boolean
    * CanModify
      * Type: Boolean
    * canInviteOthers
      * Type: Boolean
    * canSeeGuestList
      * Type: Boolean
* Color Code
  * Type: Color
* Start Time
  * Type: DateTime
* End Time
  * Type: DateTime
* TimeZone
  * Type: Text
* Notes
  * Type: Text
* Duration
  * Type: Number (in minutes)
* Organizer
  * Type: Text
* RepeatMode
  * Type: Text, possible values: None, Daily, Weekly, Monthly, Annually, Weekday
* isFullDay
  * Type: Boolean
* isGroup
  * Type: Boolean
* inLibrary
  * Type: Boolean
* Location
  * Type: Text
* GroupId
  * Type: Text