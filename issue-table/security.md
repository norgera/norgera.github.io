---
layout: issuetable
title: Issue Table Security Policy
description: Security policy and vulnerability reporting for Issue Table for Jira Cloud.
permalink: /issue-table/security/
page_kind: doc
---

# Issue Table Security Policy

<p class="ist-effective">Effective December 18, 2026</p>

## Reporting a vulnerability

- **Where:** email [nathan.orgera@gmail.com](mailto:nathan.orgera@gmail.com?subject=Issue%20Table%20security%20report) with "Security" in the subject and the steps to reproduce.
- **My response:**
  - I acknowledge reports within 2 business days;
  - I resolve them within the timeframes of Atlassian's [Security Bug Fix Policy](https://developer.atlassian.com/platform/marketplace/security-bugfix-policy/);
  - I notify affected customers and Atlassian of any security incident.
- **Please don't** test against Atlassian sites you don't own.

## How the App is built

- **Hosting:** the App runs entirely on Atlassian Forge, with no external servers, egress or remote backends.
- **Permissions:** every Jira read and write runs as the signed-in user, so the App can never do more than that user could in Jira. Saving project settings also requires project admin or Jira admin permission, and saving the site-wide default requires Jira admin permission.
- **Storage:** only display settings (per project, and an optional site-wide default), in Forge hosted storage, which Atlassian encrypts at rest and supports with data residency.
- **Credentials and secrets:** the App collects and stores no credentials, tokens or secrets.
- **Logging:** the App does not log end-user data.
- **Dependencies:** scanned before each release. Production dependencies have no known vulnerabilities at release.
