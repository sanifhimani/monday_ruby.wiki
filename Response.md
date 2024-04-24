Every request made using the client will return a `Monday::Response` object.

This object provides several methods to access different parts of the response:

- **`status`:** The HTTP status code returned by the request.
- **`body`:** The main content of the response.
- **`headers`:** Any headers with the response.
- **`success?`:** A method that returns `true` or `false` based on the status code and response content, indicating whether the request was successful.

Sometimes, the Monday.com API may return a 200 status code after handling exceptions, but include the error message in the response body.

Prefer using the `success?` method to check whether the API call was successful.