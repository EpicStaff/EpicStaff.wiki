<!-- page-type: concept -->
<!-- covers: frontend/src/app/visual-programming/components/domain-dialog/, frontend/src/app/visual-programming/components/input-map/, frontend/src/app/visual-programming/core/constants/default-node-data.ts, frontend/src/app/visual-programming/services/persistent-variables.validator.ts, src/django_app/tables/services/persistent_variables_service.py, src/crew/services/graph/nodes/end_node.py, src/crew/utils/map_variables.py, src/crew/utils/set_output_variables.py, frontend/src/app/pages/running-graph/components/graph-messages/components/finish-message/ -->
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

<p align="center"><img src="images/domain-variables.png" width="800" alt="The Domain Variables dialog with two variables."></p>

- `variables` holds the variables and their first values.
- `persistent_variables` lists the persistent variables. See below.

## How nodes read and write the domain

```mermaid
flowchart LR
    S["Start node"] -->|first values| D[("Domain")]
    D -->|"Input List"| N["Node"]
    N -->|"Output Variable Path"| D
```

- The **Input List** of a node says which variables the node reads. To add a row, click **Add input**. In each row, **Arguments** is the name that the node uses, and **Variables** is the path of the variable in the domain.

<p align="center"><img src="images/input-list-variables.png" width="480" alt="The Input List of a node, with a variable selected from the list."></p>

- The **Output Variable Path** of a node is the place in the domain where the node writes its result, for example `variables.summary`. If you leave it empty, the node does not store its result.

The **Variables** field starts with `@`, which stands for `variables`. Enter only the part of the path after `variables.`, for example `request_id`. You can also select the variable in the list that opens under the field. The list shows the variables of the domain. The field then shows the path with a dot first, for example `.request_id`. If you leave the field empty, the node gets all variables of the domain.

In **Output Variable Path**, you write the full path. It starts with `variables`.

A path in **Variables** can have a value for the case that the variable is not in the domain. Write it after `|`, for example `priority|normal`. `null`, `true`, `false` and whole numbers become these values. Other text stays text. If the variable is not in the domain and the path has no value after `|`, the node gets `null`.

The **Output Variable Path** can be only `variables`. Then, if the result is a set of names and values, the node adds them to the domain. If a part of a path is not in the domain, the node adds it.

Some nodes work in a different way. For example, the **Key-Value** node reads and writes one path for each key. See [Nodes](Nodes).

## Persistent variables

A persistent variable is a domain variable that EpicStaff keeps after the session ends. The next session of the flow starts with the kept value.

Only the `organization` list keeps values. A path in this list is kept for the whole organization. For example, the number of the last request that the flow processed. EpicStaff accepts paths in the `user` list, but it does not keep their values.

Write each path without `variables.` at the start. Each path must also be in `variables`. For example:

```json
{
  "variables": {
    "context": {
      "last_request_id": null
    }
  },
  "persistent_variables": {
    "user": [],
    "organization": ["context.last_request_id"]
  }
}
```

A node that writes this variable has the **Output Variable Path** `variables.context.last_request_id`. EpicStaff saves the value when the session ends with the status **Completed** or **Error**.

## The result of a session

The **End** node has an **Output Map**. It selects the variables of the domain that are the result of the session.

In the messages of the session, each node that finished has a card. On the card, **Variables** shows the whole domain after that node, and **Final Output** shows the result of that node. On the card of the **End** node, **Final Output** shows the result of the **Output Map**. For more information, see [Sessions](Sessions#the-session-page).

## How it works with other parts

- [Nodes](Nodes) read and write the domain.
- [Flows](Flows) start with the domain of the **Start** node.
- [Sessions](Sessions) keep the values of the domain after each node.

## Step-by-step instructions

- [How to create a flow](How-to-Create-a-Flow)
- [How to write a Python node](How-to-Write-a-Python-Node)
