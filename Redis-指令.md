## 基础

* `SET`
  + 会覆盖原来的 value 类型，例如若 `k -> {a -> 1, b -> 2}` 已存在，依然可以执行 `set k 'hello'`，原来的 `Hash` 将被覆盖；

## 维护

* `keys *`
  + 查看所有 key
  + O(n)
  + 生产环境 **谨慎** 使用，因为数据库非常大时，会严重影响 Redis 性能
  + 只有 debug 等少数场景才使用
* `scan 0`
  + iterates the set of keys in the currently selected Redis database.
  + `scan` 增量迭代，只会返回一小部分数据，可以在生产环境使用，替代 `keys`，
  + `scan` 返回值为数组，包含两个元素：1. `scan` 下次使用的游标；2. 元素数组
  + `scan` 返回的游标为 0 表示迭代结束
* 查看类型：`type key`
* 查看内存：`info memory`
