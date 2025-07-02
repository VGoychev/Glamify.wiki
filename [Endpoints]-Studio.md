## Get All Service Providers for a Studio
**GET** /api/studios/{studioId}/users/service-providers
#### Description:
This endpoint **fetches a list of all service providers** (e.g., barbers, stylists, etc.) **working at a particular studio**. It returns basic information for each service provider, such as their ID, name, and role.

#### Path parameters

| Name     | Type   | Required | Description                          |
| -------- | ------ | -------- | ------------------------------------ |
| studio_id | string | Yes      | UUID of the studio. |

#### Headers:

| Name          | Type   | Required | Description         |
| ------------- | ------ | -------- | ------------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

#### 200 OK
```json
[
  {
    "id": "string",
    "firstName": "string",
    "lastName": "string",
    "userType": ["serviceProvider"],
    "email": "string",
    "phone": "string",
    "languagesSupport": ["English", "Bulgarian"],
    "socialMedia": {
      "facebook": "string",
      "twitter": "string"
    },
    "isActive": true,
    "isDeleted": false
  },
  {
    "id": "string",
    "firstName": "string",
    "lastName": "string",
    "userType": ["serviceProvider"],
    "email": "string",
    "phone": "string",
    "languagesSupport": ["English"],
    "socialMedia": {},
    "isActive": true,
    "isDeleted": false
  }
]
```

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid Input | You're dumb |
| 401  | Unauthorized | No valid authentication token provided |
| 404  | Studio Not Found | The studio with the given studio_id does not exist |
| 500  | Server Error | Bad things happen sometimes |