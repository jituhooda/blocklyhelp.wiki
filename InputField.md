# InputField UI Element

An **InputField** allows users to enter text or numeric data, making it essential for forms, search boxes, login fields, and more. Like the **Button** element, the InputField inherits eMachine Labs’ common properties—**Transform**, **Properties**, **Attributes**, and **Event Actions**—but also introduces additional text-entry–specific configurations such as **Content Type**, **Multi Line**, and a **Placeholder** (similar to other text-based elements).

---

## Key Characteristics

1. **Text or Numeric Entry**
   - Users type in free-form text, numbers, passwords, and more, depending on the configured **Content Type**.

2. **Common Properties**
   - **Transform**: Position and size the InputField (pixels or percentages). See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Control visibility, element ID, logic name, etc. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes**: Attach custom data or flags for advanced logic. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
   - **Event Actions**: Define what should happen when the user modifies or submits the field (e.g., call an API, navigate, validate entry). See [Event Actions](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-event-actions) 
   - (See the [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for more information.)

3. **Expand width/height**
    - If expand width is set to true, this object will expand horizontally to fit its current text and shrink if it gets smaller.
      - Minimum width is the original size of the text element if expand width is set to false.
    - If expand height is set to true, this object will expand vertically to fit its current text and shrink if it gets smaller.
      - Minimum height is the original size of the text element if expand height is set to false.
    - If both expand width and expand height are set to true, this text will attempt to expand horizontally before expanding vertically.
    - The text and all of its parents that are also set to expand width/height will expand until it hits the edges of a parent that is not set to expand horizontally/vertically.
      - If expand width is set to true and one of the parents is a horizontal scroll panel, the text will expand horizontally infinitely.
      - If expand height is set to true and one of the parents is a vertical scroll panel, the text will expand vertically infinitely.

---

## Additional InputField Properties

From the provided screenshot, InputFields have specialized options to control the user’s typing experience and appearance:

1. **Multi Line**
   - **Description**: Allows the InputField to expand vertically, accepting multi-line text (e.g., long comments).  
   - **Usage**: Check this if you want users to type paragraphs or detailed messages. Otherwise, the field remains a single line.

2. **Clear Text**
   - **Description**: Provides a quick “clear” or “reset” functionality in some designs.  
   - **Usage**: When checked, users might see a small “X” or another icon to erase the current input instantly.

3. **Content Type**
   - **Description**: Restricts or formats the type of input (e.g., **Standard**, **Integer**, **DecimalNumber**, **EmailAddress**, **Password**, **Alphanumeric**, **Name**, **Pin**, **Autocorrected**, **Dropdown**).  
   - **Usage**:  
     - **Standard**: Accepts any text.  
     - **Integer** or **DecimalNumber**: Limits input to numeric values.  
     - **EmailAddress**: Useful for forms that expect email input (can auto-validate or help with keyboard suggestions on mobile).  
     - **Password**: Obscures entered characters for secure input.  
     - **Alphanumeric**: Allows letters and digits, restricting special characters.  
     - **Name**: Could format or auto-capitalize for user names.  
     - **Pin**: Typically numeric input for security.  
     - **Autocorrected**: Enables the device’s auto-correction features.  
     - **Dropdown**: May present a combination of typed input plus selectable suggestions.

4. **Placeholder** (Similar to Text for Text-Based Elements)
   - **Description**: A short hint displayed inside the field before the user enters any text (e.g., “Enter your name…”).  
   - **Usage**:  
     - Configure **Label**, **Font Family**, **Size**, **Color**, and other text properties (alignment, wrapping, overflow).  
     - Disappears once the user starts typing.

5. **Color & Border**
   - **Description**: Set the input field’s background color and border style.  
   - **Usage**: Check **Border** to enable, then specify thickness and color. Great for visually distinguishing input fields.

---

## Configuration Steps

1. **Add the InputField**
   - Drag the **InputField** element from **UI Elements** onto a **Panel** in your **Canvas**.

2. **Customize Common Properties**
   - Under **Transform**, define size and position.  
   - In **Properties**, adjust visibility, element ID, logic name, or other flags.  
   - Attach any **Attributes** you need for custom data storage or special logic.

3. **Set Content Type & Multi Line**
   - Choose from the list (e.g., **EmailAddress**, **Password**) under **Content Type** to guide user input.  
   - Enable **Multi Line** if users need to enter longer text.

4. **Add a Placeholder**
   - In the **Text** or **Placeholder** section, configure the default text (e.g., “Type your message…”).  
   - Style the placeholder with size, color, alignment, etc.

5. **Optionally Enable Clear Text**
   - Check the **Clear Text** property if you want a built-in reset functionality.

6. **Define Event Actions**
   - Specify behaviors when the input changes, is submitted, or loses focus. Examples might include:  
     - Validating input and showing an error message if invalid.  
     - Triggering a **Workflow** to filter data based on user input.  
     - Updating a **Label** element to reflect typed text in real-time.

7. **Save & Test**
   - Click **Save** and launch the **Web Viewer** or a mobile preview.  
   - Test various input types to confirm proper formatting, validations, and event triggers.

---

## Best Practices

- **Match Content Type to Use Case**
  - For numeric fields, use **Integer** or **DecimalNumber**. For passwords, use **Password** to mask the input.
- **Meaningful Placeholder**
  - Provide clear guidance in the placeholder—this is often the user’s first clue about what belongs in the field.
- **Combine with Validation Logic**
  - Use **Event Actions** or platform logic to validate or sanitize user input, especially for critical data like emails or numeric fields.
- **Accessible & Responsive**
  - Ensure the font size and color are legible on all devices.  
  - Use borders or background colors for clear visual distinction.

---

By configuring these input-specific properties—alongside the standard **Transform**, **Properties**, **Attributes**, and **Event Actions**—the **InputField** element becomes a robust solution for collecting user data of all types. Whether it’s a simple single-line field or a multi-line text area with specialized content validation, you can craft an intuitive, user-friendly input experience for your application.
