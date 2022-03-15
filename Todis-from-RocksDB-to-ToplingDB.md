# Todis 从 RocksDB 到 ToplingDB
Todis fork 自 pika, pika 底层存储使用的是 RocksDB，所以，Todis 开发中最主要的工作就是从 RocksDB 迁移到 ToplingDB。

一般而言，从 RocksDB 迁移到 ToplingDB，只需要[很小的改动](https://github.com/topling/rockside/wiki/101)。但是对于 Todis 这样一个真正的产品级数据库，有很多地方，需要从设计上，进行根本性的改动，甚至已经是**重新设计**了，主要有：

1. 主从机制：我们使用 RocksDB 的 Secondary Instance
1. 使用 ToplingDB 性能组件：[更快的 MemTab](https://github.com/topling/rockside/wiki/ToplingCSPPMemTab), [更快的 SST](https://github.com/topling/rockside/wiki/ToplingFastTable), [压缩的 SST](https://github.com/topling/rockside/wiki/ToplingZipTable)
1. 使用 ToplingDB [分布式 Compact](https://github.com/topling/rockside/wiki/Distributed-Compaction)
1. 人性化：增加监控指标，Todis 组件可视化

# 主从机制：我们使用 RocksDB 的 Secondary Instance
这个在 ToplingDB 中是最简单的，只需要修改配置：[使用 DB::OpenAsSecondary](https://github.com/topling/todis/blob/topling-spec/conf/todis-community-secondary.json#L448)。

好事多磨，我决定在 Todis 中使用 Secondary Instance 时，这个功能 RocksDB 已经实现很久了（2 年以上），所以就认为它是一个稳定可靠的功能，并没有事先去进行评测评估，直接就去用了。

然而，这一用，就用出问题了，起初自然而然地以为是我们自己的问题，但是怎么整都整不对，最终发现，这是 [Secondary Instance 的 Bug](https://github.com/facebook/rocksdb/issues/8467)，开源的优点就是，大家一起用，一起测，一起找 bug，一起修 bug，自己能修，就修了提 Pull Request，修不了，就提交给社区，这个 Bug 我们确实修不了，所以就[提交给了社区](https://github.com/facebook/rocksdb/issues/8467)，然后(两个多月后)社区就[修复了](https://github.com/facebook/rocksdb/pull/8653)(合并到主干是更久以后的事情了)。

# 使用 ToplingDB 性能组件
[更快的 MemTab](https://github.com/topling/rockside/wiki/ToplingCSPPMemTab), [更快的 SST](https://github.com/topling/rockside/wiki/ToplingFastTable), [压缩的 SST](https://github.com/topling/rockside/wiki/ToplingZipTable) 都只能支持 BytewiseComparator，更准确地讲，在这些组件中，Key 的序是确定的，Bytewise 的序，与 BytewiseComparator 确定的序相同。这又是为什么呢？因为这些组件底层的公共基类/接口是 [BaseDFA](https://github.com/topling/topling-zip/blob/main/src/terark/fsa/fsa.hpp#L199)，按 DFS 遍历 DFA，输出的 Key 集合是 Bytewise 序。

而在 pika 中，有两个自定义的 Comparator：[ListsDataKeyComparator](https://github.com/Qihoo360/blackwidow/blob/master/src/custom_comparator.h#L14) 和 [ZSetsScoreKeyComparator](https://github.com/Qihoo360/blackwidow/blob/master/src/redis_zsets.cc#L20)

解决办法就是对 Key 进行编码，让编码后按 Bytewise 序，等效于自定义的 Comparator 确定的序，关于该问题，更详细的内容，可以参考[我多年前写的文档](https://github.com/topling/PureOld-TerarkDB/wiki/Key-Comparator)。

# 使用 ToplingDB [分布式 Compact](https://github.com/topling/rockside/wiki/Distributed-Compaction)
# 人性化：增加监控指标，Todis 组件可视化
