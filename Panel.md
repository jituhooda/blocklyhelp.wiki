# Panel UI Element

A **Panel** is one of the most versatile containers in eMachine Labs. Similar to a **Canvas**, it can hold one or more nested UI elements—such as Buttons, Text, Images, Maps, Calendars, or even other Panels—making it a cornerstone for organizing and structuring your application’s layout.

---

## Key Characteristics

1. **Container for Other UI Elements**  
   - A Panel can host multiple child elements, arranging them according to the **Children Layout** rules you define.  
   - It serves as a logical grouping mechanism, keeping related UI elements together.

2. **Common Properties**  
   - Like other UI components, Panels feature [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform), [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties), [Children Layout](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-children-layout), and [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes).  
   - Refer to our [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for more details on these shared configurations.

3. **Flexible Placement**  
   - Panels can be placed on a **Canvas** to form different sections (e.g., headers, sidebars, main content areas).  
   - They can also be nested inside other Panels to create more sophisticated layouts.

---

## Additional Panel Properties

In addition to the **common properties**, Panels have a set of specialized options, typically displayed under or near the **Children Layout** or **Style** sections.
<img width="303" alt="image" src="https://github.com/user-attachments/assets/afa5d3bb-a70c-496e-8056-3084a003d2bb" />

For **Scrollable**, **Draggable**, **Collidable**, **Ignore Layout**, and **Expand Width/Height** properties, please review documentation [Additional Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-additional-common-properties)

### 1. Reverse Order
- **Description**: Displays child elements in the opposite order of how they were added.  
- **Usage**: Ideal for chat-like interfaces or dynamic lists where newly added items should appear at the top.

### 2. Tab System
- **Description**: Configures the Panel to function like a tab container, allowing users to switch between multiple Panels which carry same style and actions.  
- **Usage**: When **Tab System** is enabled, other Panels at the same hierarchy as that of "Master Tab" can be assigned as “tabs,” inheriting the Master Tab's style and navigation logic.
- **Note**: Its generally a good practice to have same element hierarchy across tabs which are part of Tab System. For example, if Master tab has a button, an image and a text, other tabs should also have similar structure.
- **Example**: Consider the below use case where we have left navigation menu and we want to make all menu items follow first menu (panel-7):


<img width="988" alt="image" src="https://github.com/user-attachments/assets/9435d998-1468-487a-a289-e84a7467eaea" />


* In above image, in Element Hierarchy, Panel-6 is the container for all Menu items. 
* Every menu item consists of a partial transparent button, an image with Ignore Layout selected and a Text with Ignore Layout selected and Click Through also selected. Panel-7 is the first menu item. 
* We want all other menu options to take style from Panel-7. Hence Panel-7 is Master Tab (defined in properties), Button, Image and Text in all other panels (Panel-8, Panel9 etc) follow style from Panel-7. 
* Making Button acquire most height and width and make it partial transparent create Click event on entire menu (including Image and Text). 
* Making Image and Text as Ignore Layout helps put them at right positions. 
* Click Through option on Text allows Text to also inherit Button click action. 

### 3. Template
- **Description**: Marks the Panel as a reusable template. Any new Panel created from this template inherits the same properties and children elements.  
- **Usage**: Perfect for repeating UI patterns (e.g., a card layout) or ensuring consistent design across multiple Panels.

---

## Panel Use Cases

1. **Sectioned Layouts**  
   - Split your screen into sections (e.g., top navigation, side menu, main content) by placing multiple Panels.

2. **Interactive Views**  
   - Combine **draggable** and **scrollable** properties to create dashboard-style UIs where users can rearrange content blocks and scroll through content.

3. **Tabbed Interfaces**  
   - Enable **Tab System** to let users switch between different Panels without loading a new screen. Great for multi-view forms, settings pages, or wizard flows.

4. **Reusable Design**  
   - Set a Panel as a **Template** to replicate design and functionality across your app, ensuring uniformity and reducing rework.

5. **Advanced Layouts**  
   - Nest multiple Panels for intricate layouts—for instance, a Panel hosting a Map element combined with a collapsible sidebar Panel for filters.

---

## Configuration Steps

1. **Add a Panel to Your Canvas**  
   - Drag a **Panel** from **UI Elements** onto the **Canvas**.  
   - Position it where you want your container to appear.

2. **Customize Common Properties**  
   - Adjust **Transform** (position, size, visibility), **Style Selection** (background, border), or **Attributes** (custom data) as needed.

3. **Enable Additional Properties**  
   - In the Panel’s settings, toggle **Scrollable**, **Draggable**, or **Tab System** based on your design goals.

4. **Populate with Child Elements**  
   - Drag other UI elements (Text, Buttons, Images) into the Panel.  
   - Configure the **Children Layout** (horizontal, vertical, or absolute positioning) for precise control.

5. **Save & Test**  
   - Save your project and launch it in the **Web Viewer** or on a mobile device.  
   - Verify the Panel’s behavior (scroll, drag, tab switching, etc.) and styling.

---

## Best Practices

- **Keep Panels Modular**: Limit each Panel to a distinct purpose or feature (e.g., a navigation bar panel, a main content panel).  
- **Leverage Templates**: If you find yourself repeatedly creating similar layouts, mark a Panel as a template to maintain consistency.  
- **Mind Performance**: Overusing nested Panels can become complex. Keep the hierarchy clear and well-organized for easier maintenance.  
- **Combine with Logic & Events**: Use **Event Actions** to dynamically show/hide or update Panel properties in response to user inputs.

---

By harnessing the **Panel** element’s flexibility—alongside its advanced features like **Tab System** and **Templates**—you can design dynamic, organized, and reusable sections throughout your eMachine Labs application. Panels form the backbone of your UI, hosting everything from basic labels to powerful, data-driven components like calendars or tables.
