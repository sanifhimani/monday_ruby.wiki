The `change_column_value` mutation allows you to update the value of a specific item in the given column.

## Basic Usage

This method accepts various arguments to update the column's title. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/columns#arguments-3).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 123,
  item_id: 1234,
  column_id: "status",
  value: {
    label: "Working on it"
  }
}
response = client.change_column_value(args: args)

puts response.success?
puts response.body
```

This will update the status column value for the item with ID `1234` on the board with ID `123` to **"Working on it"**.

By default, this will return the items' `ID`, and `name` fields.

The response body from the above:

```json
{
  "data": {
    "change_column_value": {
      "id": "1234",
      "name": "Task 1"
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
  item_id: 1234,
  column_id: "status",
  value: {
    label: "Working on it"
  }
}
select = %w[id name email]

response =  client.change_column_value(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for items API [here](https://developer.monday.com/api-reference/docs/items#fields).