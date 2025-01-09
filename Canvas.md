# Canvas

A **Canvas** represents a distinct screen in your eMachine Labs application. It acts as the root container where you place **Panel** elements, which in turn can contain all other UI components. Each Canvas is fixed to the size of the screen or viewing area, making it non-editable in width and height.

---

## Key Characteristics

1. **Screen-Level Container**  
   - Each Canvas is essentially one “page” or “screen” in your application.  
   - You can have multiple Canvases in a single project to navigate between different screens or app flows.

2. **Holds Only Panels Directly**  
   - The Canvas itself can only contain **Panel** elements.  
   - From there, Panels can hold Buttons, Text, Images, etc.

3. **Fixed Sizing**  
   - The dimensions (**W**, **H**) of the Canvas are automatically set to fill the device or browser window.  
   - You cannot manually change a Canvas’s width or height, ensuring it always fits the application’s display region.

4. **Properties**  
   - A Canvas includes the following property categories:
     - **Transform**  
     - **Properties**  
     - **Children Layout**  
     - **Style Selection**  
     - **Attributes**  
   - **Transform**, **Properties**, **Children Layout**, and **Attributes** behave similarly to other UI elements (see [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) for more information).

---

## Style Selection

While many properties of a Canvas mirror those of standard UI elements, the **Style Selection** panel offers unique visual customization options for the entire screen:

1. **Select Theme**  
   - **Description**: A text or dropdown field to choose a predefined styling theme.  
   - **Usage**: Quickly apply a consistent look and feel—such as colors, fonts, or default backgrounds—across the entire Canvas.

2. **Source Image**  
   - **Description**: An optional field to specify a background image for the Canvas.  
   - **Usage**: Click the circle image preview or insert a URL/path to set a background. Great for branding, wallpapers, or decorative layouts.

3. **Preserve Aspect**  
   - **Description**: A checkbox that ensures the background image maintains its original width-to-height ratio, rather than stretching or squashing to fit.  
   - **Usage**: Check this to keep images from distorting across various device screen sizes.

4. **Border**  
   - **Description**: Enables a border around the entire Canvas.  
   - **Usage**: Check the box to turn it on, then set a numeric value for thickness. Pair with a color option (when available) to style the border according to your app’s theme.

---

## Workflow Example

1. **Create a Canvas**  
   - When you start a new screen, eMachine Labs automatically provides a Canvas.

2. **Add a Panel**  
   - Drag and drop a **Panel** UI element onto the Canvas. This Panel becomes the primary container for other UI elements (Buttons, Text, Images, etc.).

3. **Adjust Common Properties**  
   - Update any **Transform**, **Children Layout**, or **Attributes** if needed. (Refer to our [Common Properties](#) guide.)

4. **Apply Styles**  
   - In **Style Selection**, optionally choose or define a theme, set a background image, or enable a border to differentiate this screen’s look from others.

5. **Save & Preview**  
   - Click **Save**, then launch your application in a **Web Viewer** or mobile preview to see how the Canvas looks on different device sizes.

---

## Best Practices

- **Use Multiple Canvases**: Break down complex applications into multiple screens, each with its own Canvas for clarity and organization.  
- **Keep Backgrounds Relevant**: If you use a background image, ensure it complements the content rather than distracting from it.  
- **Test Responsiveness**: With **Preserve Aspect** checked, verify the background behaves correctly across phones, tablets, and desktop browsers.

---

A well-organized Canvas sets the stage for your entire application. By leveraging **Panels** within each Canvas and customizing style options, you can create compelling, visually consistent screens that give users an intuitive experience from start to finish.
