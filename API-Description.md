## Sensor

### Register a sensor

```
POST /api/v1/sensors
```

**Authentication required**

#### Input

 - `name`: _string_ Sensor identification name 
 - `latitude`: _number_ Sensor location latitude
 - `longitude`: _number_ Sensor location longitude

#### Response

Status codes:
 - `201` Created successfully
 - `400` Bad request
 - `401` Unauthorized

### List sensors

```
GET /api/v1/sensors
```

### Input filter parameters

 - `perPage`: _number_ default: 10. maximum: 20 (optional)
 - `page`: _number_ (optional)

#### Response

Status codes:
 - 200 Ok
 - 401 Bad request

Response body:
 - sensorsCount (int)
 - page (int)
 - data (array of [sensor](#response-2))

Response body example:

```json
{
  "sensorsCount": 32,
  "page": 1,
  "data": [
    {
      "id": 1,
      "name": "Belterra #1",
      "location": [-3.53198127, -10.3964720]
    },
    ...
  ]
}
```

### Retrieve a sensor

```
GET /api/v1/sensors/:id
```

#### Response

Object containing sensor data

Response body:
 - `id` _int_
 - `name` _string_
 - `location` _[lon, lat]_ pair of location coordinates

Response body example:

```json
{
  "id": 1,
  "name": "Belterra #1",
  "location": [-3.53198127, -10.3964720]
}
```