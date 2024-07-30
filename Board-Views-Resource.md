Querying the `board_views` API will return a collection of board views from a specific board.

## Basic Usage

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

response = client.board_view.query

puts response.success?
puts response.body
```

By default, this will return the board views' `ID`, `name`, and `type` fields.

The response body from the above:

```json
{
  "data": {
    "boards": [
      {
        "views" : [
          {
            "type": "FormBoardView",
            "name": "Contact Form",
            "id": "55567306"
          },
          {
            "type": "ItemsGalleryBoardView",
            "name": "Cards",
            "id": "212647324"
          },
          {
            "type": "KanbanBoardView",
            "name": "Kanban",
            "id": "212644479"
          }
        ]
      }
    ]
  },
  "account_id": 123
}
```

## Filtering Board Views

This method accepts various arguments to filter down the views. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/board-view-queries#arguments).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  ids: [123, 456]
}
response = client.board_view.query(args: args)

puts response.success?
puts response.body
```

This will filter and return the views for boards 123 and 456.

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

select = %w[id name settings_str type]
response = client.board_view.query(select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for board views [here](https://developer.monday.com/api-reference/docs/board-view-queries#fields).