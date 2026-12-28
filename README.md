# ERP and CRM Security for Splunk

**Download:** [erp_crm_security_for_splunk-1.0.0.tgz](https://github.com/zmour/erp_crm_security_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

One view for NetSuite, Dynamics 365, Oracle Fusion, Odoo, ERPNext, Dolibarr and Salesforce: logons, changes to bank details and rights, mass deletions and exports. Simple charts, 6 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: At least one of: NetSuite ERP Audit, Dynamics 365 and Dataverse Audit, Oracle Fusion Cloud ERP Audit, Odoo ERP Audit, ERPNext and Frappe Audit, Dolibarr ERP Events (add-ons for Splunk), or the Splunk Add-on for Salesforce

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- Only NetSuite, ERPNext, Odoo, Dynamics 365 and Salesforce report logons. Odoo keeps only the logons that work
- The subject of a change comes from names: check it with your own fields
- Salesforce event log files need the Shield or Event Monitoring option for most types
- The product names are trademarks of their owners, which have no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- erp_index: index IN (main, erp, crm, salesforce)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Changes](.github/screenshots/2_changes.png)

![Exports](.github/screenshots/3_exports.png)

![Logons](.github/screenshots/4_logons.png)

![Sources](.github/screenshots/5_sources.png)
