## Navigation
- [Default data](#default-data)
    - [Default users](#users)
    - [Default roles](#roles)
- [Quick registration endpoint](#quick-registration-endpoint)
- [Quick authentication endpoint](#quick-authentication-endpoint)
    - [Auto-reset default users](#auto-reset-default-users)

## Default data
### Users
There are five *default users* available, with one role assigned to it beforehand:

| Username | Password | Role assigned | User Id |
|:--- |:--- |:--- |:--- |
| admin | admin | Administrator | 1 |
| manager | manager | Manager | 2 |
| stock | stock | Stock | 3 |
| seller | seller | Seller | 4 |
| public | public | *no role* | 5 |

Default users can be *freely edited or deleted*. Don't worry about editing or deleting the test users: they are [auto-reset](#) when using [Quick authentication endpoint](#). 

> TIP: make testing quicker by using the auth endpoints for [Quick registering](#authentication-and-authorization) and [Quick authentication](#authentication-and-authorization) to authenticate to the test users.



### Default roles
There are four roles with different levels of authorization:
| Id | Role name|
| --- | --- |
| 1 | Administrator |
| 2 | Manager |
| 3 | Stock |
| 4 | Seller |

Each of these roles give access to a different collection of operations. 


## Quick registration endpoint
To quickly registrater a new user, use the endpoint `/api/v1/auth/register/testAccount`

To register an user with roles assigned, add one of the [default roles](#default-roles) to the query string the parameter 'roleId'. Multiple roles can be selected. Example:
> Registering a new user with the roles *'Administrator'* and *'Manager'* assigned:  `/api/v1/auth/register/testAccount?roleId=1&roleId=2`

Default password is ***`"test"`***

All data is randomized.

## [Quick authentication endpoint]

To test for different authorization levels, use the endpoint `/api/v1/auth/authenticate/testAccount/{user}`.
Change `{user}` with the [default user Id](#default-users) you want to authenticate. Example:
> Authenticating to the default user 'Manager': `http://localhost:5000/api/v1/auth/authenticate/testAccount/2`

### [Auto-reset default users] 
Don't worry about editing or deleting the test users. Using this endpoint [resets all default users data](#auto-reset) before authenticating.

Authenticating from the normal endpoint does not resets data.