# OCA helpdesk 20.0 — client stack

Temporary installable branch on `djchavex/helpdesk` while OCA 20.0 PRs are
unmerged. **Not for OCA merge.**

All 20 addons from OCA/helpdesk 19.0, as 20.0 ports:

`helpdesk_mgmt` (#1132), activity, crm, merge, project, rating, sale,
sale_project, sla, timesheet, timesheet_sale, fieldservice, nonconformity,
portal_priority, product, close_inactive, open_tab, partner_response, related,
type.

**Not for OCA merge** (one-module-per-PR still lives on the `20.0-mig-*` branches).

## Install on Odoo 20 Community

```
git clone -b 20.0-client https://github.com/djchavex/helpdesk.git
```

Add that directory to `addons_path`. Install `helpdesk_mgmt` first.

Verified on Odoo 20 Community (`ghcr.io/oca/oca-ci/py3.12-odoo20.0`):

- Core CE set installs: mgmt, activity, crm, merge, project, rating, sale,
  sale_project, sla, portal_priority, product, close_inactive, open_tab,
  partner_response, related, type.
- Timesheet + timesheet_sale install if `hr_timesheet_time_control` from
  OCA/timesheet #977 is also on `addons_path`.

Still need extra OCA 20.0 repos (not in this fork):

- `helpdesk_mgmt_timesheet` → `hr_timesheet_time_control` (timesheet #977)
- `helpdesk_mgmt_fieldservice` → field-service 20.0 + `base_territory`
- `helpdesk_mgmtsystem_nonconformity` → management-system 20.0 chain
