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

**以上命令与redis保持完全兼容、行为一致。**