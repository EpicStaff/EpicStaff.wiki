<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/recycle-bin/, src/django_app/tables/views/recycle_bin_views.py, src/django_app/tables/views/recycle_bin_mixins.py, src/django_app/tables/services/recycle_bin/ -->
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

## How long items stay

The page shows how many days the items stay, and **Days left** shows the time for each item. After that time, EpicStaff deletes the item permanently. Your administrator sets the number of days for the whole installation. The default is 30 days.

## While an item is in the Recycle Bin

- Items that use a deleted secret stop working. They work again when you restore the secret.
- Deleted files still use the space of your Storage. When Storage is full, EpicStaff deletes the oldest files in the Recycle Bin.

## Restore and delete permanently

- To restore an item, your role needs the **Create** permission for its kind.
- If an item with the same name exists, EpicStaff gives the restored item a new name, for example "Reports #2". A secret or a webhook trigger gets a name such as "reports-2", because these names cannot contain "#". A voice channel keeps its name.
- Only a superadmin can delete an item permanently or empty the Recycle Bin. You cannot undo this.

## How it works with other parts

- [Storage](Storage), [Flows](Flows), [Agents](Agents), [Tools](Tools) and [secrets](Secrets) send their deleted items here.
- [Roles and permissions](Roles-and-Permissions) decide who can see and restore items.

## Step-by-step instructions

- [How to restore a deleted item](How-to-Restore-a-Deleted-Item)
