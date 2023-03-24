Welcome to the mongo-shake wiki!

We highly recommend reading [FAQ document](https://github.com/aliyun/mongo-shake/wiki/FAQ) before using MongoShake.
Please visit detailed architecture documents including [english version](https://github.com/aliyun/mongo-shake/wiki/MongoShake-Detailed-Documentation) and [chinese version](https://yq.aliyun.com/articles/603329).<br>

## First usage:
* [第一次使用，如何进行配置和运行？](https://github.com/alibaba/MongoShake/wiki/%E7%AC%AC%E4%B8%80%E6%AC%A1%E4%BD%BF%E7%94%A8%EF%BC%8C%E5%A6%82%E4%BD%95%E8%BF%9B%E8%A1%8C%E9%85%8D%E7%BD%AE%EF%BC%9F)（[english tutorial](https://github.com/alibaba/MongoShake/wiki/tutorial-about-how-to-set-up)）<br>
* [配置模板 - 常见场景配置参数](https://github.com/alibaba/MongoShake/wiki/%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5%E2%80%94%E2%80%94%E5%B8%B8%E8%A7%81%E5%9C%BA%E6%99%AF%E9%85%8D%E7%BD%AE)<br><br>
*  FAQ：<br>
&emsp;&emsp;[english FAQ](https://github.com/aliyun/mongo-shake/wiki/FAQ)；<br>
&emsp;&emsp;[常见问题&FAQ](https://github.com/alibaba/MongoShake/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98&FAQ) <= 如果有问题，强烈建议先看这个！！
*  introduction: <br>
&emsp;&emsp;[english document](https://github.com/aliyun/mongo-shake/wiki/MongoShake-Detailed-Documentation)；<br>
&emsp;&emsp;[中文文档(原理介绍)](https://yq.aliyun.com/articles/603329)<br>
*  tutorial：<br>
&emsp;&emsp;[如何自己编译代码](https://github.com/alibaba/MongoShake/wiki/%E5%A6%82%E6%9E%9C%E6%88%91%E6%83%B3%E8%87%AA%E5%B7%B1%E7%BC%96%E8%AF%91%E4%BB%A3%E7%A0%81%EF%BC%8C%E6%88%91%E8%AF%A5%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9C)<br>
&emsp;&emsp;[配置参数详细说明](https://github.com/alibaba/MongoShake/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E)<br>
&emsp;&emsp;[内部监控 - 性能调优方法](https://github.com/alibaba/MongoShake/wiki/%E5%A6%82%E4%BD%95%E7%9B%91%E6%8E%A7%E5%92%8C%E7%AE%A1%E7%90%86MongoShake%E7%9A%84%E8%BF%90%E8%A1%8C%E7%8A%B6%E6%80%81%EF%BC%9F)<br>
*  阿里云：<br>
&emsp;&emsp;[使用MongoShake实现MongoDB副本集间的单向同步](https://github.com/alibaba/MongoShake/wiki/%E4%BD%BF%E7%94%A8MongoShake%E5%AE%9E%E7%8E%B0MongoDB%E5%89%AF%E6%9C%AC%E9%9B%86%E9%97%B4%E7%9A%84%E5%8D%95%E5%90%91%E5%90%8C%E6%AD%A5)<br>
&emsp;&emsp;[使用MongoShake实现MongoDB实例间的延迟同步](https://github.com/alibaba/MongoShake/wiki/%E4%BD%BF%E7%94%A8MongoShake%E5%AE%9E%E7%8E%B0MongoDB%E5%AE%9E%E4%BE%8B%E9%97%B4%E7%9A%84%E5%BB%B6%E8%BF%9F%E5%90%8C%E6%AD%A5)<br>

## Details
*  [全量迁移功能](https://github.com/alibaba/MongoShake/wiki/%E5%85%A8%E9%87%8F%E8%BF%81%E7%A7%BB%E5%8A%9F%E8%83%BD)
*  [目的表更名功能](https://github.com/alibaba/MongoShake/wiki/%E7%9B%AE%E7%9A%84%E8%A1%A8%E6%9B%B4%E5%90%8D%E5%8A%9F%E8%83%BD)
*  [DDL实现机制](https://github.com/alibaba/MongoShake/wiki/DDL%E5%90%8C%E6%AD%A5)
*  [Performance test document](https://github.com/aliyun/mongo-shake/wiki/MongoShake-Performance-Document)
*  [如何使用kafka-tcp-rpc等异步通道进行数据的发送和消费](https://github.com/alibaba/MongoShake/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8kafka-tcp-rpc-file%E7%AD%89%E5%BC%82%E6%AD%A5%E9%80%9A%E9%81%93%E8%BF%9B%E8%A1%8C%E6%95%B0%E6%8D%AE%E7%9A%84%E5%8F%91%E9%80%81%E5%92%8C%E6%B6%88%E8%B4%B9)
* [oplog各字段的解析](https://github.com/alibaba/MongoShake/wiki/oplog%E5%90%84%E5%AD%97%E6%AE%B5%E7%9A%84%E8%A7%A3%E6%9E%90)
* [如何定位MongoShake的性能问题](https://github.com/alibaba/MongoShake/wiki/%E5%A6%82%E4%BD%95%E5%AE%9A%E4%BD%8DMongoShake%E7%9A%84%E6%80%A7%E8%83%BD%E9%97%AE%E9%A2%98)

## Others:
*  部分场景实践介绍<br>
&emsp;&emsp;[部分实践场景介绍](https://github.com/alibaba/MongoShake/wiki/%E9%83%A8%E5%88%86%E5%AE%9E%E8%B7%B5%E5%9C%BA%E6%99%AF%E4%BB%8B%E7%BB%8D)<br>
&emsp;&emsp;[Practices Scenarios](https://github.com/alibaba/MongoShake/wiki/Best-Practices)

## Version introduction:
*  [v2.2版本（废弃）](https://github.com/alibaba/MongoShake/wiki/v2.2%E7%89%88%E6%9C%AC%E6%94%AF%E6%8C%81oplog%E6%A8%A1%E5%BC%8F%E4%B8%8D%E5%85%B3%E9%97%ADbalancer%EF%BC%88%E5%BA%9F%E5%BC%83%EF%BC%89)
*  [v2.4版本对接change stream架构设计](https://github.com/alibaba/MongoShake/wiki/v2.4%E7%89%88%E6%9C%AC%E5%AF%B9%E6%8E%A5change-stream%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1)
*  [v2.4.6增加延迟同步功能](https://github.com/alibaba/MongoShake/wiki/v2.4.6%E7%89%88%E6%9C%AC%E5%A2%9E%E5%8A%A0%E5%BB%B6%E8%BF%9F%E5%90%8C%E6%AD%A5%E5%8A%9F%E8%83%BD)
*  [v2.4.7增加退出位点以及全量并发拉取](https://github.com/alibaba/MongoShake/wiki/2.4.7%E5%A2%9E%E5%8A%A0%E9%80%80%E5%87%BA%E4%BD%8D%E7%82%B9%E4%BB%A5%E5%8F%8A%E5%85%A8%E9%87%8F%E5%B9%B6%E5%8F%91%E6%8B%89%E5%8F%96)
*  [v2.4.12增加incr_sync.shard_by_object_id_whitelist参数解决没有唯一索引情况下的单表倾斜问题](https://github.com/alibaba/MongoShake/wiki/v2.4.12-%E5%A2%9E%E5%8A%A0incr_sync.shard_by_object_id_whitelist%E5%8F%82%E6%95%B0%E8%A7%A3%E5%86%B3%E6%B2%A1%E6%9C%89%E5%94%AF%E4%B8%80%E7%B4%A2%E5%BC%95%E6%83%85%E5%86%B5%E4%B8%8B%E7%9A%84%E5%8D%95%E8%A1%A8%E5%80%BE%E6%96%9C%E9%97%AE%E9%A2%98)
*  [v2.4.21优化kafka写入性能和写入格式](https://github.com/alibaba/MongoShake/wiki/v2.4.21%E4%BC%98%E5%8C%96kafka%E5%86%99%E5%85%A5%E6%80%A7%E8%83%BD%E5%92%8C%E5%86%99%E5%85%A5%E6%A0%BC%E5%BC%8F)
*  [v2.6.4优化全量多线程拉取](https://github.com/alibaba/MongoShake/wiki/v2.6.4%E4%BC%98%E5%8C%96%E5%85%A8%E9%87%8F%E5%A4%9A%E7%BA%BF%E7%A8%8B%E6%8B%89%E5%8F%96)