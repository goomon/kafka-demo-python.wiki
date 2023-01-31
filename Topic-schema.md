## Topic schema

* Producers publish each record by JSON type.
* Record schema always included `user_id` and `timestamp`.
* According to data type, each message can have domain specific fields.

### Sensor data schema

* Accelerometer(ACC)
  ```json
    {
      "user_id": 2,
      "timestamp": 1495437325.03125,
      "x": 29.0,
      "y": -6.0,
      "z": 55.0
    }
    ```
* Electrodermal activity(EDA), Heart rate(HR), etc
  ```json
    {
      "user_id": 2,
      "timestamp": 1495437325.25,
      "value": 0.0
    }
    ```



