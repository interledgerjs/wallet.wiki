# Users
Endpoints for user data  

Method | Path | Token Type | Description | Expected Body Input | Expected Output
|-|-|-|-|-|-
*post* | /users | None | Create new user with User privileges | { userName, pssword } | { id, userName, dateCreated }
*get* | /users/:id | User | Return a user specified by id | None | { id, userName, dateCreated }
*put* | /users/:id | User | Update a user specified by id. User must the user to whom the token was issued | At least one or any combination of { userName, pssword } | { id, userName, dateCreated }
*delete* | /users/:id | User | Soft delete a user specified by id | None | { id, userName, role, dateCreated, deletedAt }

To undelete a user with *.put(/users/:id)*, *deletedAt* must be specified as *false* in the body input.

The resource referenced by the route must be associated with the user to whom the User token was issued.
___
*post* | /users | None | Create new user with User privileges | { userName, pssword } | { id, userName, dateCreated }
___
# POST users  
Creates a new user with user role privilages. Passwords will be hashed in the database. Users are assigned IDs on creation.

## Restrictions 
- Usernames must be unique
- Usernames currently cannot be purely numerical

## Resource Information
|||
|-|-
Request formats | JSON
Requires authentication? | No

## Parameters  

Name | Required | Description | Default Value | Example
|-|-|-|-|-|-
userName | required| The created user's username |  | `"SteveRogers1918"` |
pssword | required| The password that will be used to authenticate the user |  | `"bucky4ever"` |

## Example Request
`curl -H "Content-Type: application/json" -d '{"userName" : "SteveRogers1918","pssword" : "bucky4ever"}'  --url 'http://localhost:3000/users'`

## Example Response
After you post succesfully you should get back the created user's information like this:  

`{
    "id": 2,
    "userName": "SteveRogers1918",
    "dateCreated": "2019-05-14T10:01:56.000Z"
}`





# Admins
Method | Path | Token Type | Description | Expected Body Input | Expected Output
|-|-|-|-|-|-
*post* | /admin | Admin | Create new user with Admin privileges | { userName, pssword } | { id, userName, role, dateCreated, deletedAt }
*get* | /users | Admin | Return all users as an array of objects | None | [ { id, userName, dateCreated, deletedAt, role, pssword }, ... ]
*get* | /users/:id | Admin/User | Return a user specified by id | None | { id, userName, dateCreated }
*put* | /users/:id | Admin | Update a user specified by id | At least one or any combination of { userName, deletedAt, role, pssword } | { id, userName, role, dateCreated, deletedAt }
*delete* | /users/:id | Admin/User | Soft delete a user specified by id | None | { id, userName, role, dateCreated, deletedAt }
