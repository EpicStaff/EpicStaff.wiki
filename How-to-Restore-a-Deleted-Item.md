<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/recycle-bin/components/, frontend/src/app/features/recycle-bin/utils/recycle-bin-messages.util.ts, src/django_app/tables/services/recycle_bin/restore_service.py -->
This page shows how to restore a deleted item from the Recycle Bin.

## Before you start

- Your role must have the **Create** permission for the kind of item, for example for **Flows**.

## Steps

1. In the sidebar, click **Recycle Bin**.
2. Click the tab of the kind of item, for example **Files**.
3. Find the item. You can search by its name.
4. Click the restore icon of the item. Its tooltip is **Restore**.

Result: the item is back in its place. EpicStaff shows a message.

> Note: To restore several items, select them and click **Restore** with the number of items.

> Note: If an item with the same name exists, EpicStaff gives the restored item a new name. The message shows the new name. For a secret, update the tools that read the old name.

> Note: When you restore a file, EpicStaff does not add it back to the flows that used it. Add it again. See [How to add files to a flow](How-to-Add-Files-to-a-Flow).
