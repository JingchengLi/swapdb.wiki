![](https://raw.githubusercontent.com/wiki/JRHZRD/swapdb/images/data_format.jpg)

## Meta key
Every meta key indicates a redis key.

Encoding layout：
> M | key
* M表示这是一个meta key
* key对应redis中的原始key名称

## Meta value
### Hash/Set/Zset Meta value
Encoding layout：
> type | version | deleted flag | len
* type(1 byte)：当前版本key的类型(hash/set/zset),分别对应H、S、Z
* version(2 bytes)：当前key哪个版本是有效的，其他的版本则是需要删除的
* deleted flag(1 byte)：当前版本的key是否已被删除（字符'D'表示该key被删除，字符'Ｅ'表示该key未被删除）
* len(8 bytes)：当前版本key的子元素个数

### List Meta value
Encoding layout：
> type | version | deleted flag | len | left | right
* type为L
* left（８ bytes）为list最左节点元素的序号
* right（８ bytes）为最右节点元素的序号

### String Meta value
Encoding layout：
> type | version | deleted flag | value
* type为k

## Child element key
Every child element key indicates an child element of composite data type key(hash/set/zset/list) in redis.

### Hash/Set/Zset child element encoding layout：
> type | keylen | key | version | field
* type为S，S表示这是一个子元素key
* version指明这个元素是哪个版本的key，如果与元信息key的meta value中的版本(version)不一致，则表示这是一个已删除但还未清理的key。
每个待清理的key版本会对应一个上面所述的D开头的标记key。

### List child element encoding layout：
> S | keylen | key | version | seq
* 其中，seq（８ bytes）为该元素插入序号

### zset score of zset child element encoding layout：
> Z | keylen | key | version | score | field

## Child element value
Encoding layout：
> value