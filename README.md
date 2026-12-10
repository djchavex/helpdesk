# OCA helpdesk 20.0 — client stack

Temporary installable branch on `djchavex/helpdesk` while OCA 20.0 PRs are
unmerged. **Not for OCA merge.**

Includes `helpdesk_mgmt` from OCA #1132 plus the 20.0 ports of the other
modules (ours + Heliconia `helpdesk_mgmt_project` / `helpdesk_mgmt_sale`).

## Install on Odoo 20

```
git clone -b 20.0-client https://github.com/djchavex/helpdesk.git
```

Add that directory to `addons_path`. Install at least `helpdesk_mgmt`, then
the extra modules the client needs.

External OCA deps still required at runtime for some modules:

- `helpdesk_mgmt_timesheet` → `hr_timesheet_time_control` (OCA/timesheet #977)
- `helpdesk_mgmt_fieldservice` → OCA field-service 20.0 + `base_territory`
- `helpdesk_mgmtsystem_nonconformity` → OCA management-system 20.0 chain
