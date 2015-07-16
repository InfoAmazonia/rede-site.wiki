
## Sensors

### Register a sensor

```
POST /api/v1/sensors
```

**[Authentication] required**

#### Input

 - `name`: _string_ Sensor identification name 
 - `latitude`: _number_ Sensor location latitude
 - `longitude`: _number_ Sensor location longitude

#### Response

Status codes:
 - `201` Created successfully
 - `400` Bad request
 - `401` Unauthorized

On success, returns the created [sensor](#response-4)

### Update a sensor

```
PUT /api/v1/sensors/:id
```

**[Authentication] required**

#### Input

 - `name`: _string_ Sensor identification name 
 - `latitude`: _number_ Sensor location latitude
 - `longitude`: _number_ Sensor location longitude

#### Response

Status codes:
 - `200` Ok
 - `400` Bad request
 - `401` Unauthorized
 - `404` Not found

On success, returns the updated [sensor](#response-4)

### Delete a sensor
**Warning: deletes a sensor and all of its readings** 

```
DELETE /api/v1/sensors/:id
```

**[Authentication] required**

#### Response

Status codes:
 - `204` Sensor deleted successfully
 - `401` Unauthorized
 - `404` Not found

### List sensors

```
GET /api/v1/sensors
```

### Input filter parameters

 - `per_page`: _number_ default: 10. maximum: 20 (optional)
 - `page`: _number_ (optional)

#### Response

Status codes:
 - `200` Ok
 - `400` Bad request

Response body:
 - `count` _int_
 - `page` _int_
 - `data` _[[sensor](#response-4)]_

Response body example:

```json
{
  "count": 32,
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

## Sensor readings

### Register a reading

```
POST /api/v1/readings
```

**[Authentication] required**

#### Input

 - `sensor_id`: _int_ Reader sensor identifier
 - `timestamp`: _string_ [ISO 8601] formatted string 
 - `water_temp`: _number_ Water temperature in [celsius]
 - `luminosity`: **To be defined**
 - `water_conductivity`: **To be defined**
 - `turbidity`: **To be defined**
 - `ph`: _number_
 - `orp`: **To be defined**
 - `acceleration`: **To be defined**
 - `barometric_pressure`: **To be defined**

#### Response

Status codes:
 - `201` Created successfully
 - `400` Bad request
 - `401` Unauthorized

On success, returns the created [reading](#response-7)

### Delete a reading

```
DELETE /api/v1/readings/:id
```

**[Authentication] required**

#### Response

Status codes:
 - `204` Reading deleted successfully
 - `401` Unauthorized
 - `404` Not found

### List sensor readings

```
GET /api/v1/readings
```
#### Input

 - `sensor_id` _int_ (optional)
 - `since_date` _string ([ISO 8601])_ (optional)
 - `max_date` _string ([ISO 8601])_ (optional)
 - `count` _int_ default: 20 maximum: 100 (optional)
 - `since_id` _int_ (optional)
 - `max_id` _int_ (optional)

#### Response

Status codes:
 - `200` Ok
 - `400` Bad request

Response body:

 - data _array of [reading](#response-7)_

Response body example:

```json
{
  "data": [
    {
      "id": 2,
      "sensor_id": 59,
      "timestamp": "2015-03-01T13:00:00Z",
      "water_temp": 22,
      "luminosity": null,
      "water_conductivity": null,
      "turbidity": null,
      "ph": 4,
      "orp": null,
      "acceleration": null,
      "barometric_pressure": null
    },
    ...
  ]
}
```

### Retrieve a reading

```
GET /api/v1/readings/:id
```

#### Response

Object containing reading data

Response body:

 - `id`: _int_
 - `sensor_id`: _int_ Reader sensor identifier
 - `timestamp`: _string_ [ISO 8601] formatted string 
 - `water_temp`: _number_ Water temperature in [celsius]
 - `luminosity`: **To be defined**
 - `water_conductivity`: **To be defined**
 - `turbidity`: **To be defined**
 - `ph`: _number_
 - `orp`: **To be defined**
 - `acceleration`: **To be defined**
 - `barometric_pressure`: **To be defined**

Response body example:

```json
{
  "id": 2,
  "sensor_id": 59,
  "timestamp": "2015-03-01T13:00:00Z",
  "water_temp": 22,
  "luminosity": null,
  "water_conductivity": null,
  "turbidity": null,
  "ph": 4,
  "orp": null,
  "acceleration": null,
  "barometric_pressure": null
}
```

## Authentication

If you are a registered user you will receive an API Key to manage your sensors and readings. For an authenticated request you must include in your request the parameter `api_key`, the value being the key sent to you.

[ISO 8601]: http://en.wikipedia.org/wiki/ISO_8601
[celsius]: http://en.wikipedia.org/wiki/Celsius
[Authentication]: #authentication