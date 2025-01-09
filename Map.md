# Map UI Element

A **Map** element displays an interactive Google Maps view within your application. Like other UI components, it supports **Transform** (position/size) and **Properties** (visibility, element ID, etc.). Additionally, it offers a set of map-specific configurations—such as zoom levels, map view types, and the ability to add **Features** and **Locations** with custom markers and info bubbles.

---

## Key Characteristics

1. **Displays a Google Map**  
   - Places an embedded map within a **Panel** (or other container) to show geographical data, markers, or routes.

2. **Common Properties**  
   - **Transform**: Control the Map element’s size and position (e.g., in pixels or percentages). See [Transform](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#1-transform)
   - **Properties**: Manage basic visibility, element ID, logic name, and other flags. See [Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#2-properties)
   - **Attributes** may also be available, depending on your project’s needs. See [Attributes](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties#4-attributes)
  - (See the [Common UI Element Properties](https://github.com/jituhooda/blocklyhelp/wiki/Common-UI-Element-Properties) guide for more information.)

---

## Additional Map Properties

### 1. Zoom
- **Description**: Sets the initial zoom level of the map (e.g., “7” for a moderately zoomed-out view).  
- **Usage**: Increase or decrease the numeric value to adjust how closely the map is displayed by default.

### 2. Map View Type
- **Description**: A dropdown that determines the style of the map. Common options include:  
  - **Roadmap** (default)  
  - **Satellite**  
  - **Terrain**  
- **Usage**: Choose the view type that best suits your application’s context—e.g., **Satellite** for aerial imagery or **Terrain** for topographical details.

---

## Features

The Map UI element allows you to attach **Features**—these can be overlays, polygons, or other map-based annotations.

- **Feature Name & Type**  
  - **Description**: Each Feature has a **name** and a **type** (e.g., String, Number, Image, Video, Document, Audio and Table).  
  - **Usage**: Add multiple features to represent routes, highlight areas, or display regions.  
- **Add / Update / Delete**  
  - **Description**: Manage features dynamically.  
  - **Usage**: Click **Add (Plus Icon)** to create a new Feature entry, **Update** existing ones, or **Delete** if no longer needed.

---

## Locations

In addition to Features, the Map configuration supports **Locations**—each representing a specific point on the map with a marker and descriptive info.

1. **Latitude & Longitude**  
   - **Description**: Numeric coordinates for the location (e.g., 37.7749, -122.4194 for San Francisco).  
   - **Usage**: Manually enter coordinates or use the **Address** field to auto-populate these values.

2. **Address**  
   - **Description**: An auto-complete field that displays matching addresses as the user types, easing location input.  
   - **Usage**: Type the address or place name. The platform suggests possibilities—select one to auto-fill the required address.

3. **Marker**  
   - **Description**: An icon or image representing the location on the map.  
   - **Usage**: Clicking the **Marker** field opens an asset selection pop-up (as shown in the screenshot), allowing you to pick from uploaded icons or images.

4. **Is Primary**  
   - **Description**: A checkbox to designate the main or “primary” location among many.  
   - **Usage**: Check this if you want to highlight a particular location or center the map on it.

5. **Description**  
   - **Description**: A text area for notes or details about the location.  
   - **Usage**: Could include location-specific info (e.g., “Main Office,” “Customer Site,” etc.).

6. **Bubble Info**  
   - **Description**: Configures a pop-up bubble that appears when a user clicks the marker.  
   - **Properties**:  
     - **Font Size** & **Color**: Style the text inside the bubble.  
     - **Alignment**: Left, center, or right alignment for bubble text.  
     - **Background**: The bubble’s background color (e.g., green).  
     - **Bubble Icon**: If checked, you can attach an icon inside the info bubble as well.  
   - **Usage**: Provide a quick description or label for the location. The bubble displays when the marker is clicked.

7. **Add / Remove Locations**  
   - **Description**: You can add as many locations as needed using **Add Location**.  
   - **Usage**: Each new location entry includes latitude, longitude, address, marker, and bubble info. Remove a location by clicking the trash can icon.

---

## Configuration Steps

1. **Add the Map Element**  
   - Drag **Map** from **UI Elements** onto a **Panel** in your **Canvas**.

2. **Set Common Properties**  
   - Under **Transform**, position and size the map.  
   - In **Properties**, control visibility, ID, and other general flags.

3. **Adjust Map Settings**  
   - **Zoom**: Enter an integer (e.g., 7) for your initial zoom.  
   - **Map View Type**: Select **Roadmap**, **Satellite**, or **Terrain** from the dropdown.

4. **Add Features (Optional)**  
   - Click **+** under **Feature** to create a new feature.  
   - Assign a **Name** and **Type**; for example, a polygon to highlight a region.  
   - Update or delete features as needed.

5. **Add Locations**  
   - Click **Add Location** to insert a new location entry.  
   - Fill in **Address** (the auto-complete field), or **Latitude**/**Longitude** if you have coordinates.  
   - Choose a **Marker** image if desired.  
   - Enter any **Description** or **Bubble Info** details.  
   - Repeat for additional points on the map.

6. **Preview & Test**  
   - Click **Save**, then open the **Web Viewer** or mobile preview.  
   - Verify the map renders at your specified **Zoom** and **View Type**.  
   - Ensure all added Features and Locations appear correctly with their markers and bubble info.

---

## Best Practices

1. **Use Meaningful Markers**  
   - Provide distinct icons to differentiate location types (e.g., store vs. office vs. event site).

2. **Bubble Info for Quick Reference**  
   - Keep descriptions concise—just enough detail so users can understand the significance of each location.

3. **Leverage Address Auto-Complete**  
   - Minimizes typos and ensures accurate latitude/longitude data.  
   - A must for user-generated input scenarios.

4. **Zoom & View Type**  
   - Adjust your **Zoom** level based on how detailed you want the default view to be.  
   - **Roadmap** for standard navigation, **Satellite** or **Terrain** for specialized use cases.

5. **Manage Multiple Locations & Features**  
   - If your app includes many points, consider categorizing or color-coding them using different marker icons or background colors.

---

By configuring the **Map** UI element’s zoom, view type, and optional **Features** and **Locations**, you can create rich, interactive maps within your eMachine Labs application. Whether you’re plotting user check-ins, highlighting service areas, or guiding users to key destinations, the Map component offers a versatile, visually engaging way to present geographic data.
