Querying the `columns` API will return the metadata for the column(s).

## Basic Usage

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

response = client.column.query

puts response.success?
puts response.body
```

By default, this will return the columns' `ID`, `title`, and `description` fields.

The response body from the above:

```json
{
  "data": {
    "boards": [
      {
        "columns": [
          {
            "id": "name",
            "title": "Name",
            "description": null
          },
          {
            "id": "person",
            "title": "Owner",
            "description": null
          },
          {
            "id": "status",
            "title": "Status",
            "description": null
          },
          {
            "id": "keywords",
            "title": "Keywords",
            "description": "This is keywords column"
          },
          {
            "id": "date0",
            "title": "Date",
            "description": null
          }
        ]
      }
    ]
  },
  "account_id": 123
}
```

## Filtering Boards

This method accepts various arguments to filter down the columns. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/columns#arguments).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  ids: [456],
}
response = client.column.query(args: args)

puts response.success?
puts response.body
```

This will return all the columns for the board with ID `456`.

## Customizing Field to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

select = %w[id archived width settings_str]
response = client.column.query(select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for columns API [here](https://developer.monday.com/api-reference/docs/columns#fields).