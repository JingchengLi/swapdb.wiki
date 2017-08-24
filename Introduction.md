## What is SWAP?
TODO
## Performance
### 测试环境
相同配置服务端、客户机各1台：

CPU: 24 Cores, Intel(R) Xeon(R) CPU E5-2650 v4 @ 2.20GHz

MEM: 251G DDR4

OS: CentOS Linux release 7.3.1611 (Core)

NETWORK CARD: Intel Corporation I350 Gigabit Network Connection (rev 01)

DISK: Intel® SSD DC S3520 Series 1.6T
### 测试接口
set和get
### 测试条件
写入1亿个string类型key, value长度为200, 并且全部转存到ssdb, redis配置aof持久化.

1.	Value为非重复字符, 压缩比为1:2

2.	Value为重复字符, 压缩比为1:16

注: 压缩比为在该key转存到ssdb占用磁盘大小/原生redis中占用内存大小
### 配置参数
ssdb最底层使用的是 RocksDB 做为持久化存储, 冷数据读取的性能主要关心及测试rocksdb以下参数:

Writer: ssdb的写工作线程

Reader: ssdb的读工作线程

Cache_size: ssdb使用的block缓存大小, 存储未压缩数据块

use_direct_reads: ssdb是否使用系统page缓存

cache_index_and_filter_blocks: block索引和bloom filter是否存到block缓存中, 如果是, 则会被数据块置换出去
### ssdb线程数与读写tps及tp指标关系
### 热数据性能对比

![set_get_performance](https://github.com/JRHZRD/swapdb/wiki/images/set_get_performance.png)

|||TPS|TP50|TP90|TP99|TP999|TP100|
| ------| ------| ------| ------ | ------ | ------ | ------ | ------ |
|Ssdb(All cache)|Set|94759.78|1|2|3|12|32|
||Get|92919.53|2|2|2|3|4|
|Pika(16 worker)|Set|129701.69|1|1|1|3|187|
||Get|157903.05|1|1|1|2|21|
|Redis|set|123152.71|1|1|2|2|4|
||get|145201.09|1|1|1|1|4|
|Swap(All hot)|Set|121506.69|1|1|2|2|3|
||Get|144864.55|1|1|1|2|4|

![set_get_pipeline_performance](https://github.com/JRHZRD/swapdb/wiki/images/set_get_pipeline_performance.png)

|pipeline|Pika|Redis|Swap|
| ------| ------| ------| ------ |
|Set|239980.81|350852.5|253164.55|
|Get|363490.97|563126.50|555679|

### 冷热数据混合性能

1亿个key, val长度为200, 1/3数据在redis, 2/3数据在ssdb.
