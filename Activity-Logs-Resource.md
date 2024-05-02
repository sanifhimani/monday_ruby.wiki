Querying the `activity_logs` API will return a collection of activity logs from a specific board.

## Basic Usage

> This method has board ID(s) as a required argument.

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)

board_ids = [123, 456]
response = client.activity_logs(board_ids)

puts response.body
```