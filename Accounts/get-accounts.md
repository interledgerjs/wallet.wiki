___
||||||||
|-|-|-|-|-|-|-
*get* | /accounts | Admin | Return all accounts as an array of objects | None | [ { id, name, owner, deletedAt, lastUpdated }, ... ]
___

# GET accounts
Returns all existing accounts in the database as an array of objects.  
Currently no pagination exists for this feature.  

See [GET accounts/:id](https://github.com/interledgerjs/wallet/wiki/get-accounts-id) for returning a single account by its id.  
Additionally see [GET /accounts/?owner=[owner]](https://github.com/interledgerjs/wallet/wiki/get-accounts-owner) to return accounts belonging to a specific owner.

## Restrictions 
- Deleted accounts are ignored
- Can only be used by the admin role
- Balance in accounts are not calculated

## Resource Information
|||
|-|-
Response formats | JSON
Requires authentication? | Yes, admin only

## Example Request
```
curl -X GET \
  http://localhost:3000/accounts \
  -H 'Authorization: Bearer 123testtoken123' \
  -H 'Host: localhost:3000'
```

## Parameters
`owner` can be added as a parameter to get all accounts owner by a specific user's id. For specifics see [get /accounts/?owner=[owner]](https://github.com/interledgerjs/wallet/wiki/get-accounts-owner)

## Example Response
Accounts are returned as an array of objects like this:  

```
[
    {
        "id": 1,
        "name": "Equity",
        "owner": 1,
        "deletedAt": null,
        "lastUpdated": "2019-05-14T10:00:48.000Z"
    },
    {
        "id": 2,
        "name": "infinityglove2",
        "owner": 2,
        "deletedAt": null,
        "lastUpdated": "2019-05-15T09:20:29.000Z"
    },
    {
        "id": 3,
        "name": "hulkSTASH",
        "owner": 3,
        "deletedAt": null,
        "lastUpdated": "2019-05-15T09:20:58.000Z"
    },
    {
        "id": 4,
        "name": "starks401K",
        "owner": 5,
        "deletedAt": null,
        "lastUpdated": "2019-05-15T09:23:42.000Z"
    },
        {
        "id": 5,
        "name": "suitvault",
        "owner": 5,
        "deletedAt": null,
        "lastUpdated": "2019-05-15T09:23:42.000Z"
    }
]
```