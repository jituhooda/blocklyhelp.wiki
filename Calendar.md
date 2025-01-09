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
