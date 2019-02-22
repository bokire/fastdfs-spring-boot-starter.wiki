* 配置项前缀：spring.fastdfs
* client 可配属性

| 属性 | 类型 | 默认值 | 说明 |
| ------ | ------ | ------ | ------ |
| charset | String |ISO8859-1 | 字符集 |
| connectTimeout | int | 5 | 连接超时时间，单位：秒 |
| networkTimeout | int | 30 | 网络超时时间，单位：秒 |
| antiStealToken | String | no | 开启防盗链标识，当值为 'true' 或 '1' 或  'yes' 时开启开启防盗链, 不区分大小写 |
| secretKey | String | | 开启防盗链功能时使用的密钥 |
| trackerServer | String | |tracker服务器地址，多个地址用';'隔开， 必填|

* pool 可配属性

| 属性 | 类型 | 默认值 | 说明 |
| ------ | ------ | ------ | ------ |
| maxWaitMillis | long | -1 | 当没有空闲连接时，获取一个对象的最大等待时间。如果这个值小于0，则永不超时，一直等待，直到有空闲对象到来。如果大于0，则等待maxWaitMillis长时间，如果没有空闲对象，将抛出NoSuchElementException异常。默认值是-1；可以根据需要自己调整，单位是毫秒。 |
| minEvictableIdleTimeMillis | long | 1000 * 60 * 30 | 对象最小的空闲时间。如果为小于等于0，最Long的最大值，如果大于0，当空闲的时间大于这个值时，执行移除这个对象操作。默认值是1000L * 60L * 30L;即30分钟。这个参数是强制性的，只要空闲时间超过这个值，就会移除。 |
| softMinEvictableIdleTimeMillis | long | -1 | 对象最小的空间时间，如果小于等于0，取Long的最大值，如果大于0，当对象的空闲时间超过这个值，并且当前空闲对象的数量大于最小空闲数量(minIdle)时，执行移除操作。这个和上面的minEvictableIdleTimeMillis的区别是，它会保留最小的空闲对象数量。而上面的不会，是强制性移除的。默认值是-1 |
| numTestsPerEvictionRun | int | 3 | 检测空闲对象线程每次检测的空闲对象的数量。默认值是3；如果这个值小于0,则每次检测的空闲对象数量等于当前空闲对象数量除以这个值的绝对值，并对结果向上取整。 |
| testOnCreate | boolean | false | 在创建对象时检测对象是否有效，true是，默认值是false。 |
| testOnBorrow| boolean | false | 在从对象池获取对象时是否检测对象有效，true是；默认值是false。 |
| testOnReturn | boolean | false | 在向对象池中归还对象时是否检测对象有效，true是，默认值是false。 |
| testWhileIdle | boolean | false | 在检测空闲对象线程检测到对象不需要移除时，是否检测对象的有效性。true是，默认值是false。 |
| timeBetweenEvictionRunsMillis | long | -1 | 空闲对象检测线程的执行周期，即多长时候执行一次空闲对象检测。单位是毫秒数。如果小于等于0，则不执行检测线程。默认值是-1。|
| blockWhenExhausted | boolean | true| 当对象池没有空闲对象时，新的获取对象的请求是否阻塞。true阻塞。默认值是true。 |
| maxTotal | int | 8 | 对象池中管理的最多对象个数。 |
| maxIdle | int | 8 | 对象池中最大的空闲对象个数。 |
| minIdle | int | 0 | 对象池中最小的空闲对象个数。 |

* application.properties配置样例:

```properties
spring.fastdfs.client.charset=UTF-8
spring.fastdfs.client.trackerServer=127.0.0.1:22122

spring.fastdfs.pool.testOnBorrow=true
```

* application.yaml配置样例:

```yaml
spring:
  fastdfs:
    client:
      charset: UTF-8
      trackerServer: 127.0.0.1:22122
    pool:
      testOnBorrow: true
```