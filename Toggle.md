# Toggle UI Element

A **Toggle** is an interactive switch-like control that represents an **on/off** or **true/false** state in your application. Like the **Button** element, a Toggle shares many of the common properties—**Transform**, **Properties**, **Attributes**, and **Event Actions**—and also can utilize **Text-Based** properties if you want to display labels or status text. Additionally, it has its own unique properties that define its toggled state and behavior.

---

## Key Characteristics

1. **On/Off State**
   - A Toggle is typically used wherever you need a binary choice (e.g., enabling/disabling a feature, turning something on/off).

2. **Common Properties**
   - **Transform**: Adjust position and size (in pixels or percentages). See [1. Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Control visibility, IDs, and logic naming. See [2. Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes**: Attach metadata or custom data points for advanced logic. See [4. Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
   - **Event Actions**: Define behaviors for state changes (e.g., toggling triggers a workflow or updates other UI elements). See [2. Event Actions](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-event-actions)
   - **Text (For Text-Based Elements)**: If you use text labels on the toggle, you can customize fonts, colors, alignment, etc. See [3. Text (For Text-Based Elements)](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#3-text-for-text-based-elements)
   - See our [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for further details.

---

## Additional Toggle Properties

From the provided image, the Toggle includes some unique or toggle-specific fields:

### 1. Is On
- **Description**: Reflects the current state of the toggle (checked/unchecked).  
- **Usage**: When selected (`true`), the toggle appears in its “on” position. You can also set or read this property in **Event Actions** or **Logic**.

### 2. Read Only
- **Description**: Prevents the user from interacting with the toggle.  
- **Usage**: Check this if you want to display a toggle state without allowing changes—useful for admin views or disabled features.

### 3. Color & Border
- **Description**: Customize the toggle’s background color or enable a border around it.  
- **Usage**: Choose a color that represents an active state or aligns with your app’s theme. If border is checked, set a thickness value (e.g., “1px,” “2px”) and select a color.

---

## Configuration Steps

1. **Add a Toggle to a Panel**
   - Drag the **Toggle** element from **UI Elements** onto any **Panel** within your Canvas.

2. **Set Common Properties**
   - Use the **Transform** panel to position and size the toggle.  
   - Under **Properties**, configure **Visible**, **Element ID**, or **Logic Name** as needed.  
   - Add **Attributes** if you need custom metadata or logic flags.

3. **Enable/Disable Interactions**
   - Set **Is On** to `true` or `false` for the default toggle state.  
   - Use **Read Only** if the toggle should be displayed but not changed by the user.

4. **Text Configuration (Optional)**
   - If you want a label on your toggle, use the **Text** property fields (e.g., **Label**, **Font Family**, **Color**).

5. **Event Actions**
   - Under **Event Actions**, specify what happens when the toggle’s state changes. For example:  
     - Update another UI element’s visibility.  
     - Call an API to enable/disable a feature.  
     - Trigger a workflow that responds to the new state.

6. **Color & Border**
   - If desired, pick a background **Color** to visually distinguish the “on” state.  
   - Add a **Border** for a clearly defined toggle outline.

7. **Save & Test**
   - Click **Save** and launch your app in a **Web Viewer** or mobile preview to verify how the toggle functions in real time.

---

## Best Practices

- **Clear On/Off Indicators**  
  - Ensure the difference between on and off states is visually obvious (e.g., color shifts, text changes).
- **Combine With Logic**  
  - Use **Is On** as a trigger for other changes in your app. For instance, toggling a setting could show/hide additional Panels or enable advanced features.
- **Respect User Expectations**  
  - Keep toggle actions simple and predictable—avoid making them do too many unrelated things.
- **Maintain Accessibility**  
  - Use contrasting colors for on and off states, and ensure your text labels (if present) are readable.

---

By leveraging these properties—along with the common configuration areas like **Transform**, **Attributes**, **Event Actions**, and (optionally) **Text**—you can integrate Toggle elements that make your application more interactive and intuitive. Whether it’s a simple on/off switch for notifications or a more complex toggling of advanced features, the **Toggle** UI element provides a straightforward, user-friendly way to manage binary states.
