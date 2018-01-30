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

一眼看去，似乎 `Sorted Set` 与 `Hash` 非常相似，两者的 value 都是 k-v 对，但官方文档明确说 `Sorted Set` 与 `Set` 相似，从名字上也是如此，我觉得可以从下面几个方面理解：

1. `Sorted Set` value 中的 k-v 对中，v 只能是 float，而且被称为 `score`，只能使用 float 极大限制了其语义，只能被理解为“分数”（`score`），有了分数，自然也就是有 `order`，`Sorted Set` 是有序集合，而 `score` 则负责排序，仅此而已；
2. `Hash` value 中的 k-v 对中，v 类型为 String，它可以具备各种语义，使用场景非常灵活，与 `Sorted Set` 完全不同；
3. `Sorted Set` 本质还是 `Set`，仅仅增加了 *有序* 这个熟悉，`score` 是为实现该属性做出的“牺牲”；



