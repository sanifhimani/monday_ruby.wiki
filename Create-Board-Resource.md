The `create_board` mutation will allow you to create a new board.

## Basic Usage

This method accepts various arguments to create a board. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/boards#arguments-1).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_name: "New test board",
  board_kind: "public",
  description: "The description for the board"
}
response = client.create_board(args: args)

puts response.success?
puts response.body
```

This will create a private board with the name **"New test board"** and description **"The description for the board"** on the account.

By default, this will return the boards' `ID`, `name`, and `description` fields.

The response body from the above:

```json
{
  "data": {
    "create_board": {
      "id": "456",
      "name": "New test board",
      "description": "The description for the board"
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
  board_name: "New test board",
  board_kind: "public",
  description: "The description for the board"
}
select = %w[id name description items_count permissions]

response = client.create_board(args: args, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_name: "New test board",
  board_kind: "public",
  description: "The description for the board"
}
select = [
  "id",
  "name",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.create_board(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for boards API [here](https://developer.monday.com/api-reference/docs/board-view-queries#fields).