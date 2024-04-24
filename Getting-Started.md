## Installation

To install the gem, run the following command in your terminal:

```bash
gem install monday_ruby
```

## Configuration

Before you can start using the library, you need to configure it with your Monday.com Auth token:

```rb
require 'monday_ruby'

client = Monday::Client.new(token: <AUTH_TOKEN>)
```

## First Request

Let’s make your first API call to retrieve your account:

```rb
response = client.account

puts response.body
```

## Next Steps

Now that you’ve made your first API call consider further customizing your setup:

- Review the [Configuration](Configuration) options to tailor the library to your needs.
- Explore the [Client Documentation](Client) for advanced usage.
- Learn about [Error Handling](Error-Handling) to manage exceptions effectively.

Refer to the links in the sidebar for detailed guidance on specific API resources like boards and items.