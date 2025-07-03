## User
### Get all users
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/users  

**Headers:** 

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

**200 OK**  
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

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid Input | You're dumb |
| 401  | Unauthorized | No valid authentication token provided. |
| 500  | Server Error | Bad things happen sometimes |
***


### Get a User by ID
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/users/{user_id}  

**Headers:**  

| Name          | Type   | Required | Description         |
| ------------- | ------ | -------- | ------------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

#### Path parameters

| Name   | Type   | Required | Description                       |
| ------ | ------ | -------- | --------------------------------- |
| user_id | string | Yes      | The UUID of the user |

**200 OK**  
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

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid Input | You're dumb |
| 401  | Unauthorized    | No valid authentication token provided |
| 404  | User Not Found  | The user with the specified ID was not found |
| 500  | Server Error    | Bad things happen sometimes |
***

### Get all users for a Studio
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/studios/{studio_id}/users  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

#### Path parameters

| Name     | Type   | Required | Description        |
| -------- | ------ | -------- | ------------------ |
| studioId | string | Yes      | UUID of the studio |

**200 OK**  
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

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid input | You're dumb |
| 401  | Unauthorized      | Missing or invalid access token |
| 404  | Studio not found  | No studio with the provided ID exists |
| 500  | Server Error      | Bad things happen sometimes |
***

### Get All Service Providers for a Studio
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/studios/{studioId}/users/service-providers
#### Description:
This endpoint **fetches a list of all service providers** (e.g., barbers, stylists, etc.) **working at a particular studio**. It returns basic information for each service provider, such as their ID, name, and role.

#### Path parameters

| Name     | Type   | Required | Description                          |
| -------- | ------ | -------- | ------------------------------------ |
| studio_id | string | Yes      | UUID of the studio. |

**Headers:**  

| Name          | Type   | Required | Description         |
| ------------- | ------ | -------- | ------------------- |
| Authorization | string | Yes      | Bearer access token |
| Content-Type  | string | Yes      | application/json    |

**200 OK**  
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

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid Input | You're dumb |
| 401  | Unauthorized | No valid authentication token provided |
| 404  | Studio Not Found | The studio with the given studio_id does not exist |
| 500  | Server Error | Bad things happen sometimes |
***

### Register a User (Client)
![POST](https://img.shields.io/badge/POST-orange)  /api/users/register  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "email": "string",
  "password": "string",
  "firstName": "string",
  "lastName": "string",
  "phone": "string"
}
```

#### 201 Created
```json
{
  "id": "string",
  "email": "string",
  "firstName": "string",
  "lastName": "string",
  "phone": "string",
  "userType": ["client"]
  "languagesSupport": [],
  "socialMedia": {},
  "isActive": false,
  "registerDateTime": "2025-05-04T14:32:00Z"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 409 | Username or email already exists | Not unique |
| 422 | Weak Password | Password must be 8–30 characters |
| 500 | Server Error | Bad things happen sometimes |
***

### Login a User (Client)
![POST](https://img.shields.io/badge/POST-orange)  /api/users/login 

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |

#### Body parameters
```json
{
  "email": "string",
  "password": "string"
}
```

**200 OK**  
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "string",
    "email": "string",
    "userType": ["client"],
    "isActive": true,
    "lastLoginDateTime": "2025-05-04T14:40:00Z"
  }
}
```

#### Passible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 401 | Unauthorised | Invalid credentials |
| 500 | Server Error | Bad things happen sometimes |

## Studio
### Get All studios (with filters)
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/studios  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

#### 201 Created
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
***

### Get studio information
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/studios/{studioId} 

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

#### 201 Created
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |

## Service
### Get All Services
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/services 

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Query Parameters (optional):

| Name     | Type   | Required | Description                  |
| -------- | ------ | -------- | ---------------------------- |
| studio_id | UUID   | No       | Filter by studio ID          |
| name     | string | No       | Search services by name      |
| minPrice | number | No       | Filter services by min price |
| maxPrice | number | No       | Filter services by max price |

**200 OK**  
```json
[
  {
    "id": "string",
    "name": "string",
    "description": "string",
    "price": 25.00,
    "studio_id": "string"
  },
  {
    "id": "string",
    "name": "string",
    "description": "string",
    "price": 15.00,
    "studio_id": "string"
  }
]
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid input | You're dumb |
| 500  | Server error    | Bad things happen sometimes |
***

### Get all services for a studio
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/studios/{studio_id}/services 

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| studio_id | string | Yes | UUID of the studio profile

**200 OK**  
```json
[
  {
    "id": "string",
    "name": "string",
    "description": "string",
    "price": 25.00
  },
  {
    "id": "string",
    "name": "string",
    "description": "string",
    "price": 15.00
  }
]
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Studio not found | No studio exists with the given ID |
***

### Add a new Service to a Studio
![POST](https://img.shields.io/badge/POST-orange)  /api/studios/{studio_id}/services  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| studio_id | string | Yes | UUID of the studio profile

#### Body parameters
```json
{
  "name": "string",
  "description": "string",
  "price": 25.00
}
```

#### 201 Created
```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "price": 25.00,
  "studio_id": "string"
}
```
**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Studio not found | No studio exists with the given ID |
***

### Update Service
![PUT](https://img.shields.io/badge/PUT-blue)  /api/services/{service_id}  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| service_id | string | Yes | UUID of the service

#### Body parameters
```json
{
  "name": "string",
  "description": "string",
  "price": 30.00
}
```

**200 OK**  
```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "price": 30.00,
  "studio_id": "string"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Service not found | No service found with the given ID |
***

### Delete a Service
![DELETE](https://img.shields.io/badge/DELETE-red)  /api/services/{service_id} 

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| service_id | string | Yes | UUID of the service

#### 204 No Content:
Service successfully deleted (soft or hard delete based on implementation).

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 404 | Studio not found | No studio exists with the given ID |
***

## Appointment
### Create an appointment
![POST](https://img.shields.io/badge/POST-orange)  /api/appointment   

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

#### 201 Created
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |

## Picture
### Add pictures for studio
![POST](https://img.shields.io/badge/POST-orange)  /api/pictures/{studioId}   

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

#### 201 Created
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |

***

### Add profile picture
![POST](https://img.shields.io/badge/POST-orange)  /api/pictures/profile  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

#### 201 Created
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |

***

### Get pictures for studio
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/pictures/{studioId}  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Body parameters
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

#### 201 Created
```json
{
  "user_id": "string",
  "provider_id": "string",
  "service_id": "string",
  "start_time": "2025-05-03T15:00:00Z",
  "notes": "Optional notes for the barber"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |

## Ratings & Reviews
### Rate a Service Provider
![POST](https://img.shields.io/badge/POST-orange)  /api/ratings/providers
#### Description:

Allows a user to **submit a rating and comment for a provider(barber/nails artist/etc.)** they had an appointment with.

- Only users who had an appointment with the provider **within the last 48 hours** can submit a rating.

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |
| Authorization | string | Yes | token for authentication (JWS) |

#### Body parameters
```json
{
  "provider_id": "string",
  "rating": 5.0,
  "comment": "string"
}
```

#### 201 Created
```json
{
  "provider_id": "string",
  "user_id": "string",
  "rating": 5.0,
  "comment": "string",
  "creation_date_time": "2025-05-04T16:00:00Z"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 403 | Rating window expired | Appointment is older than 48 hours |
| 409 | Already rated | User already rated this provider |
| 404 | Provider not found | provider_id does not exist |
| 401 | Unauthorized| Token is missing or invalid |
***

### Rate a Studio
![POST](https://img.shields.io/badge/POST-orange)  /api/ratings/studios
#### Description:

Allows a user to **submit a rating and comment** for a studio they've visited.

- The user must have had an appointment at the studio **within the last 48 hours**.

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |
| Authorization | string | Yes | token for authentication (JWS) |

#### Body parameters
```json
{
  "studio_id": "string",
  "rating": 4.0,
  "comment": "string"
}
```

#### 201 Created
```json
{
  "studio_id": "string",
  "user_id": "string",
  "rating": 4.0,
  "comment": "string",
  "creation_date_time": "2025-05-04T16:05:00Z"
}
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 403 | Rating window expired | Appointment is older than 48 hours |
| 409 | Already rated | User already rated this studio |
| 404 | Studio not found | studio_id does not exist |
| 401 | Unauthorized| Token is missing or invalid |
***

### Get all ratings for a service provider
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/ratings/providers/{provider_id}

Retrieve all ratings and comments left for a specific provider(barber/nail artist/etc.).

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |
| Authorization | string | No | token for authentication (JWS) |

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| provider_id | string | Yes | id of the provider profile |

**200 OK**  
```json
[
  {
    "user_id": "string",
    "rating": 5.0,
    "comment": "string",
    "creation_date_time": "2025-05-04T12:00:00Z"
  },
  {
    "user_id": "string",
    "rating": 4.0,
    "comment": "string",
    "creation_date_time": "2025-05-03T17:30:00Z"
  }
]
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Provider not found | No provider exists with the given ID |
***

### Get all ratings for a studio
![GET](https://img.shields.io/badge/GET-brightgreen)  /api/ratings/studios/{studio_id}  

**Headers:**  

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |
| Authorization | string | No | token for authentication (JWS) |

#### Path parameters
| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| studio_id | string | Yes | id of the studio profile |

**200 OK**  
```json
[
  {
    "userId": "string",
    "rating": 5.0,
    "comment": "string",
    "createdAt": "2025-05-04T14:00:00Z"
  },
  {
    "userId": "string",
    "rating": 4.0,
    "comment": "string",
    "createdAt": "2025-05-03T16:45:00Z"
  }
]
```

**Possible Errors:**  

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Studio not found | No studio exists with the given ID |
***