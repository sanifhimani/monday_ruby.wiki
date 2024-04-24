To interact with the API, you must provide a valid auth token. This token can be generated from the Administration tab on Monday.com. For more authentication information, please look at monday.com's [API documentation](https://developer.monday.com/api-reference/docs/authentication).

Once you have the authentication token, you can choose to configure the library globally or for a specific client.

## Global Configuration

To configure the library globally, you can do the following:

```ruby
require "monday_ruby"

Monday.configure do |config|
  config.token = <AUTH_TOKEN>
end
```

## Configuring a Client

To configure it for a client, you can do the following:

```ruby
require "monday_ruby"

client = Monday::Client.new(token: <AUTH_TOKEN>)
```

You can optionally pass in the version of the API you want to use using the version configuration field.

By default, the latest stable version is used. Read more about the version on monday.com's [official documentation](https://developer.monday.com/api-reference/docs/api-versioning).

```ruby
require "monday_ruby"

Monday.configure do |config|
  config.token = <AUTH_TOKEN>
  config.version = "2023-10"
end
```

## Next Steps

Now that your client is configured:

- Explore the [Client Documentation](Client) for detailed guidance on using the client to interact with the API.
- Visit [Error Handling](Error-Handling) to learn how to effectively manage and troubleshoot API responses.
- Refer to the specific resource pages linked in the sidebar for comprehensive API interactions.