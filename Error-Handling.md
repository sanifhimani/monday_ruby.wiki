Monday.com has a set of predefined errors and exceptions that are sent back from their GraphQL API. Refer to their [official documentation](https://developer.monday.com/api-reference/docs/errors) to know more about the error codes.

## Catching Exceptions

If there is an error from the API, the library raises an exception.

You can catch all the exceptions from the API using the `Monday::Error` class. However, it is highly recommended to catch specific exceptions.

```ruby
require "monday_ruby"

client = Monday::Client.new(token: <AUTH_TOKEN>)

def example
  res = client.boards
  puts res.body
rescue Monday::AuthorizationError => error
  puts "Authorization error: #{error.message}"
  puts "Error code: #{error.code}"
rescue Monday::Error => error
  puts "Other error: #{error.message}"
end
```

Monday.com returns some exceptions with the `200` status code, which this library handles and raises as exceptions.

- **`Monday::InternalServer Error`:** This exception is raised when the server responds with a `500` status code. Find out more about the possible causes of this error in Monday.com's [official documentation](https://developer.monday.com/api-reference/docs/errors#internal-server-error).

- **`Monday::AuthorizationError`:** This exception is raised when the server responds with a `401` or a `403` status code. It can occur when the client is not authenticated, meaning that it has not been configured with the correct token or the token provided is invalid. Additionally, this exception is raised when the server responds with a `200` status code, but the response body contains a `UserUnauthorizedException` error code.

- **`Monday::RateLimitError`:** This exception is raised when the server responds with a `429` status code. This happens when you exceed the rate limit of 5,000 requests per minute. Read more about their rate limit in their [official documentation](https://developer.monday.com/api-reference/docs/rate-limits).

- **`Monday::ResourceNotFoundError`:** This exception is raised when the server responds with a `404` status code. This happens when you pass an invalid resource ID in the query. Additionally, this exception is raised when the server responds with a `200` status code, but the response body contains a `ResourceNotFoundException` error code.

- **`Monday::ComplexityError`:** This exception is raised when the server responds with a `200` status code, but the response body contains a `ComplexityException` error code.

- **`Monday::InvalidRequestError`:** This exception is raised when the server responds with a `400` status code. This happens when the query is invalid. Additionally, this exception is raised when the server responds with a `200` status code, but the response body contains the following error code:

  - `InvalidUserIdException`
  - `InvalidVersionException`
  - `InvalidColumnIdException`
  - `InvalidItemIdException`
  - `InvalidBoardIdException`
  - `InvalidArgumentException`
  - `CreateBoardException`
  - `ItemsLimitationException`
  - `ItemNameTooLongException`
  - `ColumnValueException`
  - `CorrectedValueException`

Read more about these exceptions in their [official API documentation](https://developer.monday.com/api-reference/docs/errors).