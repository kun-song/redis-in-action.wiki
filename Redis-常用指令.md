## 维护相关

* 查看所有 key：`keys *`
* 查看内存：`info memory`

## 最大内存 & 淘汰策略

查看最大内存：`config get maxmemory`，若 `maxmemory` 为 0 则表示 **不限制** Redis 内存大小，当内存使用量超过物理内存大小时，将发生 `OutOfMemory` 错误，Redis 服务器直接挂掉。


* 设置最大内存：`config set maxmemory 100MB`