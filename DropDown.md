# Dropdown UI Element

A **Dropdown** element presents a list of selectable options in a collapsible menu, making it ideal for scenarios such as picking a category, selecting an item from a list, or filtering content in your application. Like the **Button** element, a Dropdown shares many of the **common properties**—including **Transform**, **Properties**, **Attributes**, **Event Actions**, and **Text**—but also includes specialized configurations for managing the list of options, styling, and layout.

---

## Key Characteristics

1. **Collapsible Menu**  
   - A Dropdown displays options in a pop-up or expanded list when the user interacts with it.
2. **Common Properties**  
   - **Transform**: Set position and size (pixels or percentages). See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Control visibility, IDs, logic names, and more. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties) 
   - **Attributes**: Attach custom data or metadata. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
   - **Event Actions**: Define what happens when the Dropdown is opened, closed, or an option is selected. See [Event Actions](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-event-actions)
   - **Text (For Text-Based Elements)**: Configure label styles, alignment, font, and more. See [Text (For Text-Based Elements)](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#3-text-for-text-based-elements)
   - See our [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for further details.
3. **Multiple Options**  
   - The user can choose a single item from a list of predefined options (or programmatically added entries).

---

## Additional Dropdown Properties

From the provided screenshots, Dropdowns feature additional style and list-configuration controls.

### 1. Options
- **Description**: A list of text entries the user can select from (e.g., “FirstOption,” “SecondOption,” “ThirdOption”).  
- **Usage**: Use the **+** icon to add new options, and the trash can icon (🗑) to remove unused ones.  
- **Notes**: You can also populate options via logic or API calls if dynamic content is needed.

### 2. Content (Text Properties)
The **Content** section appears when the Dropdown includes visible text or labels. It functions similarly to other [Text (For Text-Based Elements)](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#3-text-for-text-based-elements), but with one extra field:

- **Line Spacing**  
  - **Description**: Adjusts vertical spacing between lines of text (e.g., 1.0 for single-spaced, 1.5 for 1.5 spacing, etc.).  
  - **Usage**: Provides more control over readability for multiline text within the Dropdown or its label.

### 3. Color & Transition Color
- **Description**: Set the primary color for the Dropdown and an optional transition color palette.  
- **Usage**: Helps define how the Dropdown appears when hovered, pressed, or in a focused state.  
- **Tip**: Use **Auto Select** if you want the system to pick matching transition colors based on your primary color.

### 4. Border & Item Border
- **Description**: Enable and customize a border around the Dropdown itself (**Border**) and individual items in the list (**Item Border**).  
- **Usage**: If **Item Border** is checked, specify a color and thickness (e.g., “20” px). This gives each item a distinct outline or separator.

### 5. Scroll Height & Item Spacing
- **Scroll Height**  
  - **Description**: Controls how tall the Dropdown appears when expanded, typically with options like “Small,” “Medium,” or “Large.”  
  - **Usage**: Choose a height that accommodates the number of options without overwhelming the screen.  
- **Item Spacing**  
  - **Description**: Sets the gap between each option in the Dropdown.  
  - **Usage**: A small positive value (e.g., “5” px) can help visually separate individual options.

### 6. Filter Dropdown & Search LinkedList
- **Filter Dropdown**  
  - **Description**: Enables filtering or searching within the list of options.  
  - **Usage**: When checked, users can type in a text field to narrow down the options.  
- **Search LinkedList**  
  - **Description**: Related to filtering; can link the search functionality to a dynamic data source or another UI component.  
  - **Usage**: Useful when the options come from a large or changing dataset.

### 7. Page Limit
- **Description**: Defines how many items appear before pagination or scrolling is triggered.  
- **Usage**: Ideal when you have an extensive list of options but want to keep the UI manageable.

---

## Configuration Steps

1. **Add a Dropdown**
   - Drag the **Dropdown** element from **UI Elements** into a **Panel** on your **Canvas**.

2. **Customize Common Properties**
   - Adjust **Transform** (e.g., position, size) and **Properties** (e.g., visibility, ID).  
   - Assign **Attributes** if you need to store additional data or logic references.

3. **Populate Options**
   - Under **Options**, click the **+** icon to add entries (e.g., “FirstOption,” “SecondOption”).  
   - Remove any default entries you don’t need using the trash can icon.

4. **Style the Dropdown**
   - Set **Color**, **Transition Color**, **Border**, **Scroll Height**, etc. for a consistent look and feel.  
   - If your item list is large, consider enabling **Filter Dropdown**.

5. **Event Actions**
   - Define what occurs when a user selects an option, e.g.,  
     - Updating a **Text** field.  
     - Filtering a **Table** or **List**.  
     - Calling an **API** to load related data.

6. **Text & Content (Optional)**
   - If your Dropdown label or items include text formatting, use the **Content** fields for font styles, color, alignment, and **Line Spacing**.

7. **Save & Preview**
   - Save your changes and launch the **Web Viewer** or a mobile preview to test how the Dropdown behaves.  
   - Check for correct spacing, scrolling, and item selection.

---

## Best Practices

- **Keep the List Relevant**
  - Only show relevant or necessary options. If the list is too large, consider using **Filter Dropdown** to help users find items quickly.
- **Provide Clear Labels**
  - Use meaningful text for both the Dropdown’s label and each option. This makes the UI more intuitive.
- **Combine with Logic & Events**
  - For dynamic lists, populate **Options** via an API call or custom logic.  
  - Trigger actions when a user picks an option (e.g., load data, navigate to a screen).
- **Be Mindful of Screen Real Estate**
  - If you have many options, set an appropriate **Scroll Height** or **Page Limit** so your dropdown doesn’t overwhelm the interface.

---

By configuring these additional properties—alongside **Transform**, **Properties**, **Attributes**, **Event Actions**, and **Text**—the **Dropdown** element becomes a powerful, flexible way to present selections in your eMachine Labs application. Whether you’re crafting a simple category picker or a complex, data-driven filter, Dropdowns can enrich user interactions with minimal setup.
