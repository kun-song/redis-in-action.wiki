## 基础

* `SET`
  + 会覆盖原来的 value 类型，例如若 `k -> {a -> 1, b -> 2}` 已存在，依然可以执行 `set k 'hello'`，原来的 `Hash` 将被覆盖；

## 维护

* 查看所有 key：`keys *`
* 查看类型：`type key`
* 查看内存：`info memory`
