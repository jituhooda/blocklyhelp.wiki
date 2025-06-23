# Button UI Element

A **Button** is a fundamental interactive element in eMachine Labs. While it shares many properties with other UI elements—such as **Transform**, **Properties**, **Attributes**, and **Event Actions**—it also includes text-specific fields and unique styling options that control how the button looks and behaves when users interact with it.

---

## Key Characteristics

1. **Interactive Control**  
   - Used to trigger actions or events (e.g., form submission, navigation, opening pop-ups).  
   - Highly customizable states (normal, highlighted, pressed, selected) for rich user feedback.

2. **Common Properties**  
   - **Transform**: Manage position and size in either pixels or percentages.  
   - **Properties**: Control visibility, element IDs, and logic naming conventions.  
   - **Attributes**: Attach custom data for advanced logic or metadata storage.  
   - **Event Actions**: Define what happens on clicks, presses, or other triggers.  
   - **Text (For Text-Based Elements)**: Configure label, font styles, alignment, and more.  
   - Review our [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for detailed explanations.

---

## Additional Button Properties
In addition to the above, Button also has following properties:

<img width="327" alt="image" src="https://github.com/user-attachments/assets/455dd6a3-b34a-4a55-9bdb-3ea46c1ac183" />


For **Draggable**, **Collidable**, **Ignore Layout**, and **Expand Width/Height** properties, please review documentation [Additional Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-additional-common-properties)

### 1. Disabled
- **Description**: Disable a Button for any actions.  
- **Usage**: Ideal for disabling and enabling a button (or action on its **Click** event) based on certain conditions of application logic.

### 2. Mida Picker
- **Description**: Makes a Button to open the file section menu for selecting files like Icon, Image, Document etc from local device.  
- **Usage**: Its used when user wants to enable file selection for upload (or use in some other format) from the device application is opened. Additionally, it allows usage of Camera on cellphone devices as well to capture images.

---

## Style Selection

In addition to the above, Buttons feature specialized style controls (shown in the “Style Selection” panel) that affect how text and colors transition between interaction states.

### 1. Source Image
- **Description**: An optional image or icon that appears on the button.
- **Usage**: Provide a URL/path or click the image circle to upload/select an icon. Useful for icon-only buttons or branding.

### 2. Gradient
- **Description**: A checkbox to toggle a gradient overlay/background on the button.
- **Usage**: When enabled, you can configure gradient colors (start/end) for a more visually dynamic appearance.

### 3. Transition Text
- **Description**: Defines button label variations across **three** interaction states:
  1. **Highlighted**  
  2. **Pressed**  
  3. **Selected**  
- **Usage**: Each state can have its own text (e.g., “Hover Me,” “Pressed,” “Selected”). These are configured just like any [3. Text (For Text-Based Elements)](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#3-text-for-text-based-elements) property (font size, color, alignment, etc.).  
- **Purpose**: Provide contextual or visual feedback to users as they hover, press, or select the button.

### 4. Transition Color
- **Description**: Corresponds to the three **Transition Text** states—**Highlighted**, **Pressed**, and **Selected**.  
- **Usage**: Assign a color for each state so the button visually changes when interacted with:
  - **Highlighted**: Typically a lighter or accent color for hover/focus.  
  - **Pressed**: Indicates a click or tap is in progress.  
  - **Selected**: Denotes a toggled or active state.
- **Purpose**: Reinforce user interactions with clear color cues.

### 5. Border
- **Description**: Enables a border around the button.  
- **Usage**: Check the box to enable the border and then enter the thickness (e.g., “1px,” “2px”) and select a color from the palette.

---

## Using a Button in Your Application

1. **Add Button to a Panel**  
   - Drag and drop the **Button** element onto a **Panel** or **Canvas** (via the Panel).
2. **Configure Common Properties**  
   - **Transform** for size and position; **Properties** for visibility and ID; **Attributes** if needed.
3. **Set Up Text**  
   - In the **Text** section, edit the main **Label** or assign a **Text Variable** for dynamic content.
4. **Define Interaction States**  
   - Assign different **Transition Text** labels and **Transition Color** values to highlight changes on hover, press, or select.
5. **Add Event Actions**  
   - In **Event Actions**, specify behaviors for events like **onClick**.  
   - For example, “Set: Panel-2 → Visibility: true” might display another panel when the button is pressed.
6. **Review & Test**  
   - **Save** your work and open the **Web Viewer** or mobile preview to verify the button’s appearance and interactive states.

---

## Best Practices

- **Clear Labeling**  
  - Ensure button text is concise and descriptive (e.g., “Submit,” “Next,” “Download”).  
- **Use Visual Feedback**  
  - Configure **Transition Color** to clearly indicate hover, press, and selected states. This makes the app feel more responsive.
- **Icon + Text**  
  - Combine a **Source Image** with text to create visually distinct or brand-specific buttons.
- **Avoid Over-Complication**  
  - While multiple states are available, only define those truly needed for your design (e.g., some apps might skip the “Selected” state).
- **Accessibility**  
  - Maintain sufficient color contrast for text and background colors to help visually impaired users.

---

With its customizable text states, transition colors, and event-driven interactions, the **Button** element is a cornerstone of any dynamic application. By leveraging these properties—alongside the shared **Transform**, **Properties**, **Attributes**, and **Event Actions**—you can craft engaging, intuitive, and user-friendly interfaces without writing a single line of code.
