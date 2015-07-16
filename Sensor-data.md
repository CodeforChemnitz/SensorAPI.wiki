# API

## Create sensor

```
POST http://data.example.org/sensors/

HTTP/1.1
Host: data.example.org
X-Sensor-Version: 1
Content-Type: text/plain

email:user@example.org
name:My sensor name
```

Parameter `name` is optional.

Response:

```
apikey:abcdef0123456789
uuid:20b79b2689f8b9716
```

## Add sensor values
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

Payload is CSV data with ID, sensor type ID and value.