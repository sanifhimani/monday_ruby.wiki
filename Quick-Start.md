The following is a minimal setup that fetches all the boards with their IDs and column IDs:

```ruby
require "monday_ruby"

client = Monday::Client.new(token: <AUTH_TOKEN>)

select = ["id", {columns: "id"}]

# returns <Monday::Response ...>
response = client.board.query(select: select)

puts response.success? # => true or false
puts response.body
```

The response body from the above query will be:
```json
{
  "data": {
    "boards": [
      {
        "id": "123",
        "columns": [
          {"id": "name"},
          {"id": "subitems"},
          {"id": "work_status"},
          {"id": "keywords"}
        ]
      },
      {
        "id": "456",
        "columns": [
          {"id": "name"},
          {"id": "person"},
          {"id": "status"},
          {"id": "date0"}
        ]
      },
    ]
  },
  "account_id": 123
}
```

## Advanced Querying

Let's consider the following scenario:

1. Fetch all board IDs, names, and item counts on each board.
2. Fetch the ID, title, and type for the columns on each board.
3. The ID, name, and value of the items on each board.

```ruby
require "monday_ruby"

client = Monday::Client.new(token: <AUTH_TOKEN>)

select = [
  "id",
  "name",
  "items_count",
  {
    columns: %w[id title type],
    items: ["id", "name", {column_values: "value"}]
  }
]

# returns <Monday::Response ...>
response = client.board.query(select: select)

puts response.success? # => true or false
puts response.body
```

The response body from the above query:

```json
{
  "data": {
    "boards": [
      {
        "id": "123",
        "name": "New test board",
        "items_count": 2,
        "columns": [
          {
            "id": "name",
            "title": "Name",
            "type": "name"
          },
          {
            "id": "subitems",
            "title": "Subitems",
            "type": "subtasks"
          },
          {
            "id": "work_status",
            "title": "Status",
            "type": "color"
          },
          {
            "id": "keywords",
            "title": "Keywords",
            "type": "dropdown"
          }
        ],
        "items": [
          {
            "id": "4708726090",
            "name": "Task 1",
            "column_values": [
              {"value": null},
              {"value": "{\"index\":0,\"changed_at\":\"2023-06-27T16:21:22.192Z\"}"},
              {"value": "{\"ids\":[1]}"}
            ]
          },
          {
            "id": "4713421325",
            "name": "New item",
            "column_values": [
              {"value": null},
              {"value": null},
              {"value": null}
            ]
          }
        ]
      }
    ]
  },
  "account_id": 123
}
```