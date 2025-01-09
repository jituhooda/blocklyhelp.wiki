# DateInputField UI Element (Updated)

A **DateInputField** allows users to select a date via a calendar pop-up and specify how that date is displayed. Similar to a **Button**, it uses eMachine Labs’ **common properties**—**Transform**, **Properties**, and **Attributes**—but also includes date-centric settings like **Format**, **InputDay**, and the ability to display a **Label** and **Placeholder** (both configured like [3. Text (For Text-Based Elements)](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#3-text-for-text-based-elements)).

---

## Key Characteristics

1. **Interactive Date Selection**  
   - A clickable label opens a calendar in pop up, letting users pick a date directly.

2. **Common Properties**  
   - **Transform**: Position and size the field (pixels or percentages). See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Control visibility, element ID, logic name, etc. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes**: Store custom data or references for advanced logic. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
   - (*See [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) for more details.*)

---

## Date-Specific Properties

### 1. Format (Dropdown)

- **Description**: Defines how the chosen date is displayed in the field.  
- **Dropdown Options** (examples shown in the screenshot):
  - `yyyy-MM-dd` (default)  
  - `dd-MM-yyyy`  
  - `MM-dd-yyyy`  
  - `yyyy/MM/dd`  
  - `dd/MM/yyyy`  
  - `MM/dd/yyyy`  
  - `MMM dd yyyy`  
  - `dd MMM yyyy`  
  - `dd MMM, yyyy`  
  - `MMM dd, yyyy`  
  - `dd, MMM, yyyy`  
  - `MMM, dd, yyyy`  
- **Usage**: Select the format that best matches your regional or application-specific needs. The field’s displayed date updates accordingly.

### 2. InputDay (Dropdown)

- **Description**: Sets an initial date or offers a quick-select for commonly used days.  
- **Dropdown Options**:  
  - `Select` (no preset date)  
  - `Yesterday`  
  - `Today`  
  - `Tomorrow`  
- **Usage**: Choose one if your application requires a default selection (e.g., “Today” for quick scheduling). Otherwise, users can still pick any date from the calendar.

### 3. Label (Clickable)

- **Description**: A text label (configured like any [Text (For Text-Based Elements)](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#3-text-for-text-based-elements)) that, when clicked, opens the calendar.  
- **Usage**:  
  - Style it (font size, color, alignment) and set its text (e.g., “Select Date”).  
  - Acts as the interactive portion of the DateInputField.

### 4. Placeholder (Optional)

- **Description**: A short hint shown inside the date field when no date is selected (e.g., “Choose a date…”).  
- **Usage**: Styled similarly to other placeholders—adjust font, color, alignment, etc.

### 5. Color & Border

- **Description**: Customize the background color of the field and enable a border.  
- **Usage**: Check **Border**, pick a thickness, and choose a color. Helps distinguish the DateInputField visually.

### 6. Ignore Layout / Template (Optional)

- **Ignore Layout**: Lets you position the DateInputField absolutely, bypassing parent containers’ layout rules.  
- **Template**: Makes this DateInputField reusable, so newly created fields can inherit its properties and design.

---

## Configuration Steps

1. **Add the DateInputField**  
   - Drag the **DateInputField** element onto a **Panel** in your **Canvas**.

2. **Customize Common Properties**  
   - Define **Transform** (position/size), **Properties** (visibility, IDs), and attach **Attributes** if needed.

3. **Select a Date Format**  
   - Click the **Format** dropdown to choose from predefined date formats (e.g., `yyyy-MM-dd`, `MM/dd/yyyy`).

4. **Set an InputDay**  
   - Choose from the **InputDay** dropdown (`Select`, `Yesterday`, `Today`, `Tomorrow`) to define a default or quick-select date.

5. **Configure Label & Placeholder**  
   - Assign a **Label** text (e.g., “Select Date”). When clicked, it opens the calendar.  
   - Optional **Placeholder** text (e.g., “DD/MM/YYYY”) displays inside the field until a date is picked.

6. **Style Color & Border**  
   - Select a **Color** for the field.  
   - Enable **Border** and specify thickness if you want an outline.

7. **Add Event Actions**  
   - Define behaviors for when users select or change the date (e.g., trigger a workflow, update other UI elements).

8. **Save & Test**  
   - Click **Save**, then open **Web Viewer** or a mobile preview.  
   - Confirm the label opens the calendar and the selected date appears in your chosen format.

---

## Best Practices

- **Pick a Familiar Format**  
  - Align date formats with user expectations (e.g., `MM/dd/yyyy` in US or `dd/MM/yyyy` in many other regions).
- **Use InputDay Sparingly**  
  - Defaults like “Today” can streamline user flows for appointment scheduling or daily tasks.
- **Provide Clear Label/Placeholder**  
  - Indicate how the user should interact with the field (“Click to select a date,” etc.).
- **Combine with Logic**  
  - On date selection, filter data, show additional options, or call an API. 
- **Maintain Consistency**  
  - Use the same date format across the app for clarity and consistency.

---

By configuring these additional date-specific properties—alongside **Transform**, **Properties**, **Attributes**, and **Event Actions**—the **DateInputField** provides a smooth, user-friendly date selection experience. Whether you need a straightforward “Today” picker or a formatted date for scheduling, this UI element streamlines the process of capturing date inputs in your eMachine Labs application.
