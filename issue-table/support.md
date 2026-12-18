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
3. **Configure (optional):** go to **Project settings → Issue Table** and choose:
   - which tables appear: children, linked work items, or both;
   - one table per link type, or one combined table with a Relation column;
   - which link types to include;
   - the columns: any system or custom field, up to 12;
   - the default sort and the rows per page.

## FAQ

### Why can't I edit a row?

Issue Table uses your own Jira permissions. If you can't edit, transition or assign that work item in Jira, its cells are read-only in the table too. Rows from other projects follow that project's permissions.

### Why does the panel say it's read-only?

The subscription isn't active. Viewing still works, but editing, creating and changing settings pause until a Jira admin renews the subscription in *Manage apps*.

### Some linked work items are missing.

The table shows only the work items you're allowed to browse, up to 1,000 related work items.

### A custom field column is empty.

Check that the field is on the work items' screens and that you can see it in Jira.

### Does my data leave Atlassian?

No. Issue Table runs entirely on Atlassian and stores only the per-project display settings. See the [privacy policy](/issue-table/privacy/).

### Moving from Issue Matrix on Data Center?

| Issue Matrix | Issue Table |
|---|---|
| Sub-task and link tables | Children and linked tables |
| Column configuration | Columns in project settings |
| Inline edit | Status, assignee, priority and summary |

Issue Table doesn't cover:

- Filter Matrix;
- Locations;
- hiding Jira's own panels.

## Reporting a problem

Please include:

- your site URL;
- the work item key;
- what you expected and what happened;
- a screenshot.

Never send passwords or API tokens.
