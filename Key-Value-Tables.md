<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/key-value-tables/, src/django_app/tables/models/key_value_models.py, src/crew/services/graph/nodes/key_value_node.py -->
A key-value table keeps values under keys. Flows read and write it with the **Key-Value** node, and you can also edit the values by hand. It is on the **Key-Value Tables** tab of **Storage**.

## Why you need them

A flow often needs to remember something between sessions or share it with other flows. For example, a flow can keep the current status of each maintenance request under its request number. Another flow can then read the status of a request.

## Entries

One key and its value is an entry. The key is text, up to 512 characters. The value can be any JSON value, for example a number, a text, a list or an object.

**Create** (1) adds a table. **Add entry** (2) adds an entry by hand.

The table shows these columns:

- **Key**
- **Value**
- **Modified By** (3): the flow and the session that changed the value last. **Manual edit** means that a person changed the value by hand, or that the session that wrote it was deleted.
- **Updated**: when the value changed last.

<p align="center"><img src="images/key-value-table.png" width="800" alt="A key-value table with entries that flows wrote and one entry edited by hand."></p>

## How flows use them

The **Key-Value** node works with one table. In **Mode**, you select what it does:

- **Read** copies values from the table into the domain.
- **Write** stores values from the domain in the table.
- **Delete** deletes entries from the table.

For more information, see [Nodes](Nodes#data--code).

## How it works with other parts

- The [domain](Domain) is where the **Key-Value** node reads and writes the values in a flow.
- When you delete a table, it moves to the [Recycle Bin](Recycle-Bin). If **Key-Value** nodes use the table, EpicStaff tells you first. The delete takes the table out of these nodes, and their flows cannot run until you select a table in each node. A restore does not put the table back into the nodes. See [What happens when you delete](Recycle-Bin#what-happens-when-you-delete).

## Step-by-step instructions

- [How to create a key-value table](How-to-Create-a-Key-Value-Table)
