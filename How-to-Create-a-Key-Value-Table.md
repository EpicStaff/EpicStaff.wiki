<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/key-value-tables/components/, src/django_app/tables/models/key_value_models.py -->
This page shows how to create a key-value table for your flows, and how to add, edit and delete its entries by hand.

## Create a key-value table

### Before you start

- Your role must have the **Create** permission for **Key-Value Tables**.

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Key-Value Tables** tab.
3. Click **Create**.

<p align="center"><img src="images/kv-tables-tab.png" width="800" alt="The Key-Value Tables tab of Storage with the Create button."></p>

4. In **Name**, enter a unique name, for example "maintenance_request_status". Upper and lower case do not make a name unique.
5. In **Description**, write what the table stores.
6. Click **Save**.

<p align="center"><img src="images/kv-create-table.png" width="560" alt="The Create table dialog with the name and the description of a table."></p>

Result: the table is in the list of **Tables**. A flow can now use it with the **Key-Value** node.

## Add an entry by hand

### Before you start

- Your role must have the **Create** permission for **Key-Value Tables**.

### Steps

1. Click the table.
2. Click **Add entry**.

<p align="center"><img src="images/kv-add-entry-button.png" width="800" alt="A key-value table with the Add entry button."></p>

3. Enter the key.

<p align="center"><img src="images/kv-entry-key.png" width="800" alt="A new entry with its key in the table."></p>

4. Double-click the value of the entry.
5. Enter the value as JSON, for example `"open"` or `42`.
6. Press Ctrl+Enter, or click outside the value.

<p align="center"><img src="images/kv-entry-value.png" width="800" alt="The value editor of an entry with a JSON text value."></p>

Result: the entry is in the table. **Modified By** shows **Manual edit**.

> Note: A key can have up to 512 characters.

> Note: In the value, Enter starts a new line. Esc cancels the change. If the value is not valid JSON, EpicStaff shows "Value must be valid JSON".

> Note: If you leave the key of a new entry empty, EpicStaff removes the new entry.

## Edit an entry

### Before you start

- Your role must have the **Edit** permission for **Key-Value Tables**.

### Steps

1. Click the table.
2. Double-click the value of the entry.
3. Enter the new value as JSON.
4. Press Ctrl+Enter, or click outside the value.

<p align="center"><img src="images/kv-entry-edit.png" width="800" alt="The value editor of an entry with a new value."></p>

Result: the table shows the new value. **Modified By** shows **Manual edit**.

## Delete an entry

### Before you start

- Your role must have the **Delete** permission for **Key-Value Tables**.

### Steps

1. Click the table.
2. In the row of the entry, click the delete icon. Its tooltip is **Delete entry**.

<p align="center"><img src="images/kv-entry-delete-icon.png" width="800" alt="The delete icon in the row of an entry."></p>

3. Click **Delete**.

<p align="center"><img src="images/kv-entry-delete.png" width="480" alt="The Confirm Deletion dialog of an entry."></p>

Result: the entry is not in the table. A deleted entry does not go to the [Recycle Bin](Recycle-Bin). You cannot restore it.
