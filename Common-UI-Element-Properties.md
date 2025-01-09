# Common Properties for UI Elements

Most UI elements in eMachine Labs share a set of common properties that control their position, size, styling, and behavior. While the specifics may vary slightly by element (e.g., Panel, Button, Text, Image), the underlying concepts remain the same. This page provides an overview of these common properties, as shown in the screenshots above.

---

## 1. Transform

### Position (X, Y)
- **Description**: Defines where the element appears on the canvas, either in **Pixel** or **Percent** units.
  - **Pixel** mode uses exact coordinates (e.g., X=100px, Y=50px).
  - **Percent** mode calculates the position as a percentage of the canvas size (e.g., X=25% from the left).
- **Usage**: Helps you precisely align elements or make them responsive to screen resizing (using percentages).

### Sizing (W, H)
- **Description**: Sets the width (**W**) and height (**H**) of the element, again in **Pixel** or **Percent** units.
- **Usage**: Adjust these values to ensure the element matches your desired layout and remains visually consistent across devices.

### Radius
- **Description**: Controls the corner rounding of the element, often applicable to containers or buttons.
- **Usage**: Enter a value (in px) to soften corners; use **0px** for sharp corners.

### Transform (Scale & Rotation)
- **Description**: Additional transform controls, such as scale (e.g., **100** = 100% size) and rotation (in degrees).
- **Usage**: Slight rotations for design aesthetics or scaled-up elements for emphasis.

---

## 2. Properties

### Visible
- **Description**: A simple checkbox that determines if the element is currently displayed.
- **Usage**: Uncheck to hide the element without deleting it (useful for conditional UI flows or toggling sections).

### Element ID
- **Description**: A unique identifier automatically assigned when an element is created (e.g., `Panel-8`).
- **Usage**: Reference the element in **Logic**, **Workflow**, or **API** calls. Useful for advanced actions like programmatically changing properties.

### Logic Name
- **Description**: An optional, more human-readable label for use in logic or scripting.
- **Usage**: Makes it easier for you (and your team) to remember what each element is supposed to do when working in the visual logic editor.

---

## 3. Text (For Text-Based Elements)

Certain elements, such as **Buttons**, **Text**, or **Labels**, include text-specific properties:

1. **Label**  
   - **Description**: The string displayed on the element (e.g., “Submit” on a button).  
   - **Usage**: Update this field to change the text your users see.

2. **Text Variable**  
   - **Description**: Binds the element’s displayed text to application defined attributes instead of a static label.  
   - **Usage**: Dynamically update text based on user input or data from APIs.

3. **Family & Style**  
   - **Description**: Font family (e.g., Arial), plus styling options such as **B** (bold), **I** (italic), **U** (underline), **S** (strikethrough), or **ab/AB** (subscript/superscript).  
   - **Usage**: Maintain brand consistency or highlight important text by combining these style options.

4. **Size & Color**  
   - **Description**: Controls the font size (in px) and text color.  
   - **Usage**: Choose a color from the palette or enter a hex/rgb code; set font size to ensure readability.

5. **Alignment**  
   - **Description**: Align text to the left, center, right, or justified.  
   - **Usage**: Useful for multi-line paragraphs, buttons, or headings with specific alignment needs.

6. **Wrapping & Overflow**  
   - **Description**: **Wrapping** determines if text automatically moves to a new line when it reaches the element’s edge. **Overflow** specifies how text beyond the element’s boundary is handled (e.g., truncated).  
   - **Usage**: Enable wrapping for paragraphs or instructions; overflow settings can be used to restrict text to one line.

7. **Best Fit**  
   - **Description**: Automatically adjusts the text size to fit within the element’s width and height.  
   - **Usage**: Ideal for responsive layouts or dynamic content to avoid clipping.

---

## 4. Attributes

### Overview
Attributes provide a way to attach additional data to UI elements, beyond the basic properties. They can be typed as **String**, **Number**, **Boolean**, **Image**, **Color**, or **Access** (permissions-related), among others.

- **StringAttribute**: Holds text-based data (e.g., “Value”).  
- **NumberAttribute**: Stores numeric data (e.g., `10`).  
- **BooleanAttribute**: True/false flags (e.g., `True`).  
- **ImageAttribute**: References image files, can be selected from existing images or icons from popup which comes after clicking value input (e.g., `plus.png`).  
- **ColorAttribute**: Stores color values (e.g., a red dot shown in the screenshot).  
- **Access**: May indicate user roles or permissions (e.g., “Allowed” or “Not Allowed”).

### Usage
1. **Add/Edit Attributes**  
   - Click the **+** icon to create a new attribute.  
   - Choose its type from the dropdown (String, Number, Boolean, etc.).  
   - Enter a name and a value.

2. **Use Cases**  
   - **Conditional Logic**: Hide or show elements based on a **BooleanAttribute**.  
   - **Dynamic Styling**: Pull color or image references from these attributes to update UI dynamically.  
   - **Metadata**: Store extra info (like “owner” or “allowed region”) for business logic or analysis.

3. **Deleting Attributes**  
   - Use the trash can icon (🗑) to remove attributes no longer in use.

---

## Putting It All Together

By understanding and utilizing these **common properties**, you can finely tune each UI element’s appearance and behavior. Whether adjusting positions with **Transform**, styling text, or adding custom **Attributes**, these tools give you the flexibility to create professional, user-friendly interfaces—no coding required.

As you grow more familiar with these options, you’ll be able to rapidly prototype complex layouts, integrate dynamic data, and maintain consistent design elements across your entire application. Stay tuned for more detailed guides on specific UI elements, where these common properties will be highlighted alongside element-specific features.
