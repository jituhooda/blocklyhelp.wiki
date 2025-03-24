# Public Templates in eMachine Labs

The **Public Templates** feature in eMachine Labs allows an author to create shareable UI elements and associated logic. Other users can then copy and reuse these templates in their own projects, saving time and promoting consistency across applications. This page explains how to create, manage, and use Public Templates.

---

## What Are Public Templates?

A **Public Template** is a **generic UI + Logic** package containing:
- A **Panel** or **Canvas** (as the root UI container).
- A **dedicated Logic Workspace** that holds the necessary blocks for that UI.

Once made public, anyone can copy this template into their own project, including the associated logic workspace.

---

## Guidelines for Making a Template Public

1. **Dedicated Logic Workspace**
   - All logic for the template must reside in **a separate logic workspace**.  
   - That workspace should **only** contain blocks relevant to the template; unrelated blocks are not allowed.
2. **Unique Name**
   - Each public template name must be **unique** across all public templates.
3. **Minimum Description**
   - When saving a template as public, authors must include a **detailed description** (at least **50 characters** long) explaining what the template does.
4. **Root Container Requirement**
   - Only a **Panel** or **Canvas** can be declared a public template (validated in the UI).
5. **Updating Public Templates**
   - Authors can update an existing public template and **re-publish** it.
6. **Removal of Public Templates**
   - Authors can also **remove** a template from public if they no longer want it to be shared.

---

## Steps to Make a Template Public

1. **Design the UI Components**  
   - Build your Panel/Canvas with the desired UI elements in your project.

2. **Create a New Logic Workspace**  
   - Give the workspace a **descriptive name** that matches (or clearly relates to) the template you plan to publish.  
   - Place all **logic blocks** relevant to the template in this workspace only.

3. **Select Panel/Canvas in MyProjects**  
   - Navigate to **My Projects**.  
   - Choose the Panel or Canvas you want to make public.

4. **Access the 'Make Public Template' Button**  
   - In the **right property navigation** panel, scroll to the bottom.  
   - Click **Make Public Template**.  
   - A dialog will open, prompting you to confirm details like template name, description, and associated logic workspace.

5. **Address Any Validation Errors**  
   - If your setup violates any guideline (e.g., missing logic workspace, name duplication, short description), the UI will prompt you to correct it.

6. **Publish the Template**  
   - Upon successful validation, your selected Panel/Canvas is now a **Public Template**.  
   - It appears in the “Public Template” section for others to discover.
   - Go to Public Template section and upload required and relevant images for this public template

7. **Updating an Existing Template**  
   - If the Panel/Canvas is already public, you’ll see two buttons:
     - **Update Public Template**: Change the existing template’s UI/logic, then re-publish it.
     - **Remove Public Template**: Delete it from public availability so others can no longer copy it.

8. **Removing a Public Template**  
   - If you no longer want the template to be publicly accessible, click **Remove Public Template**.

---

## Steps to Use a Public Template

1. **Select Where to Copy**  
   - In your own project, **right-click** on a Panel/Canvas (the destination for the template).  
   - Choose **“Copy Public Template”** from the context menu.

2. **Browse Available Templates**  
   - A **Public Template UI** dialog appears, listing **names** and **descriptions** of available public templates. 
   - Public Templates will also be associated with its relevant images to better reflect its usage.
   - The description will also include when it was published and updated.

3. **Select & Confirm**  
   - Pick the template you want.  
   - Click **Select** to copy it into your chosen Panel/Canvas, along with the associated logic workspace.  
   - Or click **Cancel** to return without copying.

4. **Result**  
   - The template’s UI elements appear in your project, and the relevant **logic workspace** is imported and saved automatically.
   - Please note that element ids used in this template will automatically be updated in logic workspace.

---

## FAQ

**Q: Can I rename my public template after publishing?**  
A: You can edit the template name when you **Update Public Template**, but it must remain unique among all public templates.

**Q: What if my description is too short?**  
A: The system enforces a **minimum 50-character** description. Adjust your description accordingly.

**Q: Do other users see changes I make to my template logic?**  
A: Yes, if you **Update Public Template**, future copies of that template will include your new logic. However, users who already copied an older version won’t be automatically updated.

---

## Best Practices

- **Keep It Focused**  
  - Include only the blocks and UI elements essential to your template’s functionality.  
- **Document Clearly**  
  - The 50-character minimum is a guideline, but more detail helps others understand your template’s purpose.  
- **Test Before Publishing**  
  - Ensure the Panel/Canvas and logic workspace function properly to avoid user confusion.

---

By following these steps and guidelines, you can effectively share your UI/logic designs as **Public Templates** and help others build on your work. Happy templating!
