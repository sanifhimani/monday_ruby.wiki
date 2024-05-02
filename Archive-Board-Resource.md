The `archive_board` mutation will allow you to archive a board.

## Basic Usage

This method accepts one required argument - `board_id`.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 789
response = client.archive_board(board_id)

puts response.success?
puts response.body
```

This will archive the board with ID `789`.

By default, this will return the archived board's `ID`.

The response body from the above:

```json
{
  "data": {
    "archive_board": {
      "id": "789"
    }
  },
  "account_id": 123
}
```

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 789
select = %w[id name description items_count permissions]

response = client.archive_board(board_id, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 789
select = [
  "id",
  "name",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.archive_board(board_id, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for boards API [here](https://developer.monday.com/api-reference/reference/boards#fields).