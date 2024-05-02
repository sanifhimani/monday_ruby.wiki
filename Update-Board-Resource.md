The `update_board` mutation will allow you to update the board.

## Basic Usage

This method accepts various arguments to duplicate a board. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/boards#arguments-3).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 789,
  board_attribute: "description",
  new_value: "Updated description"
}
response = client.update_board(args: args)

puts response.success?
puts response.body
```

This will update the description of the board with ID `789`.

By default, this will return the boards' `ID`, `name`, and `description` fields.

The response body from the above:

```json
{
  "data": {
    "update_board": "{\"success\":true,\"undo_data\":{\"undo_record_id\":65894,\"action_type\":\"modify_project\",\"entity_type\":\"Board\",\"entity_id\":789,\"count\":1}}"
  },
 "account_id": 123
}
```

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 789,
  board_attribute: "description",
  new_value: "Updated description"
}
select = %w[id name description items_count permissions]

response = client.update_board(args: args, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 789,
  board_attribute: "description",
  new_value: "Updated description"
}
select = [
  "id",
  "name",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.update_board(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for boards API [here](https://developer.monday.com/api-reference/reference/boards#fields).