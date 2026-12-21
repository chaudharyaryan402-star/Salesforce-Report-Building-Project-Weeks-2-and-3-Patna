Salesforce Report Building Project
A Salesforce CRM reporting project focused on customer information, service plans, support-ticket operations, and management reporting. The project uses sample CSV data and a set of operational and analytical reports to demonstrate data preparation, report configuration, grouping, filtering, summaries, and report validation.
Important: The CSV files in this repository contain fictional sample data for learning and demonstration. Confirm the actual Salesforce object names, field API names, picklist values, relationships, and report configuration in your own org. Do not upload customer-identifying or confidential production data.

Project Objectives
- Organise customer, service-plan, and support-ticket data in Salesforce.
- Import related records in a controlled sequence.
- Build reports that answer practical business questions.
- Use filters, groupings, summary totals, matrix reports, custom report types, bucket columns, and row-level formulas where appropriate.
- Validate report results against the agreed business rules and representative user tasks.
- Document implementation, testing, limitations, and handover steps.
Reports in Scope
#	Report	Business purpose
1	Open Tickets by Priority	Show unresolved ticket volume by priority.
2	Ticket Workload by Owner and Month	Compare ticket volume by owner and calendar month.
3	Past-Due Open Tickets	Identify unresolved tickets whose due date has passed.
4	Average Resolution Time by Category	Compare average resolution hours for eligible closed tickets.
5	MRR by Plan Category	Summarise monthly recurring plan fees by category.
6	New Customers by State	Analyse new customer counts by state for a selected period.
7	Renewals Next 30 Days	Identify eligible plans with renewal dates in the next 30 days.
The exact filters and groupings should be confirmed in Salesforce and documented in the report descriptions. In particular, agree which plan statuses are included in MRR and whether the renewal window includes the run date and the 30th day.
Repository Structure
Salesforce-Report-Building-Project/
├── Data/
│   ├── Customers.csv
│   ├── Service_Plans.csv
│   └── Support_Tickets.csv
├── Documentation/
│   ├── Salesforce_Report_Building_Project.docx
│   └── Salesforce_Report_Building_UAT_Plan_and_Report.docx
├── Screenshots/
│   ├── Report_01_Open_Tickets.png
│   ├── Report_02_Matrix.png
│   └── UAT_Screenshots/
└── README.md
If your repository uses different folder or screenshot names, update this section to match the files actually committed.
Sample Dataset
File	Records (excluding header)	Description
Customers.csv	30	Customer code, name, date joined, city, state, and segment.
Service_Plans.csv	40	Plan code, customer reference, category, monthly fee, status, and renewal date.
Support_Tickets.csv	60	Ticket number, customer and plan references, subject, category, priority, status, owner, dates, resolution hours, and description.
Total sample records: 130.
Key relationships
- Customer Code links Service_Plans.csv and Support_Tickets.csv to Customers.csv.
- Plan Code links Support_Tickets.csv to Service_Plans.csv where a service-plan lookup exists in the Salesforce data model.
- Customer Code, Plan Code, and Ticket Number should be unique identifiers in their respective objects.
Suggested Salesforce field setup
CSV field	Suggested Salesforce type / setup
Customer Code	Text, Unique, External ID
Customer Name	Name / Text
Customer Since	Date
City, State	Text or controlled picklists
Segment	Picklist
Plan Code	Text, Unique, External ID
Plan Category	Picklist
Monthly Fee	Currency
Plan Status	Picklist
Renewal Date	Date
Ticket Number	Text, Unique, External ID
Subject, Description	Text / Long Text Area
Category, Priority, Status	Picklists
Created Date, Due Date, Closed Date	Date or Date/Time according to the org design
Resolution Hours	Number
Field API names in your Salesforce org may differ from the CSV display labels. Confirm them in Setup → Object Manager → [Object] → Fields & Relationships before mapping.
Import Instructions
Import parent records before child records:
1. Customers.csv — import customers first.
2. Service_Plans.csv — import plans and match Customer Code to the customer lookup.
3. Support_Tickets.csv — import tickets and match Customer Code and, if configured, Plan Code to their related records.
Lookup mapping warning
The reference codes in the CSV are not Salesforce record IDs. To populate Salesforce lookup fields:
- Configure unique External ID fields such as Customer Code and Plan Code, then use relationship / External ID mapping in Data Loader; or
- Import the parent records first, export their Salesforce IDs, and use those IDs in the child lookup columns.
Do not map a text customer code directly to a Salesforce lookup field unless the import tool is configured to resolve that relationship.
Before importing
- Check that the target objects and fields exist.
- Confirm that the Salesforce picklist values match the CSV values exactly, or update one side to match.
- Confirm date and currency field types.
- Pilot the import with two or three records.
- Review the import success and error files before proceeding with the full dataset.
- The sample Owner column contains names. A Salesforce Owner lookup normally requires a valid User ID or Queue ID. For a training project, map it to a text field such as Assigned Owner, or replace names with valid Salesforce IDs.
Reporting Design Notes
Open Tickets by Priority
- Use the ticket report type.
- Exclude Closed tickets using the agreed unresolved-status filter.
- Group by Priority and summarise ticket count.
Ticket Workload by Owner and Month
- Use a matrix format.
- Group rows by Owner and columns by Created Date calendar month.
- Summarise record count.
Past-Due Open Tickets
- Exclude Closed tickets.
- Filter Due Date to before the agreed as-of date (normally the report run date).
- Check that future-due tickets are not included.
Average Resolution Time by Category
- Include eligible closed tickets only.
- Group by Category.
- Summarise Resolution Hours using Average.
- Confirm how blank resolution values are handled.
MRR by Plan Category
- Group by Plan Category.
- Sum Monthly Fee.
- Agree the plan-status rule before publishing (for example, Active plans only).
- Explicitly decide how zero-fee plans and suspended or cancelled plans are treated.
New Customers by State
- Filter Customer Since to the selected reporting period.
- Group by State.
- Summarise customer record count.
Renewals Next 30 Days
- Filter Renewal Date using the report run date and the agreed 30-day boundary.
- Apply the agreed plan-status rule.
- Test past dates, dates inside the window, the exact boundary date, dates outside the window, and blank dates.
Advanced Salesforce Reporting Features
The project may use the following features where they are implemented in the org:
- Custom Report Types: use when standard report types do not expose the required object relationships. Choose “with” or “with or without” related records based on the reporting requirement.
- Bucket Columns: group raw values into understandable business categories without creating a new field.
- Row-Level Formulas: calculate a value per report row. Use the field names exposed by the selected report type and test formula syntax against the actual field API names.
- Summary Reports: group records and display subtotals.
- Matrix Reports: group data by both rows and columns, such as Owner by Month.
Do not describe a feature as completed unless it has been configured and verified in Salesforce.
Validation and User Acceptance Testing
Recommended validation sequence:
1. Confirm object fields, relationships, picklists, and folder access.
2. Validate imported record counts and sample relationships.
3. Open each report and check its filters, columns, groupings, totals, and date logic.
4. Compare selected report rows with their source Salesforce records.
5. Run UAT with at least three representative testers.
6. Ask each tester to complete the business scenarios independently.
7. Record observations and classify feedback as a defect, usability problem, missed requirement, or new request.
8. Triage defects by severity, fix required issues, and retest with a tester.
9. Make a Go / No-Go recommendation against the documented exit criteria.
The UAT report is stored in Documentation/Salesforce_Report_Building_UAT_Plan_and_Report.docx. Complete it with real tester names, dates, observations, screenshots, feedback, retest results, and approvals. Do not invent testing evidence or claim a Go decision before the exit criteria are met.
Screenshots and Evidence
Place genuine screenshots from your Salesforce org in Screenshots/. Suggested evidence:
- Each of the seven final report outputs.
- Report filters and groupings where practical.
- Custom report type setup, bucket column, and row-level formula if used.
- Import success / error summary with sensitive values hidden.
- UAT sessions and retest evidence, where permitted.
Avoid committing passwords, access tokens, .env files, private customer data, or confidential org details.
Tools and Skills Demonstrated
- Salesforce CRM report builder.
- Data preparation and CSV import planning.
- Field mapping and parent-child relationship design.
- Report filters, row and column groupings, summaries, and matrix reports.
- Custom report types, bucket columns, and row-level formulas (where implemented).
- Data quality checks, UAT scenario design, defect classification, and retesting.
- Git and GitHub version control.
Git Commands
Run these commands from the repository root in the VS Code terminal. Adjust the branch or remote name if your repository uses different values.
# Check repository state
git status

# Stage project files
git add Data/Customers.csv Data/Service_Plans.csv Data/Support_Tickets.csv
git add Documentation/Salesforce_Report_Building_Project.docx

# Stage the README and any updated evidence
git add README.md
git add Screenshots/

# Create a commit
git commit -m "Add Salesforce report building project documentation and data"

# Push the current branch to GitHub
git push -u origin HEAD
If git status reports a clean working tree, there may be no new changes to commit. If GitHub rejects the push because the remote contains newer commits, fetch/pull and resolve the differences before pushing again.
Project Status
Update this section honestly before submission:
- [ ] CSV files reviewed and imported successfully.
- [ ] Lookup relationships verified.
- [ ] Seven reports configured and validated.
- [ ] Advanced reporting features documented only where actually implemented.
- [ ] Screenshots added.
- [ ] UAT completed with at least three real testers.
- [ ] Defects triaged and required fixes retested.
- [ ] Final Go / No-Go recommendation completed.
- [ ] Word documentation reviewed and committed.
Author
Name: Aryan Chaudhary
Course / Internship: Salesforce Project Coordination Internship in Patna
GitHub Repository: 