# Slider UI Element

A **Slider** is an interactive control used to select a numeric value from a specified range. Similar to a **Button**, it inherits the common properties—**Transform**, **Properties**, **Attributes**, and **Event Actions**—but also includes additional slider-specific configurations, such as **min/max values**, **color**, and the current **value**.

---

## Key Characteristics

1. **Range-Based Input**  
   - Users can drag a handle to select a value between a **minimum** and **maximum**.  
   - Ideal for settings like volume controls, brightness adjustments, or any scenario where you need a continuous numeric input.

2. **Common Properties**  
   - **Transform**: Position and size the slider in pixels or percentages. See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Control visibility, element ID, logic name, and more. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes**: Store additional metadata or reference points for custom logic. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
   - **Event Actions**: Define what should happen when the slider value changes (e.g., update a text field, call an API, trigger a workflow). See [Event Actions](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-event-actions)
   - (See our [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for more details.)

---

## Additional Slider Properties

From the provided screenshot, the Slider has a dedicated **Other** section to manage its numeric range and current value:

1. **Min Value**  
   - **Description**: The lowest possible value the Slider can represent (e.g., “1”).  
   - **Usage**: Enter any integer or floating-point number (based on your app’s requirements).

2. **Max Value**  
   - **Description**: The highest possible value the Slider can represent (e.g., “100”).  
   - **Usage**: Set an upper limit that suits your scenario (volume, speed, rating scale, etc.).

3. **Color**  
   - **Description**: The primary color of the Slider’s track or handle.  
   - **Usage**: Select a color that aligns with your app’s theme or provides good visual contrast.

4. **Value**  
   - **Description**: The Slider’s current value, typically defaulted to somewhere between **Min Value** and **Max Value** (e.g., “50”).  
   - **Usage**: Adjust this to set a starting position or dynamically update it through logic or user interactions.

---

## Configuration Steps

1. **Add a Slider**  
   - Drag the **Slider** element from **UI Elements** onto a **Panel** in your **Canvas**.

2. **Customize Common Properties**  
   - In **Transform**, set the Slider’s size and position.  
   - Under **Properties**, manage visibility, IDs, or any other flags you need.  
   - If desired, attach **Attributes** for advanced data handling.

3. **Define Range & Appearance**  
   - Set **Min Value** and **Max Value** to the numeric bounds you need.  
   - Choose a **Color** for the slider track or handle.  
   - Initialize the **Value** (e.g., 50 for a midpoint).

4. **Add Event Actions**  
   - Specify what happens when the Slider’s value changes. For example:  
     - Update a **Text** element to display the new value.  
     - Invoke an **API** call for real-time adjustments (e.g., changing device volume).  
     - Trigger a **Workflow** that depends on the Slider’s numeric input.

5. **Save & Preview**  
   - Click **Save**, then launch the **Web Viewer** or a mobile preview.  
   - Interact with the Slider to verify it displays correctly and triggers the desired actions.

---

## Best Practices

- **Provide Clear Context**  
  - Label your Slider (via a nearby Text element) so users understand what value they’re adjusting.
- **Choose Logical Bounds**  
  - Set **Min Value** and **Max Value** according to real-world or application-specific limits (e.g., 0–100 for a percentage).
- **Use Color Intentionally**  
  - Pick a color that stands out and visually indicates the Slider’s active or selected portion.
- **Combine With Logic**  
  - The Slider’s **Value** can feed into calculations, visual changes, or other UI updates in real time.
- **Keep It Accessible**  
  - For users with mobility challenges, ensure the slider handle is large enough and the track is well-contrasted.

---

By configuring these slider-specific properties—alongside the standard **Transform**, **Properties**, **Attributes**, and **Event Actions**—the **Slider** element can enhance your application’s interactivity and user experience. Whether you’re adjusting a simple numeric setting or connecting the slider to advanced logic, this component provides a smooth, intuitive interface for value selection.
