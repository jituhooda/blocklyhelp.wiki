# Common Properties for UI Elements

Most UI elements in eMachine Labs share a set of common properties that control their position, size, styling, and behavior. While the specifics may vary slightly by element (e.g., Panel, Button, Text, Image), the underlying concepts remain the same. This page provides an overview of these common properties, as shown in the screenshots above.

---

## 1. Transform

### Position (X, Y)
- **Description**: Defines where the element appears on the canvas, either in **Pixel** or **Percent** units.
  - **Pixel** mode uses exact coordinates (e.g., X=100px, Y=50px).
  - **Percent** mode calculates the position as a percentage of the canvas size (e.g., X=25% from the left).
- **Usage**: Helps you precisely align elements or make them responsive to screen resizing (using percentages).
- **Note**: Setting X and Y are only applicable if element has Ignore Layout checked in Properties section (right below Transform)

### Sizing (W, H)
- **Description**: Sets the width (**W**) and height (**H**) of the element, again in **Pixel** or **Percent** units.
- **Usage**: Adjust these values to ensure the element matches your desired layout and remains visually consistent across devices.

### Radius
- **Description**: Controls the corner rounding of the element, often applicable to containers or buttons.
- **Usage**: Enter a value (in px) to soften corners; use **0px** for sharp corners.

### Transform (Scale & Rotation)
- **Description**: Additional transform controls, such as scale (e.g., **100** = 100% size) and rotation (in degrees).
- **Usage**: Slight rotations for design aesthetics or scaled-up elements for emphasis.
<img width="362" alt="image" src="https://github.com/user-attachments/assets/92e04d05-57c1-4dea-96cc-3c545d9a893d" />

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
<img width="362" alt="image" src="https://github.com/user-attachments/assets/4132a2c5-b59b-42bc-88df-f7e4043def98" />

---

## 2. Additional Common Properties
Some properties are common between different elements. Panel and Button represent most common properties:
<img width="669" alt="image" src="https://github.com/user-attachments/assets/c759b078-a7de-403c-8f16-27711ca79777" />

### 1. Scrollable
- **Description**: Allows the Panel’s content to scroll if it exceeds the visible area.  
- **Usage**: Enable this to handle lengthy lists, large images, or forms without overwhelming the screen space.

### 2. Draggable
- **Description**: Makes the Panel movable by click-and-drag interactions at runtime.  
- **Usage**: Useful in scenarios where users need to rearrange or reposition containers (e.g., in a drag-and-drop dashboard).

### 3. Ignore Layout
- **Description**: Disables the Panel’s default layout rules, typically allowing absolute positioning or free-form designs.  
- **Usage**: Check this if you need precise control over child element positions, regardless of the normal layout flow.

### 4. Collidable
- **Description**: Enables an element to be able to "Collide" with another element and be able to follow instructions if they are provided in Event Block.  
- **Usage**: If an element is required to interact with another element with collision, this property enables to describe behavior post collision (typically with Blockly event).

### 5. Draggable
- **Description**: Makes the Panel movable by click-and-drag interactions at runtime.  
- **Usage**: Useful in scenarios where users need to rearrange or reposition containers (e.g., in a drag-and-drop dashboard).

### 6. Expand width/height
  - If expand width is set to true, this object will expand horizontally to fit its children and shrink if it gets smaller.
    - Minimum width is the original size of the panel if expand width is set to false.
  - If expand height is set to true, this object will expand vertically to fit its children and shrink if it gets smaller.
    - Minimum height is the original size of the panel if expand height is set to false.
  - All of its parents that are also set to expand width/height will expand until it hits the edges of a parent that is not set to expand horizontally/vertically.
    - If expand width is set to true and one of the parents is a horizontal scroll panel, the text will expand horizontally infinitely.
    - If expand height is set to true and one of the parents is a vertical scroll panel, the text will expand vertically infinitely.

---

## 3. Text (For Text-Based Elements)

Certain elements, such as **Buttons**, **Text**, or **Labels**, include text-specific properties:

1. **Label**  
   - **Description**: The string displayed on the element (e.g., “Submit” on a button).  
   - **Usage**: Update this field to change the text your users see.

2. **Text Variable**  
   - **Description**: Binds the element’s displayed text to application defined attributes instead of a static label.  
   - **Usage**: Dynamically update text based on user defined application variables.
   - **Note**: Selecting a text variable removes all other options to configure as they are represented from text variable.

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
<img width="362" alt="image" src="https://github.com/user-attachments/assets/ee6d82f4-68ca-426d-b6eb-6b884f383abb" />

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
<img width="410" alt="image" src="https://github.com/user-attachments/assets/56363ecc-ab05-4b61-8f6c-a64b85278f34" />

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

# Additional Layout & Event Features

Beyond the common properties that all UI elements share, eMachine Labs provides more advanced configuration panels for managing **children layout** (how nested elements are arranged) and **event actions** (dynamic behaviors triggered by user interactions or system events). The following sections introduce these features and outline how to use them effectively.

---

## 1. Children Layout

When a UI element (such as a **Panel**) can contain other elements, you’ll find the **Children Layout** section. This panel defines how child elements are positioned and spaced within their parent container.

### 1.1 Panel Layout Controls

- **Panel Mode**  
  - Located at the top of the layout panel, this area may show icons for different panel/flow modes:  
    - **Horizontal Flow**: Children align horizontally.  
    - **Vertical Flow**: Children align vertically.  
    - **Overlapping (Absolute Positioning)**: Children can be placed at specific coordinates.  
  - **Usage**: Choose the mode that best fits your design—horizontal or vertical for lists, or absolute positioning for free-form layouts.

- **Child Alignment**  
  - Visual grid showing where children are aligned within the parent (e.g., center, top-left, bottom-right).  
  - **Usage**: Select a dot in the alignment grid to automatically position child elements to that spot.

### 1.2 Padding & Spacing

- **Padding (Left, Right, Top, Bottom)**  
  - **Description**: Creates internal space between the parent container’s edge and its child elements.  
  - **Usage**: You can enter values in **Pixel** or **Percent**. Pixel is for fixed spacing, while percent is relative to the container’s size.

- **Spacing**  
  - **Description**: Controls the gap between child elements themselves (e.g., margin between items in a row).  
  - **Usage**: Useful for neatly separating items in a list or evenly spacing buttons.
<img width="366" alt="image" src="https://github.com/user-attachments/assets/84bb2b2f-6b69-42f8-b67e-939ac54c5e05" />

---

## 2. Event Actions

**Event Actions** let you dynamically update properties or trigger behaviors in response to user interactions (e.g., button clicks) or application events (e.g., page load, data refresh). This powerful feature allows you to build interactive experiences without writing raw code.

### 2.1 How It Works

1. **Add an Action**  
   - Click the **+** icon to create a new action.  
   - Choose which element you want to affect (the **Set** dropdown) and which property to change (the **Property Name** dropdown).

2. **Property Name & Value**  
   - **Property Name**: The specific attribute of the target element you wish to update (e.g., **Color**, **ShowCard**, **isActive**).  
   - **Property Value**: The new value to assign (e.g., a **Panel** ID for ShowCard, a **Color** hex code, or a Boolean `true/false`).

3. **Reorder or Remove Actions**  
   - Use the **up/down arrows** to prioritize or rearrange the order in which actions execute.  
   - Click the **trash can** icon (🗑) to remove an action you no longer need.

### 2.2 Examples

- **ShowCard**  
  - **Set**: `Panel-7`  
  - **Property Name**: `ShowCard`  
  - **Property Value**: `Panel-2`  
  - **Meaning**: Tells `Panel-7` to display (or transition to) `Panel-2` as its current “card.”

- **Change Color**  
  - **Set**: `MapCanvas (Canvas-1)`  
  - **Property Name**: `Color`  
  - **Property Value**: (A color swatch, e.g., red)  
  - **Meaning**: Updates the background or main color of `MapCanvas` to red.

- **Activate/Deactivate Element**  
  - **Set**: `Calendar-0`  
  - **Property Name**: `isActive`  
  - **Property Value**: `true`  
  - **Meaning**: Enables or activates the `Calendar-0` element, making it interactive.
<img width="366" alt="image" src="https://github.com/user-attachments/assets/78cdebf7-a3cc-4821-b152-b27593171f8f" />

---

## Best Practices

1. **Choose the Right Layout**  
   - For lists of items, use horizontal or vertical flow.  
   - For a free-form design, consider absolute positioning so you can place child elements precisely.

2. **Plan Your Padding & Spacing**  
   - Consistent spacing enhances readability and visual appeal.  
   - Use **Percent** for more adaptive designs that respond well to different screen sizes.

3. **Combine Event Actions with Logic**  
   - While Event Actions can directly change properties, you can also integrate them with **Logic** for more complex workflows or condition checks.

4. **Avoid Overloading a Single Event**  
   - If an event triggers too many actions, it can become difficult to debug.  
   - Consider grouping related updates or using separate events for unrelated changes.

5. **Keep Naming Consistent**  
   - Use clear **Element IDs** and **Property Names** so you can quickly identify what each action does when revisiting your project later.

---

## Summary

- **Children Layout**: Manage how child elements are arranged within parent containers, using alignment, padding, and spacing.  
- **Event Actions**: Dynamically update properties or trigger behaviors in response to user or system events, enabling interactive and responsive applications.

By mastering these features, you’ll create organized, professional interfaces and deliver engaging user experiences—all without writing a line of code!

---
## Putting It All Together

By understanding and utilizing these **common properties**, you can finely tune each UI element’s appearance and behavior. Whether adjusting positions with **Transform**, styling text, or adding custom **Attributes**, these tools give you the flexibility to create professional, user-friendly interfaces—no coding required.

As you grow more familiar with these options, you’ll be able to rapidly prototype complex layouts, integrate dynamic data, and maintain consistent design elements across your entire application. Stay tuned for more detailed guides on specific UI elements, where these common properties will be highlighted alongside element-specific features.
