The `duplicate_item` mutation will allow you to duplicate an item on a board.

## Basic Usage

This method accepts three required arguments - `board_id`, `item_id`, and `with_updates`.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = "123"
item_id = "7890"
with_updates = true
response = client.item.duplicate(board_id, item_id, with_updates)

puts response.success?
puts response.body
```

This will duplicate the item with ID `7890` on the board with ID `123`.

By default, this will return the items' `ID`, `name`, and `created_at` fields.

The response body from the above:

```json
{
  "data": {
    "duplicate_item": {
      "id": "0123",
      "name": "New Task (copy)",
      "created_at": "2023-06-27T16:45:07Z"
    }
  },
  "account_id": 123
}
```

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = "123"
item_id = "7890"
with_updates = true

select = %w[id state creator_id]
response = client.item.duplicate(board_id, item_id, with_updates, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_id = "123"
item_id = "7890"
with_updates = true

select = [
  "id",
  "state",
  "creator_id",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.item.duplicate(board_id, item_id, with_updates, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for items API [here](https://developer.monday.com/api-reference/docs/items#fields).