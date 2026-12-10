<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/key-value-tables/components/, src/django_app/tables/models/key_value_models.py -->
This page shows how to create a key-value table for your flows, and how to add an entry to it by hand.

## Create a key-value table

### Before you start

- Your role must have the **Create** permission for **Key-Value Tables**.

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Key-Value Tables** tab.
3. Click **Create**.
4. In **Name**, enter a unique name, for example "maintenance_request_status".
5. In **Description**, write what the table stores.
6. Click **Save**.

Result: the table is in the list of **Tables**. A flow can now use it with the **Key-Value** node.

## Add an entry by hand

### Steps

1. Click the table.
2. Click **Add entry**.
3. Enter the key.
4. Double-click the value of the entry.
5. Enter the value as JSON, for example `"open"` or `42`.

Result: the entry is in the table. **Modified By** shows **Manual edit**.

> Note: A key can have up to 512 characters.
