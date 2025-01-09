# Application Configuration

The **Application Configuration** panel provides a centralized way to view and modify an app’s core settings and metadata. This panel typically appears on the right side of the screen under the **Inspect** tab (next to **API Execution**). Below is an overview of each field and option, along with how they can be used to customize your application.

---

## Properties

1. **Name**  
   - **Description**: The display name for your app.  
   - **Usage**: Update this field to change how the app is identified throughout the platform (e.g., project lists, dashboards).

2. **Description**  
   - **Description**: A short summary or note about the app’s purpose or functionality.  
   - **Usage**: Use this field to help you or your team quickly understand the app’s context and scope.

3. **User ID**  
   - **Description**: The email address (userid) tied to the account that created or owns the application.  
   - **Usage**: This is typically auto-populated based on your login credentials.

4. **Initial App**  
   - **Description**: A checkbox option indicating if this application should be treated as the default or initial app while using cellphone deices or webviewer if you have multiple applications.  
   - **Usage**: Enable this if you want the platform (or a larger project ecosystem) to load this app first by default.

5. **Latitude & Longitude**  
   - **Description**: Geographical coordinates where the app is primarily intended to be used or associated.  
   - **Usage**: Populate these if your app is location-based or uses geolocation features.

6. **Location**  
   - **Description**: A more human-readable version of the app’s location (e.g., city, venue, or address).  
   - **Usage**: Useful if your app ties into map services, local event listings, or location-based notifications.

7. **Image ID**  
   - **Description**: A unique identifier associated with the application.  
   - **Usage**: Its auto-generated and tied to backend assets; can be referenced in logic or workflows.

8. **Home Screen**  
   - **Description**: Defines which screen or canvas appears first when the app is launched.  
   - **Usage**: Select from any available screens in your project. This is often your main landing page.

9. **Thumbnail**  
   - **Description**: A URL or path pointing to a small preview image representing your app in dashboards or project lists.  
   - **Usage**: Paste a link to a hosted image, or use the **Upload** feature to store it directly in the platform.

10. **App Images**  
   - **Description**: An upload area where you can add additional images for use throughout your app.  
   - **Usage**: Drag and drop or upload any images, icons, or other media you want available in the project. These may be used for backgrounds, UI elements, or marketing assets.

---

## Thumbnail Preview

- Displays your currently selected thumbnail image.  
- Clicking on or hovering over the thumbnail may offer options to update or remove it.  
- Useful for quickly confirming you have the right image representing your app.

---

## QR Codes

1. **Scan to View in Mobile**  
   - **Description**: Automatically generated QR codes that link to your app for easy mobile device testing.  
   - **Usage**: Use any QR scanning application to quickly open the app on a phone or tablet.

2. **Add QR Codes**  
   - **Description**: A button that allows you to generate additional QR codes, each with a unique deep link or custom URL scheme.  
   - **Usage**: Perfect for scenarios where you need multiple links—for instance, different environments, user roles, or dedicated testing branches.

3. **QR Code Fields**  
   - **Description**: The text field next to each newly added QR code indicates the specific deep link or URL.  
   - **Usage**: Modify these links to point to various app endpoints (e.g., testing, production) or to embed custom parameters.

4. **QR Code Thumbnails**  
   - **Description**: Preview images of the generated QR codes.  
   - **Usage**: Save these images or print them out for easy scanning.

5. **Delete Icon**  
   - **Description**: A trash can icon next to each QR code.  
   - **Usage**: Click this icon to remove a specific QR code if it’s no longer needed.

---

## Menu Options

This section allows you to control the position, appearance, and behavior of your app’s menu or floating UI menu component.

### Key Fields

- **Position (X, Y)**  
  - **Description**: Numerical fields that set the exact horizontal (`X`) and vertical (`Y`) positions for the menu component on the screen.  
  - **Usage**: Adjust these values to position your menu in the desired location. Typically, values range between `-0.5` and `0.5`, where `-0.5,-0.5` is the bottom-left corner and `0.5,0.5` is the top-right corner.

- **Color**  
  - **Description**: A color picker to set the background or accent color of the menu.  
  - **Usage**: Choose a color that aligns with your app’s branding or theme.

- **Menu Preview**  
  - **Description**: A visual representation of the menu structure.  
  - **Usage**: Hover or interact with the preview to see how the menu might appear in the final UI. Some platforms allow direct resizing or drag-and-drop repositioning here.

---

## Project Version

Version control is crucial for collaboration and iterative development. The **Project Version** panel helps you track app changes over time. All applications built on platform are version controlled with major.minor version format. While minor version (**Iteration**) is auto incremented while saving application, you can choose to bump up major version (**Version**) as well. User can go back to any version and iteration of the application as per the need. 

### Key Fields

- **Effective Version**  
  - **Description**: Indicates which version of the project is currently active or “effective.”  
  - **Usage**: Set to “Latest” for ongoing development or switch to a specific version for testing a previous state.

- **Version No**  
  - **Description**: The numeric identifier for the current major version of your project.  
  - **Usage**: Increment this number for major releases, new feature sets, or significant changes.

- **Version Comments**  
  - **Description**: A text area for describing what changed in this version (e.g., “Initial Upload Version”).  
  - **Usage**: Provide context for teammates or your future self about what was done in this release.

- **Iteration No**  
  - **Description**: A secondary identifier often used for minor updates or patches within a major version.  
  - **Usage**: Increase this number for small fixes or incremental improvements that don’t warrant a full version change.

- **Iteration Comments**  
  - **Description**: Additional notes to detail minor updates made within the current version.  
  - **Usage**: Helpful for sprint-based development or quick bug fixes.

- **CheckOut / Save**  
  - **Description**: Buttons for finalizing and saving your version changes or checking out a specific version (depending on your platform’s configuration).  
  - **Usage**: Click **Save** to confirm your version settings. **CheckOut** is often used in multi-user environments to lock or unlock the version for editing.

- **Compare**  
  - **Description**: This option allows you to compare two iterations of same or different version and show what has changed. This helps review the iterative progress of application buildout.  
  - **Usage**: Click **Compare Icon** to launch compare pop up. You can select two sets of version and iterations. Clicking **Compare** will show the difference between those two iterations. You can optionally discard the pop up by clicking **Cancel**.

---

## Application Preferences

The **Application Preferences** panel offers feature toggles and configuration variables that control advanced aspects of your app’s runtime behavior. It allows application builder the option to change the values of default system properties for this specific application.

Each row in table represents a **Cell Config Name** with a **Cell Config Value**, along with actions to edit or revert. Each preference has an **Action** button (typically an **Edit** icon) to modify or revert the setting.

---

## App Variables

**App Variables** are global or project-level values that can be referenced across screens while building visual components. They often store branding colors, text strings, or commonly used data that needs to remain consistent throughout the app.

### Examples

- **Primary Panel, Secondary Panel**  
  - **Usage**: Typically hold color values or styling for your app’s main panels and backgrounds.
- **Primary Button, Secondary Button**  
  - **Usage**: Store the default colors, hover effects, or shapes for your buttons.  
- **Primary Text, Secondary Text**  
  - **Usage**: Set the default fonts, text colors, or styles for headings vs. body text.

#### Adding or Removing Variables
- **Add (+)**: Click the plus sign to create a new variable.  
- **Trash (🗑)**: Remove a variable you no longer need.

---

## 5. Attributes

The **Attributes** section (not fully shown in the screenshots) typically provides advanced customization or meta-data entries specific to your project’s needs. You can store additional key-value pairs or define custom properties for specialized app behaviors.

---

## Best Practices

1. **Use Version Control Wisely**  
   - Increment your **Version No** for large releases and use **Iteration No** for smaller updates. This makes it easier to roll back or troubleshoot if needed.

2. **Minimize Feature Toggles**  
   - Keep toggles like `FeatureMode_AR` or `FeatureMode_Bluetooth` disabled if unused. This helps maintain app performance and clarity.

3. **Leverage Global Variables**  
   - Store commonly used colors, text, or layouts in **App Variables** to ensure consistency and speed up updates across multiple screens.

4. **Regularly Save & Comment**  
   - Use the **Project Version** comments to document your changes so the entire team can follow the history of the project.

5. **Test with Debug Mode**  
   - Enable `DebugMode` when you’re troubleshooting or testing new features, and switch it off before deploying to production.

---

With these advanced configuration panels, you have granular control over your application’s layout, versioning, and feature set. By optimizing settings and variables here, you’ll streamline your workflow, ensure consistency across your app, and maintain a clear record of development progress.

---

## Best Practices & Tips

- **Use Meaningful Descriptions**: Provide clear, concise information in the **Description** field to help teammates and stakeholders understand your app at a glance.  
- **Set the Correct Home Screen**: Ensure your **Home Screen** is correctly pointed to the primary page users should see first.  
- **Maintain Thumbnails & Images**: Keep your thumbnails and assets current, especially if the app’s visuals change over time.  
- **Test With QR Codes**: Quickly scan the QR codes from various mobile devices to confirm that your app launches properly and that deep links work as intended.  
- **Keep Location Data Accurate**: If your app relies on geolocation features, regularly update **Latitude/Longitude** and **Location** for accurate user experiences.

---

By properly configuring the properties in this panel, you’ll ensure your application is well-documented, visually consistent, and easily accessible across devices. This setup also streamlines collaboration, as anyone with the appropriate permissions can quickly understand and update the app’s core settings. Happy building!
