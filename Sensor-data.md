# API

```
POST http://bla.data.de/sensors/20b79b2689f8b9716

HTTP/1.1
Host: bla.data.de
X-Sensor-Api-Key: sdas
X-Sensor-Version: 1
Content-Type: text/csv

1,3,12.5
2,5,123
```

Payload is CSV data with ID, sensor type ID and value.