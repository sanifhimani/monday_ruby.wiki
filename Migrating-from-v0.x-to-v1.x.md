Version 1.0.0 introduces significant changes to improve maintainability, readability, and scalability. This guide will help you migrate your existing code from version 0.x.x to 1.x.x.

## Major changes

1. **Flat API replaced by Resource Classes:** The gem now uses a modular approach with resource classes instead of a flat API. Each resource-specific logic is encapsulated within individual resource classes (e.g., Account, Board).

2. **Support for Enums:** The gem now supports passing enum values to Monday.com API.

## Migration steps

Follow these steps to update your code from version 0.x.x to 1.x.x.

### 1. Update your gemfile

Update your Gemfile to use version 1.x.x of the gem:

```Gemfile
gem 'monday_ruby', '~> 1.0.0'
```

Run bundle install to update the gem.

### 2. Update client callsites to use resource

Update your code to use the new resource classes. Here are examples for common resources:

#### 1. Fetching all boards

```ruby
# Before

client = Monday::Client.new(token: <AUTH_TOKEN>)
response = client.boards(select: %w[id name])

# New way to fetch boards

client = Monday::Client.new(token: <AUTH_TOKEN>)
response = client.board.query(select: %w[id name])
```

#### 2. Creating a new board (Using enums)

```ruby
# Before

client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_name: "New test board",
  board_kind: "public", # string were accepted previously and this would not throw any errors
  description: "The description for the board"
}
response = client.create_board(args: args)

# New way to create boards and using enums

client = Monday::Client.new(token: <AUTH_TOKEN>)

args = {
  board_name: "New test board",
  board_kind: :public, # pass enums as symbols
  description: "The description for the board"
}
response = client.board.create(args: args)
```

You can find the list of all the available enums [here](https://developer.monday.com/api-reference/reference/other-types).