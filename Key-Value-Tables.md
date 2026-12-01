<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/key-value-tables/, src/django_app/tables/models/key_value_models.py, src/crew/services/graph/nodes/key_value_node.py -->
# Key-value tables

A key-value table keeps values under keys. Flows read and write it with the **Key-Value** node, and you can also edit the values by hand. It is on the **Key-Value Tables** tab of **Storage**.

## Why you need them

A flow often needs to remember something between sessions or share it with other flows. For example, a flow can keep the current status of each maintenance request under its request number. Another flow can then read the status of a request.

## Entries

One key and its value is an entry. The key is text, up to 512 characters. The value can be any JSON value, for example a number, a text, a list or an object.

The table shows these columns:

- **Key**
- **Value**
- **Modified By**: the flow and the session that changed the value last. **Manual edit** means that a person changed it by hand.
- **Updated**: when the value changed last.

## How flows use them

The **Key-Value** node works with one table. In **Mode**, you select what it does:

- **Read** copies values from the table into the domain.
- **Write** stores values from the domain in the table.
- **Delete** removes keys from the table.

For more information, see [Nodes](Nodes).

## How it works with other parts

- The [domain](Domain) is where the **Key-Value** node reads and writes the values in a flow.
- When you delete a table, it moves to the **Recycle Bin**. If **Key-Value** nodes use the table, EpicStaff tells you first.

## Step-by-step instructions

- [How to create a key-value table](How-to-Create-a-Key-Value-Table)
