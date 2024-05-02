The `delete_board_subscribers` mutation will allow you to delete the subscribers from a board.

## Basic Usage

This method accepts two required arguments - `board_id` and `user_ids`.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 789
user_ids = [123, 456]
response = client.delete_board_subscribers(board_id, user_ids)

puts response.success?
puts response.body
```

This will delete the subscribers with IDs `123` and `456` from the board with ID `789`.

By default, this will return the deleted subscriber's `ID` field.

The response body from the above:

```json
{
  "data": {
    "delete_subscribers_from_board": [
      {
        "id": 123
      },
      {
        "id": 456
      }
    ]
  },
  "account_id": 123
}
```

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 789
user_ids = [123, 456]
select = %w[id name is_guest is_admin]

response = client.delete_board_subscribers(board_id, user_ids, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = 789
user_ids = [123, 456]
select = [
  "id",
  "name",
  {
    account: %w[id slug tier]
  }
]

response = client.delete_board_subscribers(board_id, user_ids, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for boards API [here](https://developer.monday.com/api-reference/reference/boards#fields).