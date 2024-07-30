Querying the `items` API will return the metadata for the item(s).

## Basic Usage

This method accepts various arguments to fetch the items. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/items#arguments).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  ids: [1234, 5678]
}
response = client.item.query(args: args)

puts response.success?
puts response.body
```

By default, this will return the items' `ID`, `name`, and `created_at` fields.

The response body from the above:

```json
{
  "data": {
    "items": [
      {
        "id": "1234",
        "name": "Task 1",
        "created_at": "2023-06-26T23:20:56Z"
      },
      "items": [
      {
        "id": "5678",
        "name": "Task 2",
        "created_at": "2023-06-26T23:25:50Z"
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

args = {
  ids: [1234, 5678]
}
select = %w[id state creator_id]
response = client.item.query(args: args, select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error. For example, the `creator` field is of type `User`, and the API expects you to pass the `User` attributes to correctly retrieve the `creator` field.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  ids: [1234, 5678]
}
select = [
  "id",
  "state",
  "creator_id",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.item.query(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for items API [here](https://developer.monday.com/api-reference/docs/items#fields).