Creating a report in REDCap involves using its **Reporting Tool** to design and customize reports based on your project data. Here are the steps:

### Steps to Create a Report in REDCap
1. **Navigate to the Reports Section:**
   - Log in to your REDCap project.
   - Click on the **"Reports & Stats"** link in the left-hand menu.

2. **Create a New Report:**
   - Click the **"Create New Report"** button at the top of the page.

3. **Define the Report Name:**
   - Enter a descriptive name for the report in the **"Report Title"** field. For projects with multiple users or sites tag the report with your user or site name.

4. **Select Fields to Include in the Report:**
   - Choose the fields (variables) you want to include in the report. 
   - You can:
     - Select fields individually.
     - Use the **"Select all fields"** option.
     - Group fields by form or section.

5. **Apply Filters (Optional):**
   - Add filters to include only specific data in the report. For example:
     - Show data for specific records or participants.
     - Filter based on field values (e.g., include only records where "Age > 18").
   - Use the **"Add Filter"** option and specify the conditions.

6. **Set Display Options:**
   - Choose how to display the report:
     - **Order Fields:** Drag and drop fields to reorder them.
     - **Sort Records:** Define sorting criteria (e.g., sort by "Record ID" or "Date").
     - **Limit Rows Per Page:** Specify the number of rows to display per page in the report.

7. **Save and Test the Report:**
   - Click **"Save Report"** to save your settings.
   - View the report to ensure it meets your requirements.

8. **Access and Share the Report:**
   - Access the report anytime from the "Reports & Stats" page.
   - Share the report results with team members by exporting the data (e.g., CSV, Excel, PDF).

### Combining Rows for Projects with Multiple Events

For projects with multiple events or repeated instances you can used extended reports to collapse the events and instances into a single row using the Row-Per-Record Reshaping option.

If your project has longitudinal/multiple events or repeated instances and you do not see the "Row-Per-Record Reshaping" as the last step in the report builder you can request it be added to your project.

**Setting up Row-Per-Record Reshaping**

* For multiple events change the "Events" option from "default (row per event)" to "Columns ordered by event then field" to list each event in order (field_1.timepoint1, field_2.timepoint1, field_3.timepoint1, etc.) or "Columns ordered by field then event" to list each field sequentially (field_1.timepoint1, field_1.timepoint2, field_1.timepoint3, etc.)

* For repeat instances changes the "Instances" option from "default (row per instance)" to "Column per instance"

### Good Practices
- **Naming Reports:** Use descriptive names for your reports and make sure to tag them with your username (or for multi-site projects use your site name). E.g. "GAD-7 Export (pennkey)" or "GWAS Samples (penn-chop)". This helps reduce confusion and organize reports in projects with multiple users.
- **Editing Reports:** Do not edit other user's reports. If someone has created a report you would like to modify you can copy the report and create your own. This is important because some reports are used in automated processes and editing a report may break the process (or worse, result in data loss).

### Additional Notes
- **Permissions:** For most projects, all users have the ability to create and modify reports. There are some exceptions and in those cases please discuss with your project or site lead if you need a report.
- **Reports Are Dynamic:** Reports update automatically when project data changes.
