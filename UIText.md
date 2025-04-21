# Text UI Element

A **Text** is a fundamental visual element in eMachine Labs. It shares many properties with other UI elements—such as **Transform**, **Properties**, **Attributes**.

---

## Key Characteristics

1. **Common Properties**  
   - **Transform**: Manage position and size in either pixels or percentages.  
   - **Properties**: Control visibility, element IDs, and logic naming conventions.  
   - **Attributes**: Attach custom data for advanced logic or metadata storage.  
   - **Text (For Text-Based Elements)**: Configure label, font styles, alignment, and more.  
   - Review our [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for detailed explanations.

2. **Clickthrough**
   - When a text is set to clickthrough, the text will not block clicks and allow clicks to pass through to objects underneath it, such as buttons.
   - If a text is on top of a panel and it's not click through, the text can be used to drag a draggable panel underneath it.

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

## Using a Text in Your Application

1. **Add Text to a Panel**  
   - Drag and drop the **Text** element onto a **Panel** or **Canvas** (via the Panel).
2. **Configure Common Properties**  
   - **Transform** for size and position; **Properties** for visibility and ID; **Attributes** if needed.
3. **Set Up Text**  
   - In the **Text** section, edit the main **Label** or assign a **Text Variable** for dynamic content.
4. **Review & Test**  
   - **Save** your work and open the **Web Viewer** or mobile preview to verify the button’s appearance and interactive states.

---

## Best Practices

- **Clear Labeling**  
  - Ensure text is concise and descriptive (e.g., “Submit,” “Next,” “Download”).
- **Avoid Over-Complication**  
  - While multiple states are available, only define those truly needed for your design (e.g., some apps might skip the “Selected” state).
- **Accessibility**  
  - Maintain sufficient color contrast for text and background colors to help visually impaired users.

---

## Other Behavior

- **Panel Dragging**
   - If a text is a child of a draggable panel and the text is not clickthrough, you can drag the panel by clicking through the text. 
   - Text will drag the first draggable panel that it sees from all of its parents and grandparents as long as it is not blocked by another non-panel UI element.

---

With its customizable text states, transition colors, and event-driven interactions, the **Button** element is a cornerstone of any dynamic application. By leveraging these properties—alongside the shared **Transform**, **Properties**, **Attributes**, and **Event Actions**—you can craft engaging, intuitive, and user-friendly interfaces without writing a single line of code.
