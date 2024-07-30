The `change_multiple_column_value` mutation allows you to update the values of multiple columns for a specific item.

## Basic Usage

This method accepts various arguments to update the column's title. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/columns#arguments-5).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 123,
  item_id: 1234,
  column_values: {
    status: {
      label: "Done"
    },
    keywords: {
      labels: %w[Tech Marketing]
    }
  }
}
response = client.column.change_multiple_values(args: args)

puts response.success?
puts response.body
```

This will update the `status` column value for item with ID `1234` on the board with ID `123` to **"Done"** and the `keywords` column value to **"Tech, Marketing"**.

By default, this will return the items' `ID`, and `name` fields.

The response body from the above:

```json
{
  "data": {
    "change_multiple_column_value": {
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
  column_values: {
    status: {
      label: "Done"
    },
    keywords: {
      labels: %w[Tech Marketing]
    }
  }
}
select = %w[id name email]

response =  client.column.change_multiple_values(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for items API [here](https://developer.monday.com/api-reference/docs/items#fields).