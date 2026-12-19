---
layout: issuetable
title: Issue Table Support
description: Get help with Issue Table for Jira Cloud, including setup steps and answers to common questions.
permalink: /issue-table/support/
page_kind: doc
---

# Issue Table Support

## Contact

- **Email:** [nathan.orgera@gmail.com](mailto:nathan.orgera@gmail.com?subject=Issue%20Table%20support). I reply within 1 business day (Monday to Friday, Eastern Time).
- **Security issues:** see the [security policy](/issue-table/security/).
- **Supported versions:** I support the current version of Issue Table on the Atlassian Marketplace.

## Getting started

1. **Install:** install Issue Table from the Atlassian Marketplace. You need to be a Jira admin.
2. **Show the panel:** open any work item and select the **Issue Table** button under the summary to add the panel. To show it on every work item, a Jira admin can choose *Show for all work items* from the panel's ••• menu.
3. **Set a site default (optional):** a Jira admin can go to **Manage apps → Issue Table → Configure** to choose the tables and columns every project starts with.
4. **Configure a project (optional):** go to **Project settings → Issue Table** and choose:
   - which tables appear: children (optionally with their sub-tasks), linked work items, and up to 5 query tables;
   - one table per link type, or one combined table with a Relation column;
   - which link types to include, and which work types each table shows on;
   - the columns: any system or custom field, up to 12;
   - whether to show progress and totals;
   - the default sort and the rows per page.

   You can also copy another project's settings, or go back to the site default. To add a query table, pick a starting point such as **Similar work items**, **Siblings** or **Open in the same release**, then adjust the query.
5. **Add it to a dashboard (optional):** on a classic dashboard, choose **Add gadget → Issue Table**; on the new Jira dashboards, choose **Add widget → Issue Table**. Then pick a JQL query, columns and totals. When your site moves a classic dashboard to the new dashboards, Issue Table gadgets become widgets with the same settings. Everyone who views the dashboard sees only what they can browse, and can edit in place.

## FAQ

### Why can't I edit a row?

Issue Table uses your own Jira permissions. If you can't edit, transition or assign that work item in Jira, its cells are read-only in the table too. Rows from other projects follow that project's permissions.

### Why does the panel say it's read-only?

The subscription isn't active. Viewing still works, but editing, creating and changing settings pause until a Jira admin renews the subscription in *Manage apps*.

### Some linked work items are missing.

The table shows only the work items you're allowed to browse, up to 1,000 related work items.

### How do query tables work?

A query table runs a JQL query as the person viewing the work item, and never lists the work item itself. Placeholders fill in values from the work item: `{key}`, `{project}`, `{parent}`, or any field with `{field:ID}`, for example `labels in {field:labels}`, or the main words of a field with `{words:ID}`, for example `text ~ {words:summary}`. If a field a query uses is empty on a work item, or the query uses `{parent}` on work without a parent, that table is empty there. **Check query** on the settings page tries the query on a real work item. Saved filters work too: `filter = 10001`.

### How do I update several work items at once?

Tick the rows, then choose **Change status**, **Assign**, **Change priority**, **Edit field** or **Remove link** above the table. **Edit field** sets or clears any editable column, or adds labels without removing existing ones. Up to 50 rows at a time; anything you can't change is skipped and listed.

### How do I get a table into a spreadsheet?

Choose **Copy as CSV** next to the table's title, copy the text and paste it into your spreadsheet. It copies the rows as filtered and shown.

### Why is a due date red?

It's past, and the work item isn't done. The totals line also counts overdue work items. This is the first highlight rule in every table, so you can recolour it, restyle it or remove it.

### How do I colour rows or add tags?

Open the project's Issue Table settings, then a table's **Highlights** tab. Add a rule from a starting point such as **Assigned to me**, **Unassigned**, **Due in the next 7 days** or **Not updated for 14 days**, or start from scratch. Each rule says when it applies (any field, even one that isn't a column) and how to show it: a coloured lozenge, background, text, bold, faded or struck-through text, on that column or the whole row, or a tag next to the key. Higher rules win; a table can have up to 10.

### How do I change how a table looks?

Use a table's **Look** tab to rename column headers and set widths; to show status as plain text, people without pictures, or dates as "In 3 days"; to cut long text to a few lines; to add a donut or bar chart; and to show or hide the count, Copy as CSV, View in search, quick add, the progress bar and totals. Under **General**, you can reorder tables, hide the filter bar, hide finished work when the panel opens, and choose semicolons or tabs for CSV. Dashboard gadgets have the same Look and Highlights tabs.

### How do I group rows?

Use **Group by** above a table to group its rows by status, priority, work type, a person, a list field, the relationship (in the linked work items table) or the parent. Each group shows its count and how much is done, and you can hide or show it. Your choice, and your Hide done setting, is remembered for you on every work item. Admins can set a default grouping, start groups collapsed, or hide the picker on the **Look** tab in the project's Issue Table settings. Work with several labels or people appears in each of their groups.

To see a roll-up, such as progress per fix version or sprint, set **When rows are grouped, show** on the Look tab to a summary of the groups. The summary lists each group's work items, how many are done, a progress bar and the totals of number and time columns, either above the rows or on its own. It works on dashboard gadgets too, so a dashboard can show a release roll-up.

### How do I reorder rows?

In the project's Issue Table settings, set a table's **Default sort** to **Jira rank (drag to reorder)**. The table then follows the same order as Jira boards and backlogs, and people who can schedule work can drag rows to move them. The new order is saved in Jira, so boards and backlogs change too. You can also drag within a group, and on dashboard gadgets set to the same sort. With the keyboard, focus a row, press Space, move it with the arrow keys and press Space again. Ranking needs Jira Software.

### How do I spot stuck work?

Add the **Days in status** column: it counts the days since each work item last changed status (or since it was created, if it never has). **Age (days)** counts from creation, and **Child progress** shows how many of each row's own children are done. Totals show the average days rather than adding them up, and highlight rules work on all three, so you can, for example, colour anything over 14 days in status red.

### What do the quick filters do?

The buttons after **Show only** narrow every table at once: **Assigned to me**, **Unassigned**, **Not started**, **Overdue**, **Due in 7 days** (not done, due today or within a week) and **Blocked** (has an unresolved "is blocked by" link). Choosing several shows work items that match all of them, together with the text filter and Hide done. Your choice is remembered for you. A project admin can hide them in the General settings.

To see what is blocking each row, add the **Blocked by** column. It lists the unresolved work items linked with "is blocked by".

### Can I hide columns just for myself?

Yes. Use **Columns** above a table to untick the ones you don't need. The choice is saved with your Jira account for that table and doesn't change what anyone else sees. A project admin can remove the button with **Let people hide columns for themselves** on the Look tab.

### How do I move work into a sprint?

Add the **Sprint** column to a table. It shows each work item's current sprint, with earlier sprints in the tooltip. Select the cell to pick an open or future sprint, or type to search for one; clear it to take the work item out of its sprint. To move several at once, select their rows, choose **Edit field** and pick **Sprint**. Sub-tasks always follow their parent's sprint in Jira, so they can't be moved on their own and are skipped in bulk changes. You need permission to schedule work, the same as on a board.

### How do I see sub-tasks under their parent?

When a table lists a work item and its parent together, such as the child table with **include sub-tasks** on, a query table or a dashboard gadget, each child appears indented under its parent. Use the arrow next to a parent to hide or show everything below it. While rows are nested, the order comes from the table's default sort and dragging is off; select **Nested** above the table to switch to a flat list where you can sort by any column and drag again. A project admin can turn nesting off for a table on the Look tab.

### Changing a status asks me for more fields.

Some workflow steps need information, such as a Resolution when closing work. Issue Table shows the same fields Jira would ask for, plus an optional comment, and checks required ones before saving. If a step needs a field Issue Table can't fill in, it offers a link to finish in Jira. Which steps you see, and who may close work, is set by your Jira admin in the workflow.

### How do I reopen work?

Finished work shows a **Reopen** button next to its status. Select several rows to reopen them together. You can give a reason, which is added as a comment. Issue Table uses your workflow's own reopen step, or moves the work back to its first status. Add the **Times reopened** column to see how often work came back, or highlight it with a rule. Admins can hide the button in a table's **Look** tab.

### A custom field column is empty.

Check that the field is on the work items' screens and that you can see it in Jira.

### Does my data leave Atlassian?

No. Issue Table runs entirely on Atlassian and stores only display settings. See the [privacy policy](/issue-table/privacy/).

### Moving from Issue Matrix on Data Center?

| Issue Matrix | Issue Table |
|---|---|
| Sub-task and link tables | Children and linked tables |
| Filter Matrix | Query tables, including saved filters |
| Column configuration | Columns in project settings, or a site-wide default |
| Inline edit | Status, assignee, priority, summary and most custom fields |
| Bulk actions | Change status, assignee or priority; remove links |
| Sums | Progress bar and totals for number and time columns |
| Dashboard gadget | Issue Table gadget or widget with any JQL query |

Issue Table doesn't cover:

- Locations;
- hiding Jira's own panels.

## Reporting a problem

Please include:

- your site URL;
- the work item key;
- what you expected and what happened;
- a screenshot.

Never send passwords or API tokens.
