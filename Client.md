## Client

### Authentication

To interact the API, you need to provide a valid auth token. This toke can be generated from the Administration tab on the account. For more information on authentication, refer to monday.com's [API documentation](https://developer.monday.com/api-reference/docs/authentication).

Once you have the authentication token, you can choose to either configure the library or a particular client.

To configure the token globally, use:

```ruby
Monday.configure do |config|
  config.token = <AUTH_TOKEN>
end
```

### Client

Since the Monday client is a flat API client, most of the API actions are available as methods on the client object. To initialize a client, run:

```ruby
client = Monday::Client.new(token: <AUTH_TOKEN>)
```

If you have the token configured globally, you can initialize the client without any params:

```ruby
client = Monday::Client.new
```
