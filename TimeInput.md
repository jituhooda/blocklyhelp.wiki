# TimeInputField UI Element

A **TimeInputField** allows users to set or pick a specific time, often displayed as hours, minutes, and AM/PM selectors (or 24-hour format, if enabled). Like the **Button** UI element, it inherits eMachine Labs’ **common properties**—**Transform**, **Properties**, and **Attributes**—but offers additional settings for customizing time format, intervals, default “Now” behavior, and more. It also provides a **Label** text field that displays a title or description for the time picker.

---

## Key Characteristics

1. **Interactive Time Selection**  
   - Users can choose an hour, minute, and AM/PM (or use 24-hour “Military Time”) from a scrollable picker.

2. **Common Properties**  
   - **Transform**: Position and size the field (pixels or percentages). See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Control visibility, element ID, logic name, etc. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes**: Store custom data or references for advanced logic. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
   - (*See [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) for more details.*)

3. **Label** (Similar to Text-Based Elements)  
   - **Description**: A short string that identifies or describes the TimeInputField (e.g., “Select a Time”).  
   - **Usage**: Style this label (font, color, size, alignment) like any text element.  
   - **Note**: This label is distinct from the time picker itself, providing a descriptive prompt.

---

## Additional Time-Specific Properties

From the provided screenshots, TimeInputField includes these specialized configurations:

1. **Military Time**  
   - **Description**: Toggles between 12-hour (AM/PM) and 24-hour (often called “military”) formats.  
   - **Usage**: Check **Military Time** if you want users to pick hours from 0–23 instead of 1–12 plus AM/PM.

2. **Minute Interval**  
   - **Description**: Sets the step increments for minutes (e.g., 1, 5, 15).  
   - **Usage**: Enter a numeric value to control how users scroll through minute values. A setting of “2” means the picker will show minutes in increments of 2 (e.g., 0, 2, 4, 6… 58).

3. **Now**  
   - **Description**: When enabled, the default time is set to the current time.  
   - **Usage**: Great for quick, user-friendly interactions if the user usually needs the present time.

4. **Initial Hour, Minute, AM/PM**  
   - **Description**: You can set these directly in the TimeInputField element in panel to specify the initial displayed time if **Now** is unchecked (e.g., Hour=9, Minute=30, AM=selected).  
   - **Usage**: Provide a default time for scenarios where you want a starting point (e.g., a meeting time that usually starts at 9:30 AM).

5. **Color & Border**  
   - **Description**: Adjust the background color of the field and enable a border.  
   - **Usage**: Check **Border**, then choose a thickness and color for better visual definition.

6. **Ignore Layout / Template** (Optional)  
   - **Ignore Layout**: Lets you position the TimeInputField absolutely, bypassing parent layout rules.  
   - **Template**: Marks this field as reusable, so newly created TimeInputFields can inherit identical properties and style.

---

## Configuration Steps

1. **Add the TimeInputField**  
   - Drag and drop **TimeInputField** from **UI Elements** onto a **Panel** in your **Canvas**.

2. **Customize Common Properties**  
   - Under **Transform**, specify size and position.  
   - In **Properties**, set visibility, element ID, logic name, etc.  
   - Add **Attributes** if you need extra metadata or logical references.

3. **Set Label**  
   - Provide a brief descriptive text (e.g., “Select Time”).  
   - Style it using font, color, alignment, and size—just like other text-based elements.

4. **Configure Time Settings**  
   - **Military Time**: Check if you want 24-hour format (disable for AM/PM).  
   - **Minute Interval**: Specify the increments for minute selection.  
   - **Now**: Enable if you want the current system time as a default.  
   - **Initial Hour/Minute/AM-PM**: If **Now** is off, set a default time (e.g., 09:00 AM).

5. **Adjust Color & Border**  
   - Select a **Color** for the field’s background.  
   - Check **Border** to pick an outline thickness and color.

6. **Define Event Actions**  
   - Decide how your application responds to time changes. For instance, you might:  
     - Update another UI element (e.g., show the selected time in a Text element).  
     - Call an **API** to schedule or reschedule an event.  
     - Trigger a **Workflow** for time-based logic.

7. **Save & Preview**  
   - Click **Save**, then launch the **Web Viewer** or mobile preview.  
   - Confirm the time input behaves as expected, verifying minute increments, AM/PM settings, or 24-hour formatting.

---

## Best Practices

- **Use Meaningful Defaults**  
  - If your scenario commonly uses the current time, enable **Now**. Otherwise, pick a frequently used default or ask the user to enter it manually.
- **Minute Increments**  
  - Keep increments user-friendly (e.g., 5 or 15) to reduce excessive scrolling. Only use small intervals (like 1 or 2) if fine-grained control is truly necessary.
- **Test 24-Hour vs. 12-Hour**  
  - Ensure the layout and labeling still makes sense if you toggle **Military Time** on or off.
- **Consistent Styling**  
  - Align your TimeInputField’s color, border, and label design with the rest of your app.
- **Combine with Logic**  
  - Use **Event Actions** to pass the selected time into scheduling APIs, time-based workflows, or other UI elements.

---

By leveraging these time-specific settings—alongside the standard **Transform**, **Properties**, **Attributes**, and **Event Actions**—the **TimeInputField** element provides a clear, efficient way for users to pick and manage time in your eMachine Labs application. Whether scheduling appointments, logging events, or setting alarms, this component offers an intuitive, scroll-based picker that fits a wide range of use cases.