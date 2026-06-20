# Kanban

> Legacy Trac archive page imported from `kanban`. Source: [https://genapp.rocks/wiki/wiki/kanban](https://genapp.rocks/wiki/wiki/kanban). Review age, links, and examples before treating as current.

# kanban test

```
#KanbanBoard height=250px
{
  "columns": [
    { "id": 1, "name": "New", "states": ["new"], "tickets": [], "wip": 3 },
    { "id": 2, "name": "Ongoing", "states": ["assigned", "accepted", "reopened"], "tickets": [], "wip": 3 },
    { "id": 3, "name": "Done", "states": ["closed"], "tickets": [], "wip": 5 }
  ],
  "fields": [
    "status", "priority"
  ]
}
```
