Querying the `boards` API will return the metadata for the board(s).

## Basic Usage

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

response = client.board.query

puts response.success?
puts response.body
```

By default, this will return the boards' `ID`, `name`, and `description` fields.

The response body from the above:

```json
{
  "data": {
    "boards": [
      {
        "id": "4691485686",
        "name": "Your first board",
        "description": "Add your board's description here"
      }
    ]
  },
 "account_id": 123
}
```

## Filtering Boards

This method accepts various arguments to filter down the boards. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/boards#arguments).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_kind: :private,
}
response = client.board.query(args: args)

puts response.success?
puts response.body
```

This will return all the private boards.

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

select = %w[id name description items_count permissions]
response = client.board.query(select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error. For example, the `creator` field is of type `User`, and the API expects you to pass the `User` attributes to correctly retrieve the `creator` field.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

select = [
  "id",
  "name",
  {
    creator: %w[id name email is_admin]
  }
]

response = client.board.query(select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for boards API [here](https://developer.monday.com/api-reference/reference/boards#fields).