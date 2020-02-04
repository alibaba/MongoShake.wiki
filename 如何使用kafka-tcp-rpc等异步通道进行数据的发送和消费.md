本文介绍如何使用MongoShake把数据推到kafka以及从kafka里面消费数据。

在配置文件中tunnel相关的参数采用下面配置可以使得数据写入到kafka：
```
tunnel = kafka
tunnel.address = topic_test@127.0.0.1:9092
tunnel.message = raw #在2.2.1版本中开始支持
```
其中`tunnel.address`表示kafka的地址，`@`前面的是topic，`tunnel.message`表示数据封装的类型，从v2.2.1版本开始支持，共有如下三种类型：
* raw。默认类型，采用聚合模式写入，一条kafka message里面包括多条oplog，如下图所示。用户如果消费需要先拆解头部字段，然后再是body。考虑到用户处理比较复杂，我们从v1.4版本开始提供了receiver，用户可以用receiver对接，从kafka消费数据并解析。receiver里面我们给了示例代码，用户可以参考[wiki](https://github.com/alibaba/MongoShake/wiki/FAQ#q-how-to-connect-to-different-tunnel-except-direct)的说明，对照receiver代码进行修改。
![kafka_raw](https://github.com/alibaba/MongoShake/blob/improve-2.2.1/resources/kafka_raw.png)<br>
* json。消息为json格式。考虑到用户可能不熟悉golang语言，加上开发receiver的复杂度，我们从v2.2.1开始提供了json格式，每条kafka message就是一条原生的json格式的oplog，用户**不需要**采用receiver进行对接，而可以直接对接kafka进行消费，消费后以json格式进行解析。
* bson。消息为bson格式。每条kafka message就是一条原生的bson格式的oplog，同样可以直接对接kafka进行消费，消费后以son格式进行解析。

### 总结
raw格式能够最大程度的提高性能，但是需要用户有额外部署receiver的成本。json和bson格式能够降低用户部署成本，直接对接kafka即可消费，相对于raw来说，带来的性能损耗对于大部分用户是能够接受的。