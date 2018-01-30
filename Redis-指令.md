## 维护相关

* 查看所有 key：`keys *`
* 查看内存：`info memory`

## 最大内存 & 淘汰策略

查看最大内存：`config get maxmemory`，若 `maxmemory` 为 0 则表示 **不限制** Redis 内存大小，当内存使用量超过物理内存大小时，将发生 `OutOfMemory` 错误，Redis 服务器直接挂掉。

所以生产环境一般需要设置 Redis 的 `maxmemory`，例如使用指令设置 `config set maxmemory 100MB`，也可以在 `redis.conf` 文件中设置。

有了 `maxmemory`，那么当 Redis 内存使用量到达 `maxmemory` 后会发生什么呢？这就要看 Redis 配置的数据淘汰策略是什么了，Redis 一共有 6 种数据淘汰策略：

1. `volatile-lru`
  * 从设置了过期时间的 keys 中，淘汰 **最近最少使用** 的数据
2. `volatile-ttl`
  * 从设置了过期时间的 keys 中，淘汰 **即将过期** 的数据
3. `volatile-random`
  * 从设置了过期时间的 keys 中，淘汰 **任意** 数据
4. `allkeys-lru`
  * 从所有 keys 中，淘汰 **最近最少使用** 的数据
5. `allkeys-random`
  * 从所有 keys 中，淘汰 **任意** 数据
6. `noeviction`
  * 禁止淘汰

其中 Redis 默认策略为 `no-enviction`，该策略下，若内存到达 `maxmemory`，则直接发生 `OOM` 错误；若无携带过期时间的 key，则 `volatile-lru`、`volatile-random`、`volatile-ttl` 行为与 `noeviction` 完全相同。

所以配置 `maxmemory` 后，还需要配置淘汰策略（比如 `allkeys-lru`），两者配合 Redis 才能正常工作：

```
1. config set maxmemory xxxxMB
2. config set maxmemory-policy allkeys-lru
```

**注意**：eviction process 工作过程如下：

1. 客户端执行命令，导致 Redis 中数据增加；
2. Redis 检查内存使用情况，若超过 `maxmemory`，则按照淘汰策略删除 key；
3. 循环往复

期间内存使用量 **不断** 超出限制，然后通过淘汰 key 又回到正常状态，这个过程循环往复，不断发生。
