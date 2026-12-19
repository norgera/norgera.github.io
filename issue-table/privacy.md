---
layout: issuetable
title: Issue Table Privacy Policy
description: Privacy policy for Issue Table for Jira Cloud.
permalink: /issue-table/privacy/
page_kind: doc
---

# Issue Table Privacy Policy

<p class="ist-effective">Effective December 19, 2026</p>

**Provider:** Nathan Orgera ("I", "me")<br>
**Contact:** [nathan.orgera@gmail.com](mailto:nathan.orgera@gmail.com)

## 1. What this policy covers

- **Scope:** the Issue Table app for Jira Cloud ("the App"), distributed through the Atlassian Marketplace.
- **Hosting:** the App is built on Atlassian Forge and runs entirely on Atlassian's cloud infrastructure ("Runs on Atlassian").

## 2. Data I collect

**The App does not send me any data, and I do not collect, receive or store personal data through it.** I have no servers, databases or analytics of my own for the App, and the App sends no data outside Atlassian's cloud.

## 3. Data the App accesses within your Atlassian site

To show and edit tables, the App reads and updates Jira data through Atlassian's APIs. It always acts **as the person using it, with that person's own Jira permissions**. It accesses:

- the fields of work items related to the work item being viewed (its children, their sub-tasks if enabled, its linked work items, and the results of any JQL queries an admin configures), limited to the columns your admin configures;
- link types, fields, work types, workflow transitions and edit metadata;
- status history, only to count how often work was reopened, when a table shows that;
- users (names and account IDs), only while someone picks an assignee or fills in a user field;
- project names and keys, only while an admin copies settings from another project;
- the viewer's own permissions, to decide whether to show edit controls.

This data is processed in the user's browser and in Atlassian's Forge runtime while the App is in use. The App does not keep it.

## 4. Data the App stores

- **What:** display settings that an admin saves, per project and optionally as a site-wide default set by a Jira admin:
  - which tables appear, and on which work types;
  - field, link-type and work-type identifiers;
  - table titles and JQL queries;
  - sort order, page size and display options;
  - the time of the last change.
- **Where:** in Atlassian's Forge hosted storage, inside your Atlassian cloud environment. It is subject to Atlassian's data residency, encryption and retention controls.
- **Access:** I have no access to it.
- **Personal data:** none, unless an admin types it into a table title, a JQL query, a column header or a highlight rule.
- **Dashboard gadgets:** a gadget's settings (title, JQL query, columns) are saved by Jira with the dashboard, not by the App.
- **Your saved view:** when you group a table, hide columns, pick quick filters, or turn Hide done on or off, the App remembers that choice in a small Jira user property on your own account (`issue-table-view`). It holds only column identifiers and a yes/no, never work item content or names. Jira keeps it with your account; it stays after the App is uninstalled, and you or an admin can delete it through Jira's REST API.

## 5. Sharing

I do not sell, share or transfer data to any third party. Atlassian processes data as the operator of the Forge platform, under its own [privacy policy](https://www.atlassian.com/legal/privacy-policy).

## 6. Retention and deletion

- **While installed:** settings stay until an admin resets them or the App is uninstalled.
- **After uninstall:** Atlassian soft-deletes the App's storage and then destroys it under its [retention policy](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

## 7. Support requests and this website

- **Support requests:** if you email me, I use what you send, such as your name, email address, site URL and screenshots, only to answer you and to maintain the App. I don't share it, and I delete it on request.
- **This website:** the Issue Table pages use no analytics or tracking scripts. The site is hosted by GitHub Pages, which may process basic request information, such as IP addresses, under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## 8. Your rights

Through the App, I hold no personal data about you. For data in your Atlassian account, contact your site administrator or Atlassian. To see or delete anything you sent me for support, email [nathan.orgera@gmail.com](mailto:nathan.orgera@gmail.com).

## 9. Security

See the [security policy](/issue-table/security/), which also explains how to report a vulnerability.

## 10. Changes

I will post any changes on this page and update the effective date. Material changes will also be announced in the App's Marketplace release notes.
