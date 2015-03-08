### Topology

![HandsOn Architecture](https://s3-ap-northeast-1.amazonaws.com/hideyypub/handson-architecture.png)


### Parameters

### AWS
* Kinesis Stream Name: jawsdays2015
* S3 Bucket Name: jawsdays2015

#### Sensor Data
* devicename: Name of the device (String)
* timestamp:  Epoch time (String)
* value:      Value sensed by devices (String)

### Message Format

```
{
    "devicename": "<devicename>",
    "timestamp" : "<timestamp>",
    "value"     : "<value>"
```
