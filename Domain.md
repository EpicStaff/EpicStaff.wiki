<!-- page-type: concept -->
<!-- covers: frontend/src/app/visual-programming/components/domain-dialog/, frontend/src/app/visual-programming/components/input-map/, frontend/src/app/visual-programming/core/constants/default-node-data.ts, frontend/src/app/visual-programming/services/persistent-variables.validator.ts, src/crew/services/graph/nodes/end_node.py -->
# Domain

The domain is the set of variables that the nodes of a flow read and write. All data of a flow moves through the domain.

## Why you need it

Each node needs data from earlier nodes. For example, a node reads a maintenance request, and a later node writes a summary of it. The first node writes the request to a variable of the domain. The later node reads it from there. A connection between the two nodes only sets the order. It does not give the data to the next node.

## How the domain looks

You edit the domain in the **Domain Variables** dialog. To open it, click **Domain** in the flow editor, or open the **Start** node. The domain is written as JSON:

```json
{
  "variables": {
    "request_id": null,
    "summary": null
  },
  "persistent_variables": {
    "user": [],
    "organization": []
  }
}
```

- `variables` holds the variables and their first values.
- `persistent_variables` lists the persistent variables. See below.

## How nodes read and write the domain

- The **Input List** of a node says which variables the node reads. In each row, **Arguments** is the name that the node uses, and **Variables** is the path of the variable in the domain, for example `variables.request_id`.
- The **Output Variable Path** of a node is the place in the domain where the node writes its result, for example `variables.summary`. If you leave it empty, the node does not store its result.

Some nodes work in a different way. For example, the **Key-Value** node reads and writes one path for each key. See [Nodes](Nodes).

## Persistent variables

A persistent variable is a domain variable that EpicStaff keeps after the session ends. The next session of the flow starts with the kept value.

- A path in the `user` list is kept for each user. For example, the last report that this user processed.
- A path in the `organization` list is kept for the whole organization. For example, the number of the last request that the flow processed.

Each path in these lists must also be in `variables`.

## The result of a session

The **End** node has an **Output Map**. It selects the variables of the domain that are the result of the session. When the session ends, its messages show **Variables** and **Final Output**.

## How it works with other parts

- [Nodes](Nodes) read and write the domain.
- [Flows](Flows) start with the domain of the **Start** node.

## Step-by-step instructions

- [How to create a flow](How-to-Create-a-Flow)
