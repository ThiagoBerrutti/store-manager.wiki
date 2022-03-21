# Operations
## Authentication and Authorization
**Base route: `api/v1/auth/`**

Contains operations to register and authenticate users, returning the token to be passed every request on *Authorization* header.

To help testing the API, there are endpoints that helps creating and authenticating users without needing to pass any data. Upon usage, every premade user data (the default Users and Roles) are reset.

| Operation | Description | URI | Method |
| --- | --- | --- | --- |
| Registration | Registers a new user, authenticating afterwards | /api/v1/auth/register | POST |
| Authentication | Authenticates an existing user and generates the corresponding JWT | /api/v1/auth/authenticate | POST |
| Quick Registration | Registers a new user with randomly generated data, with the choosen Roles assigned, authenticating afterwards. Consuming an external API to get random data. Resets all default Users and Roles upon usage | /api/v1/auth/register/testAccount | POST |
| Quick Authentication | Authenticates to the choosen premade user account. Resets all default Users and Roles upon usage | /api/v1/auth/authenticate/testAccount/{user} | POST |

## Product
**Base route: `api/v1/products/`**

CRUD operations with the products registered. 
When creating a new Product, a Product Stock is created to it. Same goes for deletion. 

| Operation | Description | URI | Method |
| --- | --- | --- | --- |
| Get all products | Finds all products. You can add parameters on the query string to filter the results:<ul><li>MinPrice : `Price` must be greater or equal than this</li><li>MaxPrice : `Price` must be less or equal than this  </li><li>Name : `Name` must contain this string</li><li>Description : `Description` should contain this string</li><li>OnStock : `true` to show only products with at least one unit on stock, `false` to show all products with zero units on stock</li></ul>Result is paginated. Also accepts [Pagination query string parameters](#pagination)| /api/v1/products | GET |
| Get product by Id | Finds a product by Id | /api/v1/products/{id} | GET |
| Create a new product | Create a new Product and it's respective stock | /api/v1/products |
| Update product | Changes a product entry data | /api/v1/products/{id} | PUT |
| Delete product | Deletes a product and it's product stock data | /api/v1/products/{id} | DELETE |

## Role
**Base route: `api/v1/roles/`**

Operations about roles. 

| Operation | Description | URI | Method |
| --- | --- | --- | --- |
| Get all roles | Finds all roles. You can add parameters on the query string to filter the results:<ul><li>Name : `Name` must contain this string</li><li>UserId : select only roles assigned to this user (can be used multiple times on the same query string)</li></ul>Result is paginated. Also accepts [Pagination query string parameters](#pagination)| /api/v1/roles | GET |
| Create a new role | Create a new role that can be assigned. New roles don't give any extra authorizations | /api/v1/roles | POST |
| Get role by Id | Finds a role by Id | /api/v1/roles/{id} | GET |
| Get role by Name | Finds a role by its *exact* name (case-insensitive) | /api/v1/roles/{roleName} | GET |
| Update product | Changes a product entry data | /api/v1/products/{id} | PUT |
| Delete role | Deletes a role | /api/v1/roles/{id} | DELETE |

To add and remove roles from an user, see []


## Stock
**Base route: `api/v1/stock/`**

Stock related operations. 

| Operation | Description | URI | Method |
| --- | --- | --- | --- |
| Get all product stocks | Finds all product stocks data. You can add parameters on the query string to filter the results:<ul><li>ProductName : `Product` must have a `Name` that contains this string</li><li>QuantityMin : `Quantity` must be greater or equal than this</li><li>QuantityMax : `Quantity` must be less or equal than this</li></ul>Result is paginated. Also accepts [Pagination query string parameters](#pagination)| /api/v1/stock | GET |
| Get product stock by Id | Finds a product stock data by Id | /api/v1/stock/{id} | GET |
| Get product stock by product Id | Finds a product stock by it's product Id | /api/v1/stock/product/{productId} | GET |
| Update product stock | Edit the data on a product stock. | /api/v1/stock/{id} | PUT |
| Add quantity to product stock | Use to add a quantity of a product on stock. | /api/v1/stock/{id}/add/{quantity} | PUT |
| Remove quantity to product stock | Use to remove a quantity of a product on stock. | /api/v1/stock/{id}/remove/{quantity} | PUT |


## User
**Base route: `api/v1/users/`**

Operations about users data. For registration and authentication, see [Authentication and Authorization](#authentication-and-authorization).

| Operation | Description | URI | Method |
| --- | --- | --- | --- |
| Get all users | Finds all users. You can add parameters on the query string to filter the results:<ul><li>MinDateOfBirth : `DateOfBirth` must be after or at this date</li><li>MaxDateOfBirth : `DateOfBirth` must be before or at this date</li><li>MinAge : user age must be greater or equal than this</li><li>MaxAge : user age must be less or equal than this</li><li>RoleId : select only users assigned to this role (can be used multiple times on the same query string)</li><li>UserName : `UserName` must contain this string</li><li>Name : `FirstName` or `LastName` must contain this string</li></ul>Result is paginated. Also accepts [Pagination query string parameters](#pagination)| /api/v1/users | GET |
| Get user by Id | Finds an user *detailed* data by Id | /api/v1/users/{id} | GET |
| Update user | Edit an user data | /api/v1/users | PUT |
| Get current user | Finds currently authenticated user *detailed* data | /api/v1/users/current | GET |
| Forced change user password | For Administrators use only. Forcefully changes an user password. | /api/v1/users/{id}/password | PUT |
| Forced reset user password | For Administrators use only. Forcefully resets or change an user password. | /api/v1/users/{id}/password | DELETE |
| Change current user password | Change currently authenticated user password. | /api/v1/users/current/password | PUT |
| Assign role to user | Assigns an user to a role | /api/v1/users/{id}/roles/add/{roleId} | PUT |
| Remove role to user | Dismiss an user from a role | /api/v1/users/{id}/roles/remove/{roleId} | PUT |

## Pagination 
Results that can return multiple data are paginated. For that you must include on the URI query string parameters you want for pagination.
- PageNumber : the page number shown from the paginated result
- PageSize : quantity of items each page have. Default is 10, caps at 50.

Paginated results have a header `X-Pagination`, with metadata about the query.
- TotalCount : total number of items
- PageSize : item quantity per page
- CurrentPage : page number
- TotalPages : total number of pages
- HasNext : `true` if the result has a next page, `false` if it doesn't
- HasPrevious : `true` if the result has a previous page, `false` if it doesn't