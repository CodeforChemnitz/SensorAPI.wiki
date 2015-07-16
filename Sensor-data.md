# API

## Create sensor

The `/sensors/` route is used to create a new sensor. You need to send the `X-Sensor-Version` HTTP header. As payload an `email` field is needed. The `name` field is optional.

```
POST http://data.example.org/sensors/

HTTP/1.1
Host: data.example.org
X-Sensor-Version: 1
Content-Type: text/plain

email:user@example.org
name:My sensor name
```

### Response:

The response contains `apikey` which is the private token which needs to be send in every following request to this sensor to add sensor values. `uuid` is the id of the created sensor.

```
HTTP/1.1 200 Success

apikey:abcdef0123456789
uuid:20b79b2689f8b9716
```

##### Failure

If the provided email address is not registered to any user following response is send.

```
HTTP/1.1 412 Precondition Failed
```

## Add sensor values

The route `/sensors/{uuid}` adds new values to the sensor. The HTTP headers `X-Sensor-Api-Key` and `X-Sensor-Version` are mandatory. The payload is CSV containing the sensor ID as first column, the sensor type ID as second column, and the value of the sensor as third column.

```
POST http://data.example.org/sensors/20b79b2689f8b9716

HTTP/1.1
Host: data.example.org
X-Sensor-Api-Key: abcdef0123456789
X-Sensor-Version: 1
Content-Type: text/csv

1,3,12.5
2,5,123
```