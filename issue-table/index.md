---
layout: issuetable
title: Issue Table for Jira Cloud
description: Issue Table shows a work item's sub-tasks, linked work items and JQL results in sortable, editable tables on the Jira Cloud issue view.
permalink: /issue-table/
page_kind: landing
# Set to the listing URL once the Marketplace approves the app; until then the
# install button shows as "Coming soon".
marketplace_url:
---

<section class="ist-hero" markdown="0">
  <div class="ist-container">
    <h1>Sub-tasks and linked work items, in one table</h1>
    <p class="ist-lede">Issue Table adds a panel to the Jira Cloud issue view that lists a work item’s children, linked work items and any JQL results in tables you can sort, filter and edit.</p>
    <div class="ist-actions">
      {% include ist-install.html url=page.marketplace_url %}
      <a class="ist-button" href="{{ '/issue-table/support/#getting-started' | relative_url }}">Read the setup guide</a>
    </div>
  </div>
</section>

<figure class="ist-canvas ist-canvas--brand" markdown="0">
  <div class="ist-container">
    <div class="ist-tile"><div class="ist-shot">
      <img src="{{ '/assets/images/issue-table/panel-overview.png' | relative_url }}" width="920" height="450" alt="The Issue Table panel on a Jira epic: quick filters, a progress bar at 16% done split into done, in progress and to do, and six child work items with type icons, priorities, story points, assignees and statuses.">
    </div></div>
    <figcaption>An epic’s child work items, with quick filters, progress and story point totals</figcaption>
  </div>
</figure>

<section class="ist-feature" aria-labelledby="f-panel" markdown="0">
  <div class="ist-container ist-feature-text">
    <h2 id="f-panel">Children, links and JQL in one panel</h2>
    <div>
      <p>Child work items, every link type and up to five JQL tables, each sortable, filterable and paged. Progress bars, totals for points and time, overdue dates in red, and CSV copy.</p>
      <ul class="ist-points">
        <li>Any system or custom field as a column, up to 12 per table</li>
        <li>One table per link type, or one combined table with a Relation column</li>
        <li>Query tables that start from presets such as <em>Siblings</em> or <em>Similar work items</em>, with placeholders like <code>{key}</code></li>
        <li>Sub-tasks of children, shown under their parent</li>
      </ul>
    </div>
  </div>
</section>

<section class="ist-feature" aria-labelledby="f-edit" markdown="0">
  <div class="ist-container ist-feature-text">
    <h2 id="f-edit">Edit and bulk-update in place</h2>
    <div>
      <p>Edit status, assignee, priority, summary and custom fields inline, add children by typing a summary, and update many rows at once. Every change uses your own Jira permissions.</p>
      <ul class="ist-points">
        <li>Numbers, dates, text, selects, labels, versions, components and people, edited in the cell</li>
        <li>Select up to 50 rows to change status, assignee, priority or any field</li>
        <li>Status changes that need a resolution or comment ask for it in the table</li>
      </ul>
    </div>
  </div>
  <figure class="ist-canvas ist-canvas--yellow">
    <div class="ist-container">
      <div class="ist-tile"><div class="ist-shot">
        <img src="{{ '/assets/images/issue-table/inline-status.png' | relative_url }}" width="920" height="450" loading="lazy" alt="The status of BRW-11 open for editing, showing To Do in the box and the workflow transitions In Progress and Done below it.">
      </div></div>
      <figcaption>Changing a status from the table, using the work item’s own workflow</figcaption>
    </div>
  </figure>
</section>

<section class="ist-feature" aria-labelledby="f-config" markdown="0">
  <div class="ist-container ist-feature-text">
    <h2 id="f-config">A site default, tuned per project</h2>
    <div>
      <p>Jira admins set the default tables and columns for the site. Project admins override them, copy another project’s setup, or give each work type its own tables.</p>
      <ul class="ist-points">
        <li>Works with no setup at all: sensible default columns from install</li>
        <li>Per table: columns, link types, work types, default sort and rows per page</li>
        <li>Any JQL query on a dashboard, as an editable table with totals</li>
      </ul>
    </div>
  </div>
  <figure class="ist-canvas ist-canvas--purple">
    <div class="ist-container">
      <div class="ist-tile"><div class="ist-shot">
        <img src="{{ '/assets/images/issue-table/project-settings.png' | relative_url }}" width="920" height="450" loading="lazy" alt="The Issue Table project settings for the Child work items table: data options, table title, work types, the columns Work, Priority, Story Points, Assignee and Status, and Jira rank as the default sort.">
      </div></div>
      <figcaption>Project settings for the child work items table</figcaption>
    </div>
  </figure>
</section>

<section class="ist-migrate" aria-labelledby="f-migrate" markdown="0">
  <div class="ist-container ist-migrate-inner">
    <div>
      <h2 id="f-migrate">Moving from Issue Matrix on Data Center</h2>
      <p>Jira Data Center reaches end of life on March 28, 2029. Issue Table covers the core of what Issue Matrix users rely on, so your tables come with you to Cloud.</p>
      <p><a href="{{ '/issue-table/support/#moving-from-issue-matrix-on-data-center' | relative_url }}">See the comparison in the support guide</a></p>
    </div>
    <div class="ist-table-wrap">
      <table class="ist-table">
        <thead>
          <tr><th scope="col">In Issue Matrix</th><th scope="col">In Issue Table</th></tr>
        </thead>
        <tbody>
          <tr><td>Sub-task and link tables</td><td>Children and linked tables</td></tr>
          <tr><td>Filter Matrix</td><td>Query tables, including saved filters</td></tr>
          <tr><td>Column configuration</td><td>Columns in project settings, or a site-wide default</td></tr>
          <tr><td>Inline edit</td><td>Status, assignee, priority, summary and most custom fields</td></tr>
          <tr><td>Bulk actions</td><td>Change status, assignee or priority; remove links</td></tr>
          <tr><td>Sums</td><td>Progress bar and totals for number and time columns</td></tr>
          <tr><td>Dashboard gadget</td><td>Issue Table gadget or widget with any JQL query</td></tr>
          <tr class="ist-table-gap"><td>Locations, hiding Jira’s own panels</td><td>Not covered</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<section class="ist-trust" aria-labelledby="f-trust" markdown="0">
  <div class="ist-container ist-trust-inner">
    <h2 id="f-trust">What your Jira admins will want to know</h2>
    <dl class="ist-facts">
      <div>
        <dt>It runs on Atlassian</dt>
        <dd>Built on Atlassian Forge, with no servers of its own. No data leaves your Atlassian site.</dd>
      </div>
      <div>
        <dt>Your permissions, nothing more</dt>
        <dd>Every read and edit runs as the person viewing the work item, so the table can never do more than they could in Jira.</dd>
      </div>
      <div>
        <dt>It stores display settings only</dt>
        <dd>Per-project settings and an optional site-wide default, in Forge hosted storage. <a href="{{ '/issue-table/security/' | relative_url }}">Security policy</a> and <a href="{{ '/issue-table/privacy/' | relative_url }}">privacy policy</a>.</dd>
      </div>
    </dl>
  </div>
</section>

<section class="ist-close" aria-labelledby="f-close" markdown="0">
  <div class="ist-container ist-close-inner">
    <div>
      {% if page.marketplace_url and page.marketplace_url != '' %}
      <h2 id="f-close">Add Issue Table to your Jira site</h2>
      <p>Questions? Email <a href="mailto:contact@norgera.dev">contact@norgera.dev</a>.</p>
      {% else %}
      <h2 id="f-close">Coming soon to the Atlassian Marketplace</h2>
      <p>Questions before then? Email <a href="mailto:contact@norgera.dev">contact@norgera.dev</a>.</p>
      {% endif %}
    </div>
    <div class="ist-actions">
      {% include ist-install.html url=page.marketplace_url inverse=true %}
    </div>
  </div>
</section>
