## 完全兼容redis的zset score API
redis中zset类型的score是double类型的，在常见的redis-like硬盘存储中，通常都没有做到double精度与redis的兼容。

redis中zset类型相对于其他几种是比较特殊的，既要支持ZRANGEBYLEX这种按子元素的字符串大小排序的API，也要支持ZRANGEBYSCORE这种按score大小排序的API。

当把zset的key存到硬盘时，每个zset元素会对应ssdb中的两条子元素key，一个是以key+子元素string为前缀，用于实现按子元素字符串排序和查找；另一个是以key+score为前缀，用于实现按score值大小进行排序和查找。按子元素字符串排序这个好说，但按score值大小进行排序就不那么容易了，如果是int或者long型的整数，只要按大端序存到硬盘就解决了排序的问题，但score是double类型数字，double在计算机内部的存储包括：符号位(1bit)+指数位(11bits)+尾数位(52bits)，如果直接把double按计算机内部的存储方式存储，则无法解决在硬盘中的排序问题。swapdb中通过对double进行转换存储，使得double的数值大小与其在硬盘存储的顺序一致，从而没有任何精度损失，实现zset按score排序API的完全兼容。

## 一些命令限定 & 与redis的差异
* set命令不可以覆盖其他类型key，如果已存在其他类型的同名key，则返回错误.
* del/exists/migrate限定为单key命令.
* hscan/zscan/sscan命令暂不支持.
* 不支持block api(blpop等), 不支持HyperLogLog (pfadd等), 不支持sort, 不支持linsert/lrem.
* 不支持eval (lua脚本).
* 不支持事务.

## 其他差异
* 不支持多个database，只支持DB 0.
* 不支持给从节点添加从节点的功能.
* 不支持redis 4.0新增的从节点重启后仍然可能进行增量同步的功能.
* 不支持min-slaves-to-write/ min-slaves-max-lag参数.
* Info信息中的sync_full计数与原生不一致, 使用从节点中的sync_full_ok统计成功完成全量同步次数.
* total_commands_processed 计数除了外连客户端命令, 还包括内部ssdb回调命令.
* Maxmemory-policy支持三种配置:allkeys-lfu/volatile-lfu/noeviction, 其他设置无效.

> 注：其他与key无关的命令, swapdb是与redis完全保持一致的, 如publish/auth/bgsave/client/cluster等

