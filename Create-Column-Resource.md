The `create_column` mutation will allow you to create a new column.

## Basic Usage

This method accepts various arguments to create a column. You can find the complete list of arguments [here](https://developer.monday.com/api-reference/docs/columns#arguments-1).

You can pass these filters using the `args` option.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_id: 123,
  title: "Work Status",
  description: "This is the work status column",
  column_type: :status
}
response = client.column.create(args: args)

puts response.success?
puts response.body
```

This will create a new column on the board with ID `123`. The column will be of type `status` and will have **"Work Status"** as the title and **"This is the work status column"** as the description.

By default, this will return the columns' `ID`, `title`, and `description` fields.

The response body from the above:

```json
{
  "data": {
    "create_column": {
      "id": "status",
      "title": "Work Status",
      "description": "This is the work status column"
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
  board_id: 123,
  title: "Work Status",
  description: "This is the work status column",
  column_type: :status
}
select = %w[id archived width settings_str]

response =  client.column.create(args: args, select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for columns API [here](https://developer.monday.com/api-reference/docs/columns#fields).