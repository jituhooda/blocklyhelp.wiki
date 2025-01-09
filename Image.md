# Image UI Element

An **Image** element displays a picture, icon, or other graphic asset within your application. Like the **Button** element, it inherits eMachine Labs’ **common properties**—**Transform**, **Properties**, **Attributes**, and **Event Actions**—but also includes image-specific configurations such as **Source Assets**, **Preserve Aspect**, and optional **Gradient** overlays.

---

## Key Characteristics

1. **Visual Content**  
   - Displays images in various formats (PNG, JPG, SVG, etc.), which can be uploaded or pulled from a library of icons.

2. **Common Properties**  
   - **Transform**: Precisely position and size the image in pixels or percentages. See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Manage visibility, IDs, logic name, and more. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes**: Store custom metadata or reference values for advanced logic. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
   - **Event Actions**: Define interactivity (e.g., clicking an image to navigate, show a pop-up, or run a workflow). See [Event Actions](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-event-actions)
   - (See our [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for details.)

---

## Additional Image Properties

From the provided screenshots, the **Image** element includes specialized fields to control how images are sourced and displayed:

1. **Source Assets**  
   - **Description**: The file or asset you want the image to display.  
   - **Usage**: Choose from your uploaded library (Icons, Images) or reference an App Variable that points to an image file.  
   - **Tip**: You can filter or search your asset library for quick selection.

2. **Preserve Aspect**  
   - **Description**: Maintains the original aspect ratio of the image, preventing distortion.  
   - **Usage**: Check this box if you want the image to scale proportionally rather than stretch to fit a custom size.

3. **Gradient**  
   - **Description**: Overlays a gradient on top of or behind the image (based on platform behavior).  
   - **Usage**: Enable this to add a stylistic gradient effect, often used for branding or emphasis.

4. **Collidable**  
   - **Description**: A toggle often used in advanced scenarios (e.g., AR or custom collision detection), allowing the image to interact with other objects or triggers.  
   - **Usage**: If your app logic involves collision or AR detection, enable **Collidable**. Otherwise, leave it unchecked.

5. **Ignore Layout / Template** (Optional)  
   - **Ignore Layout**: Allows absolute positioning or free-form layout instead of following typical flow or container rules.  
   - **Template**: Marks the image as a reusable template, so new images can inherit the same properties (e.g., default size, position).

---

## Configuration Steps

1. **Add the Image Element**  
   - Drag **Image** from the **UI Elements** panel onto a **Panel** in your **Canvas**.

2. **Set Common Properties**  
   - Under **Transform**, specify size and position.  
   - **Properties** can be used to control visibility or name the element (e.g., `Image-1`).  
   - Attach **Attributes** if you need to store custom data or references.

3. **Select Your Image (Source Assets)**  
   - Click the **Source Assets** area to open the asset library.  
   - Choose from **Icons**, **Images**, or **App Variable** references.  
   - If you haven’t uploaded an asset yet, you can do so here.

4. **Enable Preserve Aspect (Optional)**  
   - Check **Preserve Aspect** if you want the image to maintain its original width-to-height ratio.

5. **Add a Gradient or Adjust Other Settings (Optional)**  
   - Toggle **Gradient** if you’d like a visual overlay.  
   - Toggle **Collidable** for advanced interaction scenarios.

6. **Configure Event Actions**  
   - If you want the image to respond to clicks or gestures, define the appropriate **Event Actions** (e.g., open a pop-up, navigate to another screen).

7. **Save & Preview**  
   - Save your project and launch the **Web Viewer** or mobile preview to confirm the image’s appearance and behavior.

---

## Best Practices

- **Use High-Quality Images**  
  - Ensure your images are optimized for clarity without excessive file size.
- **Maintain Aspect Ratio**  
  - Check **Preserve Aspect** for brand logos or photos that shouldn’t be distorted.
- **Label Images for Logic**  
  - Give the image a clear **Element ID** or **Logic Name** if you plan to reference it in workflows or logic blocks.
- **Consider Layout Flow**  
  - If you want the image to fit seamlessly in a row or column layout, leave **Ignore Layout** unchecked. Otherwise, check it for manual positioning.
- **Use Collidable Only If Needed**  
  - Keep **Collidable** off unless you’re specifically implementing advanced interactions, such as AR collision detection.

---

By applying these image-specific configurations—alongside the standard **Transform**, **Properties**, **Attributes**, and **Event Actions**—you can seamlessly integrate images, icons, and other visual assets into your eMachine Labs application. Whether you’re displaying a user avatar, a company logo, or a dynamic gallery, the **Image** element offers the flexibility and customization you need.
