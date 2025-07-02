### Create an appointment
**POST** /api/appointment
#### Headers:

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

#### Possible Errors:

| Code | Message | Description |
| ------------- | ------------- | ------------- |
| 400 | Invalid input | You're dumb |
