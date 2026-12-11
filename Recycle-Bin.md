<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/recycle-bin/, src/django_app/tables/views/recycle_bin_views.py, src/django_app/tables/views/recycle_bin_mixins.py, src/django_app/tables/services/recycle_bin/, src/django_app/tables/services/soft_delete.py -->
The Recycle Bin is where deleted items stay before EpicStaff deletes them permanently. While an item is in the Recycle Bin, you can restore it.

## Why you need it

People sometimes delete the wrong item. For example, a member deletes the folder with the inspection reports of last year. With the Recycle Bin, the folder comes back with all its files.

## What goes to the Recycle Bin

The **Recycle Bin** page has a tab for each kind of item:

- **Flows**
- **Agents**
- **Surfaces**
- **Tools**
- **Files**
- **Knowledge collections**
- **Key-value tables**
- **Secrets**
- **Voice channels**
- **Webhook triggers**

You see a tab only if your role has the **View** permission for that kind of item.

## What happens when you delete

When you delete an item, EpicStaff also takes it out of the items that use it. For most kinds, a restore brings back only the item itself. Then add it again where you need it.

| Item | Goes to the Recycle Bin? | What the delete takes it out of | Does a restore put it back? |
|---|---|---|---|
| Flow | Yes, with its sessions and flow versions | The Subflow nodes of other flows | No |
| Agent | Yes, with its agent surfaces | Agent Nodes, Task Nodes and voice channels | No |
| Shared surface | Yes | The agents and nodes that use it | No |
| Tool | Yes | All surfaces: agent, shared and local | No |
| File or folder | Yes | Flows, surfaces and agents | No |
| Knowledge collection | Yes | Knowledge Retriever nodes and surfaces | No |
| Key-value table | Yes | Key-Value nodes. Their flows cannot run until you select a table. | No |
| Secret | Yes | Nothing. The items that use it stop working. | Yes. The items work again. |
| Webhook trigger | Yes | Nothing. While it is in the Recycle Bin, its trigger nodes do not start their flows. | Yes |
| Voice channel | Yes | Nothing | Yes. The channel can come back without its phone number. |
| Model configuration | No | Agents, Flow Assistants, Classification Decision Table nodes, RAGs and the default models | No. You cannot restore it. |
| Session | No | Nothing | No. You cannot restore it. |
| Virtual environment | No | Nothing. You cannot delete it while code uses it. | No. You cannot restore it. |
| Custom library | No | Nothing. You cannot delete it while a virtual environment uses it. | No. You cannot restore it. |
| Document of a collection | No | Its collection | No. You cannot restore it. |
| RAG | No | Its collection | No. You cannot restore it. |
| Entry of a key-value table | No | Its table | No. You cannot restore it. |
| Desk | No | Nothing. EpicStaff also deletes its website chats. | No. You cannot restore it. |

An agent surface moves to the Recycle Bin with its agent and comes back with it.

If a model configuration is a default model, the delete also takes it out of the default models. Then every item with **Use Default** for that default has no model. For more information, see [AI models](AI-Models#default-models).

After a restore, the message of EpicStaff says if the items that used the item are connected again.

## How long items stay

The page shows how many days the items stay (1), and **Days left** (2) shows the time for each item. After that time, EpicStaff deletes the item permanently. The person who installed EpicStaff sets the number of days for the whole installation, with `DJANGO_RECYCLE_BIN_RETENTION_DAYS` in `src/.env`. The default is 30 days. Open a row to see the details of the item, for example who deleted it and what it contains. The restore icon (3) of a row restores the item.

<p align="center"><img src="images/recycle-bin.png" width="800" alt="The Recycle Bin with a deleted flow, the days left and the restore icon."></p>

## While an item is in the Recycle Bin

- Items that use a deleted secret stop working. They work again when you restore the secret.
- Deleted files still use the space of your Storage. A full Storage can make EpicStaff permanently delete the oldest files in the Recycle Bin. This happens only when a member with the **Delete** permission for **Storage (Files)** uploads files in EpicStaff. For all other members, and for uploads with an API key, the upload fails. For more information, see [How much you can store](Storage#how-much-you-can-store).

## Restore and delete permanently

- To restore an item, your role needs the **Create** permission for its kind. To restore a flow with trigger nodes, your role also needs the **Use** permission for **Flows**. To restore code that reads secrets, for example in a flow or a tool, your role also needs the **Use** permission for **Secrets**.
- If an item with the same name exists, EpicStaff gives the restored item a new name, for example "Reports #2". A secret or a webhook trigger gets a name such as "reports-2", because these names cannot contain "#". A voice channel keeps its name.
- Only a superadmin can delete an item permanently or empty the Recycle Bin. You cannot undo this.

## How it works with other parts

- [Storage](Storage), [Flows](Flows), [Agents](Agents), [Surfaces](Surfaces), [Tools](Tools), [Knowledge collections](Knowledge-Collections), [Key-value tables](Key-Value-Tables), [secrets](Secrets), [voice channels](Voice-Channels) and [webhook triggers](How-to-Start-a-Flow-with-a-Webhook-Trigger) send their deleted items here.
- [Roles and permissions](Roles-and-Permissions) decide who can see and restore items.

## Step-by-step instructions

- [How to restore a deleted item](How-to-Restore-a-Deleted-Item)
