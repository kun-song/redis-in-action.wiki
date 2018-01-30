Memcached 只有一种数据类型，即字符串，只能存储 `String -> String` 键值对，而 Redis 除基本的 `String` 外，提供了丰富的数据结构：

* `String`
* `List`
  + collections of `String`s
  + 有序（插入顺序）
  + 链表
* `Set`
  + collections of `String`s
  + 无序
  + unique key
* `Sorted Set`
  + 与 `Set` 类似，其 k 被称为 member，其 v 被称为 score
  + String -> float 键值对
  + 根据 score 获取元素
* `Hash`
  + String -> String（`Sorted Set` 是 String -> float，value 类型的不同造成巨大的使用场景差异）
* `Bit Array`/`Bitmap`
* `HyperLogLog`




