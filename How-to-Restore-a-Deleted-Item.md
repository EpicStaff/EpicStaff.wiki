<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/recycle-bin/components/, frontend/src/app/features/recycle-bin/utils/recycle-bin-messages.util.ts, src/django_app/tables/services/recycle_bin/restore_service.py -->
This page shows how to restore a deleted item from the Recycle Bin.

## Before you start

- Your role must have the **Create** permission for the kind of item, for example for **Flows**.
- To restore a flow with trigger nodes, your role must also have the **Use** permission for **Flows**.
- To restore code that reads secrets, for example in a flow or a tool, your role must also have the **Use** permission for **Secrets**.

## Steps

1. In the sidebar, click **Recycle Bin**.
2. Click the tab of the kind of item, for example **Files**.
3. Find the item. You can search by its name.
4. Click the restore icon of the item. Its tooltip is **Restore**.

<p align="center"><img src="images/recycle-bin-restore.png" width="800" alt="The Flows tab of the Recycle Bin with a search and the tooltip of the restore icon."></p>

Result: the item is back on its page. EpicStaff shows a message. The message says if the items that used it are connected again.

> Note: To restore several items, select them and click **Restore** with the number of items.

> Note: If an item with the same name exists, EpicStaff gives the restored item a new name. The message shows the new name. For a secret, update the tools that read the old name.

> Note: Only a restored secret, webhook trigger or voice channel goes back into the items that used it. Other items, for example files, tools and agents, do not go back. For each kind of item, see [What happens when you delete](Recycle-Bin#what-happens-when-you-delete).
