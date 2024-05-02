The `archive_item` mutation will allow you to archive an item.

## Basic Usage

This method accepts one required argument - `item_id`.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

item_id = "0123"

response = client.archive_item(item_id)

puts response.success?
puts response.body
```

This will archive the item with ID `0123`.

By default, this will return the archived item's `ID`.

The response body from the above:

```json
{
  "data": {
    "archive_item": {
      "id": "0123"
    }
  },
  "account_id": 123
}
```

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

item_id = "0123"

select = %w[id state creator_id]
response = client.archive_item(item_id, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

item_id = "0123"

select = [
  "id",
  "state",
  "creator_id",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.archive_item(item_id, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for items API [here](https://developer.monday.com/api-reference/docs/items#fields).