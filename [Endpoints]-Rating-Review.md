### Rate a Service Provider
**POST** /api/ratings/providers
#### Description:

Allows a user to **submit a rating and comment for a provider(barber/nails artist/etc.)** they had an appointment with.

- Only users who had an appointment with the provider **within the last 48 hours** can submit a rating.

#### Headers:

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

#### Possible errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 403 | Rating window expired | Appointment is older than 48 hours |
| 409 | Already rated | User already rated this provider |
| 404 | Provider not found | provider_id does not exist |
| 401 | Unauthorized| Token is missing or invalid |
***

### Rate a Studio
**POST** /api/ratings/studios
#### Description:

Allows a user to **submit a rating and comment** for a studio they've visited.

- The user must have had an appointment at the studio **within the last 48 hours**.

#### Headers:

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

#### Possible errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 403 | Rating window expired | Appointment is older than 48 hours |
| 409 | Already rated | User already rated this studio |
| 404 | Studio not found | studio_id does not exist |
| 401 | Unauthorized| Token is missing or invalid |
***

### Get all ratings for a service provider
**GET** /api/ratings/providers/{provider_id}

Retrieve all ratings and comments left for a specific provider(barber/nail artist/etc.).

#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |
| Authorization | string | No | token for authentication (JWS) |

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| provider_id | string | Yes | id of the provider profile |

#### 200 OK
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

#### Possible errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Provider not found | No provider exists with the given ID |
***

### Get all ratings for a studio
**GET** /api/ratings/studios/{studio_id}
#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json |
| Authorization | string | No | token for authentication (JWS) |

#### Path parameters
| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| studio_id | string | Yes | id of the studio profile |

#### 200 OK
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

#### Possible errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Studio not found | No studio exists with the given ID |