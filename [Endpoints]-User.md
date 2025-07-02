### Get all users
**GET** /api/users
#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

#### 200 OK
```json
[
  {
    "id": "string",
    "email": "string",
    "firstName": "string",
    "lastName": "string",
    "phone": "string",
    "userType": ["client"],
    "languagesSupport": [],
    "socialMedia": {},
    "isActive": true,
    "isDeleted": false,
    "registerDateTime": "2025-05-04T14:32:00Z",
    "lastLoginDateTime": "2025-05-05T10:00:00Z"
  },
  {
    "id": "string",
    "email": "string",
    "firstName": "string",
    "lastName": "string",
    "phone": "string",
    "userType": ["barber"],
    "languagesSupport": [],
    "socialMedia": {},
    "isActive": true,
    "isDeleted": false,
    "registerDateTime": "2025-05-01T08:00:00Z",
    "lastLoginDateTime": "2025-05-05T10:00:00Z"
  }
]
```

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid Input | You're dumb |
| 401  | Unauthorized | No valid authentication token provided. |
| 500  | Server Error | Bad things happen sometimes |
***


### Get a User by ID
**GET** /api/users/{user_id}
#### Headers:

| Name          | Type   | Required | Description         |
| ------------- | ------ | -------- | ------------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

#### Path parameters

| Name   | Type   | Required | Description                       |
| ------ | ------ | -------- | --------------------------------- |
| user_id | string | Yes      | The UUID of the user |

#### 200 OK
```json
{
  "id": "string",
  "email": "string",
  "firstName": "string",
  "lastName": "string",
  "phone": "string",
  "userType": ["client", "barber"],
  "languagesSupport": ["English", "Bulgarian"],
  "socialMedia": {
    "facebook": "string",
    "instagram": "string"
  },
  "isActive": false,
  "isDeleted": false,
  "registerDateTime": "2025-05-04T14:32:00Z",
  "lastLoginDateTime": "2025-05-05T10:00:00Z"
}
```

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid Input | You're dumb |
| 401  | Unauthorized    | No valid authentication token provided |
| 404  | User Not Found  | The user with the specified ID was not found |
| 500  | Server Error    | Bad things happen sometimes |
***

### Get all users for a Studio
**GET** /api/studios/{studio_id}/users
#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

#### Path parameters

| Name     | Type   | Required | Description        |
| -------- | ------ | -------- | ------------------ |
| studioId | string | Yes      | UUID of the studio |

#### 200 OK
```json
[
  {
    "id": "string",
    "email": "string",
    "username": "string",
    "firstName": "string",
    "lastName": "string",
    "phone": "string",
    "userType": ["client"],
    "isActive": true
  },
  {
    "id": "string",
    "email": "string",
    "username": "string",
    "firstName": "string",
    "lastName": "string",
    "phone": "string",
    "userType": ["serviceProvider"],
    "isActive": true
  }
]
```

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid input | You're dumb |
| 401  | Unauthorized      | Missing or invalid access token |
| 404  | Studio not found  | No studio with the provided ID exists |
| 500  | Server Error      | Bad things happen sometimes |