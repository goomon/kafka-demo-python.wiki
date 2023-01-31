## Single user

For single user, fetching from topic and data processing are not that hard. Because each topic only has single user record. 
Let's take an example about accelerometer data.
 
| key |                            value(JSON)                           |
|:---:|:----------------------------------------------------------------:|
|  2  | {"timestamp": 1495624128.375, "x": -25.0, y: 4.0, "z": 58.0}     |
|  2  | {"timestamp": 1495624128.750, "x": 28.0, "y": -6.0, "z": 55.0} |
|  2  | {"timestamp": 1495624129.125, "x": -26.0, "y": 4.0, "z": 58.0} |
|  2  | {"timestamp": 1495624129.500, "x": -47.0, "y": 4.0, "z": 43.0} |
|  2  | {"timestamp": 1495624129.875, "x": "-26", "y": "4", "z": "58"}  |
|  -  | - |

* In accordance with the table above, consumers just need to fetch the data without considering aggregation of the `user_id`. 
* Consumers fetch the records based on methodology you want to use such as time-window slicing.
* Without any efforts, you can get a series of data records.

## Multi users

The problem is for multi users case. To help you understand, I give two data tables. It seems like relational database, but you should consider the table as snapshot of stream data in a topic.

* Accelerometer(ACC) data

    | key |                            value(JSON)                           |
    |:---:|:----------------------------------------------------------------:|
    |  3  | {"timestamp": 1495624128.375, "x": -25.0, y: 4.0, "z": 58.0}     |
    |  2  | {"timestamp": 1495437325.40625, "x": 28.0, "y": -6.0, "z": 55.0} |
    |  3  | {"timestamp": 1495624128.40625, "x": -26.0, "y": 4.0, "z": 58.0} |
    |  4  | {"timestamp": 1497342820.40625, "x": -47.0, "y": 4.0, "z": 43.0} |
    |  3  | {"timestamp": 1495624128.4375, "x": "-26", "y": "4", "z": "58"}  |
    |  -  | - |
* Electrodermal activity(EDA) data

    | key |                   value(JSON)                   |
    |:---:|:-----------------------------------------------:|
    |  3  | {"timestamp": 1495624131.25, "value": 2.271016} |
    |  2  | {"timestamp": 1495437329.25, "value": 0.475374} |
    |  4  | {"timestamp": 1495624131.5, "value": 2.276141}  |
    |  3  | {"timestamp": 1495437329.5, "value": 0.475374}  |
    |  2  | {"timestamp": 1497342824.5, "value": 0.15478}   |
    |  -  |                        -                        |

---

* To get a series of type of data for each user, you need to cache or store records temporarily for aggregation.
* High-level processing view might be as follows:
  ![image](https://user-images.githubusercontent.com/122075041/215669317-c2aca48a-3220-41f4-a768-1fe3be1f1201.png)
* If you have another cool and clever solution for this processing issues, feel free to do it and go ahead!


### Reference

To resolve this issue, I simply find some references to help you guys your processing process. Keep in mind! It's not mandatory!
If you have another good idea about this processing issue, absolutely you can apply your own idea!

* [Kafka with Reids](https://www.ibm.com/support/pages/use-redis-cache-mechanism-handle-out-order-kafka-messages-hadoop-dev)
* [Faust: Kafka-python stream processing library](https://faust.readthedocs.io/en/latest/)