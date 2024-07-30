The `delete_column` mutation will allow you to delete a column from a specific board.

## Basic Usage

This method accepts two required arguments - `board_id` and `column_id`.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 123
column_id = "keywords"
response = client.column.delete(board_id, column_id)

puts response.success?
puts response.body
```

This will delete the `keywords` column from the board with ID `123`.

By default, this will return the deleted column's `ID` field.

The response body from the above:

```json
{
  "data": {
    "delete_column": {
      "id": "keywords"
    }
  },
  "account_id": 123
}
```

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 123
column_id = "keywords"
select = %w[id type title]

response =  client.column.delete(board_id, column_id, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for boards API [here](https://developer.monday.com/api-reference/docs/columns#fields).