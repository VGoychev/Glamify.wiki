## Get All Services
**GET**  /api/services
#### Headers:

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

#### 200 OK:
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

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400  | Invalid input | You're dumb |
| 500  | Server error    | Bad things happen sometimes |
***

## Get all services for a studio
**GET** /api/studios/{studio_id}/services
#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| studio_id | string | Yes | UUID of the studio profile

#### 200 OK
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

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Studio not found | No studio exists with the given ID |
***

## Add a new Service to a Studio
**POST** /api/studios/{studio_id}/services
#### Headers:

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
#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Studio not found | No studio exists with the given ID |
***

## Update Service
**PUT** /api/services/{service_id}
#### Headers:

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

#### 200 OK
```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "price": 30.00,
  "studio_id": "string"
}
```

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
| 404 | Service not found | No service found with the given ID |
***

## Delete a Service
**DELETE** /api/services/{service_id}
#### Headers:

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| Content-Type | string | Yes | application/json

#### Path parameters

| Name | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| service_id | string | Yes | UUID of the service

#### 204 No Content:
Service successfully deleted (soft or hard delete based on implementation).

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 404 | Studio not found | No studio exists with the given ID |
***