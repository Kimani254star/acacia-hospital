# Acacia Hospital changes (7 Dec 2026)

- New Dashboard in the same format as the Acacia Inventory / CRM / Mail / Meet dashboard: greeting, 7D / 30D / 90D / 12M / Custom range, Export (billing CSV) and Register patient buttons, lime Collected card, OPD visits, Beds occupied and Low stock drugs cards, Patient activity chart (OPD visits, admissions and appointments, this period vs previous), dark Bed occupancy panel, Waiting in OPD, Pending lab & imaging, Low stock drugs, Hospital overview and Quick actions. The module record counts stay underneath as "All modules". Light and dark mode both work.
- Files changed: acacia-dashboard.js (new), app.js (Dashboard page; every record now also saves the date it was added after its last field, which lets Billing be charted by date; the tables and search ignore it), index.html (loads Font Awesome and acacia-dashboard.js).
- Bills added before this update have no saved date, so they count in "outstanding" but not in "Collected" for a period. Edit and save a bill to date it.
- All other pages are untouched.
