### Navigation
- [Special responses](#special-responses)
    - [Pagination](#pagination)
    - [Error responses](#error-responses)   
---

## Special responses
In addition to the expected success response, there are two more responses you can find:

### Pagination 
Results that can return multiple data are paginated. For that you must include on the URI query string parameters you want for pagination.
- PageNumber : the page number shown from the paginated result
- PageSize : quantity of items each page have. Default is 10, caps at 50.

Paginated results have an extra header `X-Pagination`, with metadata about the query.

- TotalCount : total number of items
- PageSize : item quantity per page
- CurrentPage : page number
- TotalPages : total number of pages
- HasNext : `true` if the result has a next page, `false` if it doesn't
- HasPrevious : `true` if the result has a previous page, `false` if it doesn't

### Error responses
All errors responses type from the API are [Problem Details](https://datatracker.ietf.org/doc/html/rfc7807).