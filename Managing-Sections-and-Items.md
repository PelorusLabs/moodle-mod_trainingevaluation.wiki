The Training Evaluation activity uses a flexible multi-level structure to organize evaluation forms:
  * **Sections**: Major groupings that organize the evaluation (e.g., "Professional Skills", "Technical Competencies")
  * **Subsections**: Sections can be nested within other sections to any depth, allowing for highly structured evaluations
  * **Items**: Individual questions, fields, or upload areas within each section that evaluators complete

This guide explains how to create and manage sections, subsections, and items in your Training Evaluation activity.

### Prerequisites

To manage sections and items, you need:
  * The capability 'mod/trainingevaluation:manage' (typically assigned to teachers and managers)
  * An existing Training Evaluation activity in your course

## Part 1: Managing Sections and Subsections

### Accessing Section Management

1. Navigate to your Training Evaluation activity in your course
2. Click on the "Edit sections" link or button
3. You will see the sections & item edit page

### Understanding Section Hierarchy

Sections can be nested within other sections to create a hierarchical structure. There is no limit to how deep you can nest subsections. This allows you to create very detailed and organized evaluation forms.

**Example Structure:**

1. Clinical Skills
1.1. Patient Assessment
1.1.1. History Taking
1.1.2. Physical Examination
1.2. Diagnostic Procedures
1.2.1. Laboratory Tests
1.2.2. Imaging Interpretation
2. Professional Behavior
2.1. Communication
2.2. Teamwork

### Adding a Top-Level Section

1. On the sections management page, click the "Add section" button
2. A modal dialog will appear with the following field:
   * **Name**: Enter a descriptive name for your section (e.g., "Professional Skills", "Safety Competencies", "Technical Knowledge")
3. Click "Save" to create the section
4. The new section will appear in the list and is ready to have items or subsections added to it
5. You can add items to the section, or even add subsections as described below

### Adding a Subsection

1. Locate the parent section under which you want to create a subsection
2. Click the "Add subsection" button next to that section
3. A modal dialog will appear with the following field:
   * **Name**: Enter a descriptive name for your subsection (e.g., "Communication Skills", "Safety Protocols")
4. Click "Save" to create the subsection
5. The new subsection will appear indented under its parent section
6. You can add items to the subsection, or add even deeper subsections within it

### Creating Multi-Level Hierarchies

You can nest subsections as deeply as needed:

1. Add a top-level section (e.g., "Clinical Competencies")
2. Add a subsection to it (e.g., "Patient Care")
3. Add a subsection to that subsection (e.g., "Medication Administration")
4. Continue nesting as needed for your evaluation structure

**Tips for Deep Nesting:**
  * Use meaningful, distinct names at each level
  * Consider whether deep nesting is truly necessary - sometimes simpler is better
  * Keep in mind that very deep hierarchies will be harder for evaluators to navigate
  * Test the evaluation form to ensure the hierarchy makes sense in practice

### Editing an Existing Section or Subsection

1. Locate the section or subsection you want to edit in the hierarchical list
2. Click the "Edit" button (pencil icon) next to the section
3. A modal dialog will open showing the current section name
4. Modify the **Name** field as needed
5. Click "Save" to apply your changes
6. The section will be updated immediately
7. Note: Editing a section does not change its position in the hierarchy or affect its subsections

### Moving Sections in the Hierarchy

**Reordering at the Same Level:**
Use the arrow buttons to move a section up or down among its sibling sections. The new order is saved automatically

**Moving to a Different Parent (Changing Hierarchy):**
The plugin does not support changing a sections parent, you will need to delete the section and recreate it under the desired parent section.

### Deleting a Section/Subsection

**Warning**: Deleting a section will also delete:
  * All subsections within that section (at any depth)
  * All items within the section and its subsections
  * All evaluation responses associated with those items
  * This action cannot be undone

1. Locate the section you want to delete
2. Click the "Delete" button (trash icon) next to the section
3. A confirmation dialog will appear asking you to confirm the deletion
4. Review the warning message carefully - remember that all nested content will be deleted
5. If you're sure, click "Delete" to permanently remove the section and all its contents
6. If you change your mind, click "Cancel"

## Part 2: Managing Items

Items will always appear above any subsections within a section.

### Understanding Item Types

The activity supports four types of items:

**Text Input**
  * Single-line or multi-line text entry
  * Ideal for open-ended responses, comments, or narrative descriptions

**Date Picker**
  * Calendar-based date selection
  * Perfect for recording dates of observations, milestones, or events
  * Ensures consistent date formatting

**Select Menu**
  * Predefined list of options for evaluators to choose from
  * Excellent for standardized ratings, competency levels, or categorical responses
  * Can be configured with custom options

**File Upload**
  * Allows evaluators to attach files (documents, images, certificates, etc.)
  * Useful for evidence collection or supporting documentation
  * File size and type restrictions can be configured

### Adding a New Item

1. On the edit sections page, click the "Add item" button on the section you want the item to be under.
2. A modal dialog will appear with the following fields:

**Basic Information (All Item Types):**
   * **Name**: Enter a clear label or question (e.g., "Demonstrates professional communication")
   * **Description**: Add detailed instructions, criteria, or context for this item (optional but recommended)
   * **Type**: Select the item type from the dropdown (Text Input, Date Picker, Select Menu, or File Upload)
   * **Required**: Check this box if the field must be completed before finalizing the evaluation

3. Depending on the item type selected, additional configuration options will appear
4. Click "Save" to add the item to the section
5. The new item will appear on the page

### Editing an Existing Item

1. Locate the item you want to edit
2. Click the "Edit" button (pencil icon) next to the item
3. A modal dialog will open showing the current item details
4. Modify any of the fields:
   * **Name**: Change the question or label
   * **Description**: Update the instructions or context
   * **Required**: Toggle whether the field is mandatory for completion
   * **Type-specific options**: Update multiline setting, menu options, etc.
5. Click "Save" to apply your changes
6. The item will be updated immediately

**Important notes about editing:**
  * Removing or changing options may affect existing responses

### Reordering Items

The order of items determines how they appear within the section during evaluation.

Use the arrow buttons on on the right of the item to move the item up and down among it's item siblings.

### Deleting an Item

**Warning**: Deleting an item will remove it from all evaluations and delete any responses already recorded for this item. This action cannot be undone.

1. Locate the item you want to delete
2. Click the "Delete" button (trash icon) next to the item
3. A confirmation dialog will appear
4. Review the warning message carefully
5. Click "Delete" to permanently remove the item, or "Cancel" to keep it