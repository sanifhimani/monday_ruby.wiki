The `change_column_metadata` mutation will allow you to update a column's metadata.

## Basic Usage

This method accepts various arguments to update the column's title. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/columns#arguments-7).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 123,
  column_id: "status",
  column_property: "description",
  value: "Updated status column description"
}
response = client.change_column_metadata(args: args)

puts response.success?
puts response.body
```

This will update the description for the status column on board with ID `123` to **"Updated status column description"**.

By default, this will return the columns' `ID`, `title`, and `description` fields.

The response body from the above:

```json
{
  "data": {
    "change_column_metadata": {
      "id": "status",
      "title": "New Work Status",
      "description": "Updated status column description"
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
  column_id: "status",
  column_property: "description",
  value: "Updated status column description"
}
select = %w[id archived width settings_str]

response =  client.change_column_metadata(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for columns API [here](https://developer.monday.com/api-reference/docs/columns#fields).