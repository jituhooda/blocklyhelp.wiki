# Form (UI Helper)

A **Form** in eMachine Labs isn’t just another UI element—it’s a **smart helper** that streamlines the process of creating and configuring form fields all at once. When you drag a Form onto a panel, a dedicated configuration pop-up appears, allowing you to specify form fields, data sources, layout, and even a built-in submit button.

---

## How It Works

1. **Drag & Drop Form**  
   - Drag the **Form** icon from the **UI Elements** menu onto your Panel.  
   - A pop-up window (the “Add Form Element” dialog) appears, offering a guided way to build your form.

2. **Configure Form Fields**  
   - In the pop-up, you can add, edit, or remove fields (e.g., “Region,” “Population,” “Location”).  
   - Each field has a **Label** and a **Type**.

3. **Reorder Fields**  
   - Drag the “burger” icon (≡) next to each field to reposition it in the form order.

4. **Choose Theme**  
   - Select from multiple style templates for your form. This changes the overall look of labels, inputs, and the optional submit button.

5. **Add Submit Button** (Optional)  
   - Check **Add Submit Button** at the bottom if you want a pre-configured button to submit the form data.

6. **Click “OK”**  
   - Once you’re satisfied, clicking **OK** auto-generates the form in the panel using your chosen layout, theme, and field types.

---

## Field Types

When adding or editing a form field, you can choose one of the following **Types** (as shown in the second image):

- **TextInput**  
  - Standard single-line text entry.
- **Number**  
  - Accepts numeric input (e.g., integers, decimals).
- **DateInput**  
  - A date picker element (calendar pop-up).
- **TimeInput**  
  - A time selector (hours/minutes, AM/PM or 24-hour).
- **Dropdown**  
  - A collapsible list of predefined options.
- **Text**  
  - Static text for labels or instructions (non-editable by the user).
- **Slider**  
  - A draggable control to pick a value within a specified range.
- **Image**  
  - An image field (could allow image selection in some workflows).
- **Toggle**  
  - A switch-like control for on/off states.

*(Note: The actual appearance and additional properties of these field types are governed by the underlying UI element definitions.)*

---

## Sourcing Labels Dynamically

Rather than manually typing each field label, you can pull in labels (and possibly default values) from an external **Data Source**. Clicking **Select Data Source** in the form dialog opens a new pop-up with multiple options:

1. **From API**  
   - Displays a list of your available APIs (searchable if you have many).  
   - After selecting an API, the system shows its request/response structure.  
   - Choose a node (table-like structure or array of objects) to generate form labels automatically.  
   - Example: If you select `invokeAPI → response → data`, all keys in that node might become form labels.

2. **From JSON**  
   - Paste or upload raw JSON. The keys in the JSON structure become potential form labels.

3. **From Comma Separated**  
   - Enter labels as comma-separated values (e.g., `firstName, lastName, email, age`).  
   - Each comma-delimited value becomes a label in your form.

4. **Database**  
   - If you have configured databases, select one (e.g., “DevData”) from a dropdown.  
   - A second dropdown lists all tables in that database.  
   - Choosing a table (e.g., `app_users`) generates form labels based on its column names.

---

## Theme Selection

Below the field configuration panel, you’ll see multiple **Theme** previews. Click a thumbnail to pick a style for:

- Label alignment and font style  
- Input shape (rounded corners, etc.)  
- Button style (for the optional submit button)

---

## Adding & Editing Fields

1. **Add Field**  
   - Click the **+** or empty field line to insert a new label-type pair.  
   - Specify the field’s **Label** (the text displayed to users) and **Type** (from the list above).

2. **Edit Field**  
   - Modify any existing field by updating its label text or changing the **Type** dropdown.

3. **Delete Field**  
   - Click the trash can icon (🗑) next to a field to remove it.

4. **Rearrange Fields**  
   - Grab the hamburger (≡) icon and drag the field up or down to rearrange rows.

---

## Submit Button

- **Add Submit Button**: By default, a single submit button is added to the form.  
  - Uncheck if you plan to create your own custom button or if the form is for display-only.  
  - If checked, a **Submit** button will appear in the generated form. You can later attach **Event Actions** to define what happens upon submission (e.g., call an API, store data in a database, etc.).

---

## Example Workflow

1. **Drag Form onto Panel**  
   - The “Add Form Element” dialog pops up.

2. **Select Data Source** (Optional)  
   - If you’d like to generate labels from an API or database table, click **Select Data Source**.  
   - Choose **From API**, pick the API, and select a node to map. Or choose **Database** and select a table.

3. **Review Fields**  
   - Inspect or modify the auto-generated fields. If the data source includes extra fields you don’t need, delete them.

4. **Set Types & Order**  
   - Convert certain fields to **Number**, **DateInput**, or **Toggle** as needed.  
   - Drag fields in your preferred order.

5. **Pick Theme & Submit Button**  
   - Choose a visual style from the theme previews.  
   - Decide whether to keep the **Add Submit Button** option.

6. **Confirm**  
   - Press **OK**. The form is placed on your panel with your chosen layout.  
   - Proceed to define any additional logic (validations, event triggers) as needed.

---

## Best Practices

- **Leverage Data Sources**: If your form closely matches data from an API or database table, sourcing labels dynamically saves time and reduces typos.  
- **Use Appropriate Field Types**: Mapping each label to the correct type (e.g., DateInput for dates) improves user experience and data integrity.  
- **Simple Layout**: Keep your form straightforward; many fields can be overwhelming. Split large forms into multiple steps or panels if needed.  
- **Styling & Themes**: Pick a theme that aligns with your app’s branding. You can fine-tune fonts, colors, and button styles later if necessary.  
- **Validation & Logic**: Once the form is placed, you can add validation logic or event actions to each field or to the submit button.

---

By using the **Form** helper, you can rapidly prototype and configure data-entry interfaces. Whether pulling labels from an external API, a database table, or simply typing them in manually, the Form streamlines what would otherwise be a field-by-field chore—letting you focus on creating intuitive, attractive, and data-driven forms with minimal effort.
