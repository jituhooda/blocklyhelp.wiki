# Table UI Element

A **Table** element makes it simple to display tabular data within your application—whether imported from a CSV file, fetched from an API, connected to a database, or even pulled from a Google Sheet. Like other UI elements, the Table supports **Transform**, **Properties**, and **Attributes**, but it also includes specialized configurations for data source selection, column visibility, data types, charts, and layout styling.

---

## Key Workflow

1. **Drag & Drop Table**  
   - When you drag a **Table** onto a panel, an initial pop-up dialog appears, letting you choose how to create or select the table data.

2. **Select a Data Source**  
   - As shown in the second image, you can choose from the following:
     - **CSV**: Import data from a local CSV file.  
     - **API**: Fetch data from an external or internal API. (Similar to Form UI element’s “From API” description—details below.)  
     - **Asset**: Pick a pre-uploaded table (often a CSV) from your **My Assets** library.  
     - **Google sheet**: Provide a shareable URL to pull data from a Google Sheet.  
     - **Database**: Select an existing database and table (same steps as in Form UI element for “Database” source—details below).

3. **Confirm Selection**  
   - Upon clicking **OK**, the system fetches or references the chosen data source and displays the resulting table on your panel, as in the fifth image.

---

## Data Source Details

### 1. CSV
- **Description**: Imports a local CSV file (e.g., from your laptop/desktop).  
- **Workflow**: After choosing **CSV** and clicking **OK**, a file picker opens so you can upload/select a CSV file.  
- **Result**: The Table element parses the CSV headers and rows, auto-generating columns for each field.

### 2. API  
*(Copied from the Form UI element description, as requested.)*  
- **From API**:  
  - Displays a list of your available APIs (searchable if you have many).  
  - After selecting an API, the system shows its request/response structure.  
  - Choose a node (table-like structure or array of objects) to generate the table columns automatically.  
  - Example: If you select `invokeAPI → response → data`, all keys in that node might become columns for your table.

### 3. Asset
- **Description**: If you’ve already uploaded a CSV or table-like data to your **My Assets**, pick it here.  
- **Workflow**: A file browser displays your stored assets. Select any listed CSV or table.  
- **Result**: The Table is populated with the rows/columns from that asset.

### 4. Google Sheet
- **Description**: Allows referencing a public (or shareable) Google Sheet via URL.  
- **Workflow**: Paste the sheet’s URL into the field; the platform retrieves the sheet data.  
- **Result**: The Table uses the sheet’s rows and columns. The sheet must be shareable/readable for the platform to import it.

### 5. Database  
*(Same steps as for “Database” in Form UI element.)*  
- **Description**: Connect to your configured database (e.g., “DevData”), then pick a table from a dropdown list of available tables.  
- **Workflow**: Once selected, the columns from that table are used to form the Table element.  
- **Result**: The Table shows real-time or on-demand data from the chosen database table.

---

## Table on the Panel

Once created, the table appears on the panel (fifth image), typically with a header row, rows of data, and optional pagination controls or filter/search options.

---

## Properties & Configuration

After the Table is placed, you can revisit its configurations via the **Properties** section. Key options include:

### 1. Data Source
- **Description**: Click **Data Source** to switch or update your table’s data source (CSV, API, Asset, Google Sheet, or Database).

### 2. Header Properties
- **Description**: Click **Header Properties** to open a pop-up (seventh image) with in-depth column configuration:
  - **Column Name & Visibility**: Choose which columns are visible or hidden.  
  - **Column Width**: Define a fixed width (in %) for each column.  
  - **Key ID**: Mark a column as the primary identifier (used in advanced features).  
  - **Data Type**: Select `String`, `Image`, `Number`, `Date`, `URL`, `Boolean`, `Time`, `Currency`, `List`, etc.  
  - **Display Name**: Change the column heading to a more user-friendly label.  
  - **Formulas & Constants**: Optionally define a formula for a column or set a constant value. Columns can be made editable, with min/max constraints for numeric or date fields.

### 3. Appearance & Layout
- **Color Theme**: A palette of presets for the table’s title, headers, odd rows, even rows, and footer.  
- **Border Type**: Quick presets for table borders (none, all sides, internal lines, etc.).  
- **Pagination & Filter Search**: Check **Pagination** to break large data sets into pages (e.g., 20 items per page). Enable **Filter Search** for user-driven searching.  
- **Chart Type**: Instead of displaying rows and columns, you can choose to display the data in a bar, line, or pie chart. The user can also toggle between table and chart views, depending on the **Chart Filters**.

### 4. Text Styling
*(Similar to [Text-Based Elements](#) in Common UI Properties.)*  
You can configure the style for:

- **Headers**: Font family, size, color, alignment, wrapping, overflow, and optional **Header Height**.  
- **Rows**: Minimum and maximum row height, text alignment, color, and font styles for row content.  
- **Title**: The table’s title bar text, if used.  
- **Footer**: If a footer row is present, style it similarly (font, color, alignment, etc.).

---

## Advanced Table Features

- **Editable Cells**: Mark certain columns as editable, letting users change values directly in the Table UI.  
- **Data Validation**: You can enforce min/max constraints for numeric columns or date ranges.  
- **Formulas**: Dynamically calculate a column’s value based on other columns (e.g., row-based computations).  
- **Multiple Views**: Switch between Table layout or a chart (bar, line, pie, or more) based on the same data.  
- **Key Columns**: Marking a column as a key can help with indexing or advanced manipulations (like ensuring unique IDs).

---

## Best Practices

1. **Choose Data Source Wisely**  
   - For large or dynamic data sets, an **API** or **Database** might be more efficient.  
   - For static or minimal data, **CSV** or **Google Sheet** could be simpler.

2. **Hide Unneeded Columns**  
   - If your data source includes extra fields, disable them in **Header Properties** for a cleaner layout.

3. **Use Pagination for Large Tables**  
   - Avoid performance slowdowns by limiting the number of rows displayed at once.

4. **Styling for Readability**  
   - Alternate row colors (odd/even) or apply a **Color Theme** to improve usability.

5. **Editable Columns with Constraints**  
   - If letting users input or modify data, set appropriate data types, min/max values, or formulas.

6. **Chart Integration**  
   - Leverage **Chart Type** to give users a quick visual summary of the tabular data.  
   - Enable or disable chart filters (line, bar, pie) to match your application’s needs.

---

By combining flexible data sourcing (CSV, API, Asset, Google Sheet, or Database) with column-level customization, pagination, and optional charting, the **Table** UI element offers a powerful, all-in-one solution for displaying and interacting with structured data in your eMachine Labs application.
