## Entities
The entities are *purposely short and have very few fields*. This can lead to features sometimes look as overkill. As soon as the project expands, these inconsistences will no longer be.

### Product
Represents a product the store works with. Contains information about this product such as name, price and description. For simplicity, the products are not treated individually, that said, multiple of the same product have exactly the same data and are only represented by it's *Quantity* on stock.

### Product stock
Representation of a product on stock. Contains information about the product stored on stock. As products are simplified for all having the same data, it's representation on the stock is just the *Quantity* of items.

For this demo we will keep at this, but other fields could include the supplier data, purchasing data, value on stock, a specific product localization etc.

### Role
Represents the role a user have on the business. There are four roles with different levels of authorization, namely *Administrator*, *Manager*, *Stock* and *Seller*. Each role give access to a different collection of operations.

| Role | Authorized to | Role Id |
| --- | --- | --- |
| Administrator | All operations. Administrator role can only be assigned and removed by the root Administrator. This role can run very sensible operations, as forcefully changing/resetting passwords and delete Roles | 1 |
| Manager | Most operations, except sensible ones *(i.e. forcefully changing passwords, delete roles etc)*. Managers are able to edit user data, create and assign roles, insert/delete products from the database etc. | 2 |
| Stock | All stock-related operations, including add/remove/edit product stocks  | 3|
| Seller | Stock GET operations | 4 |
| *Other/No role* | Current user operations and GET Product operations | --- |

Other roles can be created and assigned, although custom authorization for this new roles will demand changes on the code.


### User
Represents an registered user. Each user have an unique ID and an unique username. Contains it's personal data, password and roles assigned. 
When assigned to roles, an authenticated user also gains authorization to endpoints of the API accordingly.

## Test users
To help testing, there are five 'default' *users* available. Those can be freely edited and removed, because their data is reset everytime you use [Quick registering or Quick authentication](#authentication-and-authorization).

Authenticating to these users from the normal auth endpoint does not reset their data.

Test users have only one role assigned to them.

| Username | Password | Role assigned | User Id |
|:--- |:--- |:--- |:--- |
| admin | admin | Administrator | 1 |
| manager | manager | Manager | 2 |
| stock | stock | Stock | 3 |
| seller | seller | Seller | 4 |
| public | public | *no role* | 5 |

> TIP: make testing quicker by using the auth endpoints for [Quick registering](#authentication-and-authorization) and [Quick authentication](#authentication-and-authorization) to authenticate to the test users.

> All test users and the [default roles](#role) are reset upon authentication to a test user. 
