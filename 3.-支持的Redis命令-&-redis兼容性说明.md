## swapdb支持的redis APIs:
* String

`set/get/setnx/setex/psetex/getset/strlen/decr/decrby/incrby/incrbyFloat/incr/append/substr/setbit/getbit/setrange/getrange/bitcount`
* List

`lpush/rpush/lpop/rpop/llen/lrange/ltrim/lindex/rpushx/lpushx/lset`
* Hash

`hdel/hgetall/hmget/hmset/hget/hset/hkeys/hlen/hexists/hincrby/hsetnx/hincrbyfloat/hvals`
* Set

`sadd/smembers/srem/spop/scard/sismember/srandmember`
* Zset

`zadd/zrange/zrem/zincrby/zrank/zrevrank/zrevrange/zcard/zscore/zcount/zrangebyscore/zrevrangebyscore/zremrangebyrank/zremrangebyscore/zlexcount/zrangebylex/zrevrangebylex/zremrangebylex`
* Keys

`exists/persist/expire/pexpire/expireAt/pexpireAt/del/type/ttl/pttl/dump/restore/keys`

## 与redis的兼容性说明
### 与redis的API差异
* Set操作不可以覆盖其他类型key, 返回错误.
* Zset类型score精度及范围问题, 范围保证在±2.8e12, 精度保证小数点后(3-5)位.
* Zset类型不支持±inf zadd写入, 但是支持zrangebyscore ±inf查询.
* Del/exists限定为一次操作单个key.
* migrate不支持多key迁移, 一次只能迁移一个key.
* hscan/zscan/sscan相关命令暂不支持.
* 不支持block api(blpop等), 不支持HyperLogLog (pfadd等), 不支持sort, 不支持linsert/lrem.
* 不支持eval (lua脚本).
* 不支持事务.

### 其他差异
* 不支持多个database，只支持DB 0.
* 不支持给从节点添加从节点的功能.
* 不支持redis 4.0新增的从节点重启后仍然可能进行增量同步的功能.
* 不支持min-slaves-to-write/ min-slaves-max-lag参数.
* Del删除ssdb key索引有删除确认操作, 有一定延迟, 在批量删除时会比较明显，不影响使用和读写结果正确性.
* Info信息中的sync_full计数与原生不一致, 使用从节点中的sync_full_ok统计成功完成全量同步次数.
* total_commands_processed 计数除了外连客户端命令, 还包括内部ssdb回调命令.
* Maxmemory-policy支持三种配置:allkeys-lfu/volatile-lfu/noeviction, 其他设置无效.

> 注：其他与key无关的命令, swapdb是与redis完全保持一致的, 如publish/auth/bgsave/client/cluster等

