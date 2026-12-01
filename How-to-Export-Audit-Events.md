<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/audit/audit-sessions-browser.component.ts, frontend/src/app/features/audit/audit-user-actions-browser.component.ts, frontend/src/app/features/audit/services/audit-api.service.ts, src/auditor/app/controllers/export_routes.py -->
# How to export audit events

You can save the rows of the **Audit** page as a file, for example to give an inspector the sessions of one flow in one month.

## Before you start

- Your role must have the **Export** permission for **Flow Session Audit** or **User Actions Audit**.

## Steps

1. In the sidebar, click **Audit**.
2. Click the **Sessions** tab or the **User Actions** tab.
3. Click **Filters**.
4. Set the filters, for example a **Date** and a **Flow**.
5. Click **Apply filters**.
6. Open the menu of **Export**.
7. Click **Export as JSON** or **Export as CSV**.

Result: your browser downloads the file with the rows that match the filters.

> Note: One export has at most 100,000 rows.

> Note: Members see only the events within the audit visibility of the organization. The export has the same limit.
