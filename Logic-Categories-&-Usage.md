# Logic Categories & Workspaces in eMachine Labs

In emachineLabs, the **Logic** section provides a visual workspace where you can build and organize your application’s functionality by dragging and dropping predefined **blocks**. These blocks are grouped into **categories** and **subcategories**, helping you quickly find the logic elements you need—such as API calls, database actions, loops, or custom transformations—without having to write any code.  

Below is an overview of how logic is organized, how to manage different workspaces, and how to effectively use the workspace’s tools for searching, error management, and navigation.

---

## Logic Categories & Subcategories

1. **Events**  
   - Blocks related to user actions, timing triggers, or system events that can start a workflow.

2. **Camera, UI Elements, Calendar, Database**  
   - Each category groups blocks specific to certain features (e.g., **Camera** for taking pictures, **UI Elements** for manipulating on-screen widgets, **Calendar** for scheduling, **Database** for CRUD operations).

3. **API**  
   - Houses blocks for REST calls, JSON transformations, and external service integrations.  
   - You can also drag APIs directly from the **API Execution** tab (on the right) into the workspace to create new API call blocks.

4. **Table, Enterprise, Dictionary, Bluetooth, Math, Text, Logic, Loops, Lists, Color, Variables**  
   - Each one focuses on a domain: **Table** blocks handle tabular data, **Math** blocks handle numeric computations, **Dictionary** offers key-value manipulations, etc.

5. **System Vars, Code Blocks, Custom Blocks, Shared Blocks, Org Blocks, Public Blocks**  
   - Advanced categories for specialized or organizational needs. For instance, **Custom Blocks** might store user-defined logic or functions.

Each category typically has **subcategories** or multiple blocks, each offering a specific action (e.g., “Execute API,” “Update Table content,” “Send Email,” “Transform JSON,” etc.).

---

## Drag-and-Drop Blocks

1. **Selecting a Block**  
   - From the left-hand panel under **Logic**, choose a category (e.g., **API**, **Table**, **Loops**).  
   - Click on a desired block (e.g., “Execute API,” “Apply filter,” “For each item in list”).

2. **Dragging to Workspace**  
   - Drag the block into the main logic canvas.  
   - Release the mouse where you want it to appear.

3. **Snapping Blocks Together**  
   - Blocks often have **notches** or **puzzle-like** connectors on top or bottom.  
   - Align a block’s connector with another block’s notch, and watch them “snap” together if they’re compatible.

4. **Context Menu**  
   - Right-click any block to open its **context menu**.  
   - Options may include **Help**, **Delete**, **Duplicate**, or advanced block information.

---

## Searching for Blocks

- **Search Bar**  
  - At the top of the Logic workspace, there is a **search bar** where you can type a keyword (like “dictionary,” “API,” or “transform”).  
  - Results appear for matching blocks, making it faster to locate what you need instead of manually browsing all categories.

---

## Workspaces Overview

### 1. Multiple Workspaces

- **BaseLogic** (Default)  
  - The **first** workspace is always **BaseLogic**, acting like a main file in traditional coding.  
- **Additional Workspaces**  
  - You can add, rename, or delete additional workspaces—similar to multiple files or libraries in code.  
  - For instance, you might have “01D,” “02D,” or “t1” as other workspaces for specific features, tests, or modules.

### 2. Switching Between Workspaces

- **Top Bar Dropdown**  
  - Near the top of the logic screen, a dropdown lists all available workspaces.  
  - Selecting a workspace instantly switches your logic canvas to that set of blocks.

### 3. Saving & Managing Workspaces

- **Save**  
  - Click the **Save** button (top-right) to preserve changes in the currently active workspace.  
- **Add / Edit / Delete**  
  - You can create or remove entire workspaces if they’re no longer needed, keeping your logic neatly organized.

---

## Error & Warning Management

- **Error/Warning Indicators**  
  - At the bottom left corner of the workspace, you’ll see icons showing the number of errors and warnings (e.g., “3” errors, “0” warnings).  
- **Click to Jump**  
  - If you click on the error or warning, it navigates you to the **exact block** with the issue.  
  - Typical issues might be incorrectly typed fields, missing mandatory connections, or incompatible blocks.
- **Real-Time Feedback**  
  - As you snap blocks together, the system may highlight errors if they’re not properly connected or if a parameter is invalid.

---

## Navigating & Manipulating the Workspace

1. **Zoom & Center**  
   - Use **mouse wheel** or **trackpad** gestures to **zoom in** and **out**.  
   - Right-click or drag the workspace to **pan** around.  
   - Some setups have **+/-** icons in the lower right corner for precise zoom control.  
   - A **center** or **home** button may exist to snap the view back to your blocks.

2. **Deleting Blocks**  
   - Right-click a block and select **Delete** from the context menu.  
   - Or drag the block into a **trash** icon (usually at the bottom right) to remove it.

3. **Bottom Right Menu**  
   - This might include **zoom** controls, a **delete** bin, or other **options** to quickly center the screen or manage your current view.

---

## Using the Right Navigation (Hierarchy & API Execution)

1. **Hierarchy Tab**  
   - Shows a tree-like breakdown of the blocks in your current workspace or screen (e.g., “ScheduleTaskBlock,” “Button(Button-0) → Click”).  
   - Clicking an item highlights the corresponding block on the canvas, making it easy to manage complex logic.

2. **API Execution Tab**  
   - Lists your defined APIs or available endpoints (like “PDFJSON,” “invokeAPI,” “InvokeAPI-Image”).  
   - Drag an API from this list onto the workspace to automatically generate an **API** block, speeding up integration.

---

## Putting It All Together

1. **Choose Your Workspace**  
   - Start with **BaseLogic** or create a new workspace for specialized logic.

2. **Search & Drag Blocks**  
   - Use the categories or the search bar to find needed blocks (e.g., loops, conditions, table updates, API calls).

3. **Snap & Configure**  
   - Snap blocks together, fill in parameters (like URL, table name), and set triggers or conditions.

4. **Check Errors**  
   - Keep an eye on the bottom left error count. If any, click to jump directly to the problematic block.

5. **Save**  
   - Once satisfied, **Save** your workspace.  
   - Switch to another workspace or preview your app’s function in the viewer.

---

## Conclusion

With **Logic Categories** and **multiple workspaces**, eMachine Labs offers a **flexible** and **organized** environment to build complex app flows. Searching for blocks is quick, errors are easy to locate, and you can seamlessly integrate APIs or data manipulations via a simple drag-and-drop process. Whether you’re prototyping a new feature in a fresh workspace or refining your BaseLogic’s core flows, the platform’s no-code approach ensures you can iterate rapidly and maintain clarity in all your logic.
