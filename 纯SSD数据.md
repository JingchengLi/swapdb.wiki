## 测试环境
_相同配置服务端、客户机各1台：_

    CPU: 24 Cores, Intel(R) Xeon(R) CPU E5-2650 v4 @ 2.20GHz

    MEM: 251G DDR4

    OS: CentOS Linux release 7.3.1611 (Core)

    NETWORK CARD: Intel Corporation I350 Gigabit Network Connection (rev 01)

    DISK: Intel® SSD DC S3520 Series 1.6T

## 测试接口
_set和get_

## 测试条件
_写入1亿个string类型key, value长度为200, 并且全部转存到ssdb, redis配置aof持久化._

_1.  Value为非重复字符, 压缩比为1:2_

_2.  Value为重复字符, 压缩比为1:16_

_注: 压缩比为在该key转存到ssdb占用磁盘大小/原生redis中占用内存大小, 主要为了展示出不同数据对读写性能有一定影响._

## 配置参数
_swap中ssdb最底层采用的是 RocksDB 做为持久化存储, 冷数据读取的性能主要关心及测试rocksdb以下参数:_

    Writer: ssdb的写工作线程

    Reader: ssdb的读工作线程

    Cache_size: ssdb使用的block缓存大小, 存储未压缩数据块

    use_direct_reads: ssdb是否使用系统page缓存

    cache_index_and_filter_blocks: block索引和bloom filter是否存到block缓存中, 如果是, 则会被数据块置换出去

## ssdb线程数与读写tps及tp指标关系

![com_ratio_1_2_writers](https://github.com/JRHZRD/swapdb/wiki/images/com_ratio_1_2_writers.png)

### 压缩比1:2  不同写线程部分测试数据

writers|TPS|TP50|TP90|TP99|TP999|TP100
|-|-|-|-|-|-|-|
1|3789.14|26|34|36|37|45
5|15166.22|7|8|8|9|29
8|23229.88|5|5|6|7|33
12|33573.95|3|4|5|6|38
20|47294.74|2|3|4|5|43
27|50983.99|2|3|4|6|64
30|52812.25|2|3|4|6|108

![com_ratio_1_2_readers](https://github.com/JRHZRD/swapdb/wiki/images/com_ratio_1_2_readers.png)

### 压缩比1:2  不同读线程部分测试数据

readers|TPS|TP50|TP90|TP99|TP999|TP100
|-|-|-|-|-|-|-|
1|4328.67|24|25|25|26|32
5|17900.29|6|6|7|7|8
8|28914.27|4|4|5|6|8
12|39252.63|3|3|4|5|7
20|60302.72|2|3|4|5|10
27|64968.81|2|2|3|4|12
30|63215.12|2|3|3|4|16

![com_ratio_1_16_writers](https://github.com/JRHZRD/swapdb/wiki/images/com_ratio_1_16_writers.png)

### 压缩比1:16  不同写线程部分测试数据

writers|TPS|TP50|TP90|TP99|TP999|TP100
|-|-|-|-|-|-|-|
1|6911.71|15|16|18|21|212
5|25000|4|5|5|7|21
8|40356.75|3|3|4|5|75
12|50934.65|2|3|4|5|75
20|59010.98|2|3|4|5|96
27|66058.93|2|2|4|6|77
30|64086.13|2|2|3|5|85

![com_ratio_1_16_readers](https://github.com/JRHZRD/swapdb/wiki/images/com_ratio_1_16_readers.png)

### 压缩比1:16  不同读线程部分测试数据

readers|TPS|TP50|TP90|TP99|TP999|TP100
|-|-|-|-|-|-|-|
1|9816.63|11|11|13|15|49
5|38408.36|3|3|3|4|5
8|57517.54|2|3|3|4|6
12|74338.39|2|2|3|4|8
20|69812.9|2|2|3|4|11
27|71133.88|2|2|3|4|17
30|69309.67|2|2|3|4|14

> 小结: 实际中写性能需求比读性能小, 推荐设置writer 8, reader 12.

## 无缓存IO读写的性能
_设置use_direct_reads为yes, block cache size为16M, 读数据直接访问硬盘._

### 压缩比1:2  直接读取IO性能

||Threads|TPS|TP50|TP90|TP99|TP999|TP100|IOPS(M/s)
|-|-|-|-|-|-|-|-|-|
Set|4|4635.68||||||190
Get|6|7048.49||||||280
Set|8|8270.00|12|13|13|36|206|320
Get|12|9651.02|11|11|12|13|14|380
Set|16|10129.14||||||400
Get|24|11622.50||||||460

### 压缩比1:16  直接读取IO性能

||Threads|TPS|TP50|TP90|TP99|TP999|TP100|IOPS(M/s)
|-|-|-|-|-|-|-|-|-|
Set|4|12395.86||||||60
Get|6|21364.00||||||100
Set|8|21018.12|5|5|6|49|211|120
Get|12|36142.84|3|3|4|5|216|180
Set|16|36516.34||||||200
Get|24|49978.00||||||240

> 当use_direct_reads设置yes后, tps下降50%以上, 增加线程数能带来一定性能提升, 但线程数多时影响变小.跟硬盘IOPS线性相关. 实际中use_direct_reads应该设置为no.

## 缓存block索引和bloom filter的性能影响

> cache_index_and_filter_blocks设置为yes后, 内存占用虽然减少了大约200M, 但是set/get tps下降至2-3千, 影响很大, 实际中必须设置为no.

## Cache size与key数量关系

_Rocksdb有2层cache, 自身的block cache和系统的page cache, 其中前者缓冲的是未压缩的数据, 后者为压缩过的数据. 对压缩过的数据, 需要占用cpu进行解压. Key/value都在block cache时性能更好, 测试下cache与key/value数量的关系._

_设置use_direct_reads为yes禁止系统缓存影响._

### cache size与keys数量关系

Cache size(MB)|16|100|300|500|1000
|-|-|-|-|-|-|
压缩比1:2 Keys数量(w)|2|20|82|115|268
压缩比1:16 Keys数量(w)|3|30|107|185|384
Redis keys数量(w)|6.7|42|122|205|409

> 当key完全block cache时, get tps能达到8w. 但可以看到其对内存消耗很大, 而同样大的内存redis能存更多key. 实际中建议使用最小值16M, 只使用page cache.

## Cache size与性能关系

![com_ratio_1_2_cache](https://github.com/JRHZRD/swapdb/wiki/images/com_ratio_1_2_cache.png)

### 压缩比1:2 不同cache size性能测试数据

Cache size||TPS|TP50|TP90|TP99|TP999|TP100|used memory
|-|-|-|-|-|-|-|-|-|
16|Set|24837.93|5|5|5|6|10|351.77M
 ||Get|46707.15|3|3|3|4|6| 
100|Set|21999.29 |5|5|6|6|17|397.02M
 ||Get|37345.48|3|3|4|4|6| 
300|Set|21425.21|5|5|6|7|10|652.96M
 ||Get|36997.30|3|3|4|5|6| 
500|Set|22624.95|5|5|5|6|21|890M
 ||Get|39220.30|3|3|4|4|5| 
1000|Set|22628.53|5|5|6|6|21|1.47G
 ||Get|40035.23|3|3|3|4|9| 

![com_ratio_1_16_cache](https://github.com/JRHZRD/swapdb/wiki/images/com_ratio_1_16_cache.png)

### 压缩比1:16 不同cache size性能测试数据

Cache size||TPS|TP50|TP90|TP99|TP999|TP100|used memory
|-|-|-|-|-|-|-|-|-|
16|Set|46466.24|3|3|4|4|5|342.75M
　||Get|82297.75|2|2|2|2|3| 
100|Set|37349.67|3|3|4|9|16|408.77M
　||Get|79038.88|2|2|2|3|4| 
300|Set|36277.89|3|4|4|5|12|621.53M
　||Get|75001.88|2|3|3|4|5| 
500|Set|36699.94|3|4|4|5|11|962.78M
　||Get|76651.85|2|2|2|3|3| 
1000|Set|33282.3|3|4|5|7|24|1.51G
　||Get|72796.09|2|2|3|4|5|

> 小结: 在block cache size只能缓存部分数据的情况下, 设置其最小值16M反而带来性能的提升.

_原因可参考: [关于ssdb性能方面的一些思考](http://blog.csdn.net/woodbean/article/details/52694651)_

## 建议配置
    Writer: 8
    
    Reader: 12
    
    Cache_size: 16
    
    use_direct_reads: no
    
    cache_index_and_filter_blocks: no

### 基于该配置下冷数据(压缩比1:2)的访问性能
||TPS|TP50|TP90|TP99|TP999|TP100
|-|-|-|-|-|-|-|
Set|24759.22|5|5|5|6|11
Get|44702.73|3|3|3|4|5

_PS: 压缩比(1:16)的冷数据性能能达到4w/8w+._