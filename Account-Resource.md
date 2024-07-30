Querying the `account` API will return the account metadata.

> This will be the account associated with the auth token.

## Basic Usage

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

# Returns <Monday::Response ...>
response = client.account.query

puts response.success?
puts response.body
```

This will return the account `ID` and `name` fields by default.

The response body from the above query:

```json
{
  "data": {
    "users": [
      {
        "account": {
          "id": 1234,
          "name": "Test User's Team"
        }
      }
    ]
  },
  "account_id": 123
}
```

## Customizing Fields to Retrieve

You can customize the fields to retrieve by passing in the `select` option and listing all the fields you need to retrieve as an array.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

select = %w[id name slug logo country_code]

response = client.account.query(select: select)

puts response.success?
puts response.body
```

## Retrieving Nested Fields

> Some fields have nested attributes, and you need to specify the attributes to retrieve that field; otherwise, the API will respond with an error. For example, the field `plan` is of type `Plan` and expects you to pass the attributes you want to retrieve for the `plan` field.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

select = [
  "id",
  "name",
  {creator: %w[id name email is_admin]}
]

response = client.account.query(select: select)

puts response.success?
puts response.body
```

You can find the list of all the available fields for the account resource [here](https://developer.monday.com/api-reference/docs/account#fields).