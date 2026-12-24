# Acacia Hospital changes (9 Dec 2026)

- Dashboard rebuilt in the same format as the CRM dashboard: greeting with your first name, 7D / 30D / 90D / 12M / Custom range, Appointments and lime New patient buttons, lime Collected card (full amounts), Outstanding bills, Beds occupied and Patient visits cards, Patient activity chart (this period vs previous), dark Activity by department panel, Waiting in OPD, Low-stock drugs, Pending lab tests, Insurance claims and Quick actions.
- Replaces the old home page (module count cards). Every module is still in the left menu.
- Landing page: this app uses its own landing.html, so there was no dead Vercel landing to remove.
- Files changed: app.js only.

## Dashboard period filter
- The period pills on the dashboard are now a dropdown: This financial year, Last financial year, Year to date, This month, Last month, This quarter, Last quarter, Last 30 days, Last 90 days, Last 12 months, This week, Today, All time, Custom range. From/To dates beside it show the selected range; editing them switches to Custom range.
- Financial year starts in October (set window.ACX_FISCAL_START_MONTH to 1-12 to change it); quarters follow the financial year. The default view is unchanged.
- File changed: app.js.

## Font list
- Settings > Appearance > Font now shows the requested list, grouped by first letter.
- A saved font that is no longer in the list goes back to the site default.
- File changed: acacia-appearance.js.
