## How to consume data from topic?

By using confluent_kafka library, you can easily consume data from topic. You can just follow steps below:

1. Define consumer object
```python
from configparser import ConfigParser
from confluent_kafka import Consumer

config_parser = ConfigParser()
config_parser.read("config/v1.ini")
config = dict(config_parser["default"])
config.update(config_parser["consumer"])
consumer = Consumer(config)
```

2. Subscribe topic
```python
consumer.subscribe(["data"])
```

3. Poll and consume data
```python
try:
    while True:
        msg = consumer.poll(timeout=3)
        if msg is None:
            print("Waiting...")
        elif msg.error():
            print(f"ERROR: {msg.error()}")
        else:
            print(f"Consumes event from topic {msg.topic()}")
except KeyboardInterrupt:
    pass
finally:
    consumer.close()
```

### Reference

~~To resolve this issue, I simply find some references to help your processing process.~~
~~If you have another good idea about this processing issue, absolutely you can apply your own idea!~~

* [Kafka with Reids](https://www.ibm.com/support/pages/use-redis-cache-mechanism-handle-out-order-kafka-messages-hadoop-dev)
* [Faust: Kafka-python stream processing library](https://faust.readthedocs.io/en/latest/)