The `create_item` mutation will allow you to create a new item on a board.

## Basic Usage

This method accepts various arguments to create an item. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/items#arguments-1).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 123,
  item_name: "New Task",
  column_values: {
    status: {
      label: "Working on it"
    }
  }
}
response = client.create_item(args: args)

puts response.success?
puts response.body
```

This will create a new item named **"New Task"** with `status` as **"Working on it"** on the board with ID `123`.

By default, this will return the items' `ID`, `name`, and `created_at` fields.

The response body from the above:

```json
{
  "data": {
    "create_item": {
      "id": "7890",
      "name": "New Task",
      "created_at": "2023-06-27T16:39:29Z"
    }
  },
  "account_id": 123
}
```

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 123,
  item_name: "New Task",
  column_values: {
    status: {
      label: "Working on it"
    }
  }
}
select = %w[id state creator_id]
response = client.create_item(args: args, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 123,
  item_name: "New Task",
  column_values: {
    status: {
      label: "Working on it"
    }
  }
}
select = [
  "id",
  "state",
  "creator_id",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.create_item(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for items API [here](https://developer.monday.com/api-reference/docs/items#fields).