<h2>1. engine DB Properties</h2>
<h3>1.1. common</h3>
<figure>
    <table>
        <thead>
            <tr>
                <th>序号</th>
                <th>监控项</th>
                <th>含义</th>
            </tr>
        </thead>
        <tbody>
            <tr title="源码: DB::Properties::kNumImmutableMemTable
属性: rocksdb.num-immutable-mem-table">
                <td>1</td>
                <td>engine:num_immutable_mem_table</td>
                <td>尚未被 flush 的不可变 memtables 的数量</td>
            </tr>
            <tr title="源码: DB::Properties::kNumImmutableMemTableFlushed
属性: rocksdb.num-immutable-mem-table-flushed">
                <td>2</td>
                <td>engine:num_immutable_mem_table_flushed</td>
                <td>已经 flush 完成的不可变 memtables 的数量</td>
            </tr>
            <tr title="源码: DB::Properties::kNumRunningFlushes
属性: rocksdb.num-running-flushes">
                <td>3</td>
                <td>engine:num_running_flushes</td>
                <td>正在运行的 flush 数量</td>
            </tr>
            <tr title="源码: DB::Properties::kNumRunningCompactions
属性: rocksdb.num-running-compactions">
                <td>4</td>
                <td>engine:num_running_compactions</td>
                <td>正在运行的 compactions 数量</td>
            </tr>
            <tr title="源码: DB::Properties::kCurSizeActiveMemTable
属性: rocksdb.cur-size-active-mem-table">
                <td>5</td>
                <td>engine:cur_size_active_mem_table</td>
                <td>当前活跃的 memtable 的大概大小（字节）</td>
            </tr>
            <tr title="源码: DB::Properties::kCurSizeAllMemTables
属性: rocksdb.cur-size-all-mem-tables">
                <td>6</td>
                <td>engine:cur_size_all_mem_tables</td>
                <td>当前活跃的 memtable 和暂未 flush 的不可变 memtable 的总的大概大小（字节）</td>
            </tr>
            <tr title="源码: DB::Properties::kSizeAllMemTables
属性: rocksdb.size-all-mem-tables">
                <td>7</td>
                <td>engine:size_all_mem_tables</td>
                <td>&nbsp;</td>
            </tr>
            <tr title="源码: DB::Properties::kNumEntriesActiveMemTable
属性: rocksdb.num-entries-active-mem-table">
                <td>8</td>
                <td>engine:num_entries_active_mem_table</td>
                <td>当前活跃的 memtable 中的条目数量</td>
            </tr>
            <tr title="源码: DB::Properties::kNumEntriesImmMemTables
属性: rocksdb.num-entries-imm-mem-tables">
                <td>9</td>
                <td>engine:num_entries_imm_mem_tables</td>
                <td>没有 flush 的不可变 memtable 中的条目数量</td>
            </tr>
            <tr title="源码: DB::Properties::kNumDeletesActiveMemTable
属性: rocksdb.num-deletes-active-mem-table">
                <td>10</td>
                <td>engine:num_deletes_active_mem_table</td>
                <td>当前活跃的 memtable 中的删除的条目数量</td>
            </tr>
            <tr title="源码: DB::Properties::kNumDeletesImmMemTables
属性: rocksdb.num-deletes-imm-mem-tables">
                <td>11</td>
                <td>engine:num_deletes_imm_mem_tables</td>
                <td>在尚未 flush 的不可变 memtable 中的删除的条目数量</td>
            </tr>
            <tr title="源码: DB::Properties::kEstimateNumKeys
属性: rocksdb.estimate-num-keys">
                <td>12</td>
                <td>engine:estimate_num_keys</td>
                <td>估计的在活跃的 memtable、未 flush 的不可变 memtable 和存储介质中的 key 的数量</td>
            </tr>
            <tr title="源码: DB::Properties::kEstimateTableReadersMem
属性: rocksdb.estimate-table-readers-mem">
                <td>13</td>
                <td>engine:estimate_table_readers_mem</td>
                <td>读 SST 时使用的内存的大概大小，不包括块缓存（如 filter 和 index 块）</td>
            </tr>
            <tr title="源码: DB::Properties::kEstimateLiveDataSize
属性: rocksdb.estimate-live-data-size">
                <td>14</td>
                <td>engine:estimate_live_data_size</td>
                <td>&nbsp;</td>
            </tr>
            <tr title="源码: DB::Properties::kEstimatePendingCompactionBytes
属性: rocksdb.estimate-pending-compaction-bytes">
                <td>15</td>
                <td>engine:estimate_pending_compaction_bytes</td>
                <td>估计的压缩需要重写的字节总数，以使所有级别减小到低于目标大小。除基于级别的压缩外，对其他压缩无效。</td>
            </tr>
            <tr title="源码: DB::Properties::kIsFileDeletionsEnabled
属性: rocksdb.is-file-deletions-enabled">
                <td>16</td>
                <td>engine:is_file_deletions_enabled</td>
                <td>如果允许删除废弃的文件，其值为 0，否则为非零值。</td>
            </tr>
            <tr title="源码: DB::Properties::kBackgroundErrors
属性: rocksdb.background-errors">
                <td>17</td>
                <td>engine:background_errors</td>
                <td>后台错误的总数</td>
            </tr>
            <tr title="源码: DB::Properties::kNumLiveVersions
属性: rocksdb.num-live-versions">
                <td>18</td>
                <td>engine:num_live_versions</td>
                <td>当前版本的数量。&#39; Version &#39;是一个内部数据结构。详情请参阅 version_set.h。更多的当前版本通常意味着更多的SST文件被迭代器或未完成的压缩删除。</td>
            </tr>
            <tr title="源码: DB::Properties::kTotalSstFilesSize
属性: rocksdb.total-sst-files-size">
                <td>19</td>
                <td>engine:total_sst_files_size</td>
                <td>所有 SST 文件的总大小（字节）</td>
            </tr>
            <tr title="源码: DB::Properties::kLiveSstFilesSize
属性: rocksdb.live-sst-files-size">
                <td>20</td>
                <td>engine:live_sst_files_size</td>
                <td>属于最新 LSM 树的所有 SST 文件的总大小（字节）。</td>
            </tr>
            <tr title="源码: DB::Properties::kBaseLevel
属性: rocksdb.base-level">
                <td>21</td>
                <td>engine:base_level</td>
                <td>L0 的数据将被压缩至的 level 数</td>
            </tr>
            <tr title="源码: DB::Properties::kNumSnapshots
属性: rocksdb.num-snapshots">
                <td>22</td>
                <td>engine:num_snapshots</td>
                <td>未释放的快照数</td>
            </tr>
            <tr title="源码: DB::Properties::kOldestSnapshotTime
属性: rocksdb.oldest-snapshot-time">
                <td>23</td>
                <td>engine:oldest_snapshot_time</td>
                <td>代表最旧的未释放的快照的 unix 时间戳的数字</td>
            </tr>
            <tr title="源码: DB::Properties::kOldestSnapshotSequence
属性: rocksdb.oldest-snapshot-sequence">
                <td>24</td>
                <td>engine:oldest_snapshot_sequence</td>
                <td>代表最旧的未释放的快照的序列数</td>
            </tr>
            <tr title="源码: DB::Properties::kNumFilesAtLevelPrefix
属性: rocksdb.num-files-at-level<N> (<N> 代表 0-6 的数字)">
                <td>25</td>
                <td>engine:num_files_at_level<N>
                </td>
                <td>第 N 层的文件数</td>
            </tr>
            <tr title="源码: DB::Properties::kCompressionRatioAtLevelPrefix
属性: rocksdb.compression-ratio-at-level<N> (<N> 代表 0-6 的数字)">
                <td>26</td>
                <td>engine:compression_ratio_at_level<N>
                </td>
                <td>第 N 层的数据压缩率（数据压缩率=未压缩的数据大小/压缩后的数据大小，值若为 -1.0 表示该层没有打开的文件）</td>
            </tr>
            <tr title="源码: DB::Properties::kActualDelayedWriteRate
属性: rocksdb.actual-delayed-write-rate">
                <td>27</td>
                <td>engine:actual_delayed_write_rate</td>
                <td>当前实际的延迟写速率，0 表示不延迟。</td>
            </tr>
        </tbody>
    </table>
</figure>


### 1.2. cfstat

| 序号 | 监控项                                          | 含义                                                |
| ---- | ----------------------------------------------- | --------------------------------------------------- |
| 28   | compaction.L\<N>.AvgSec                         | L\<N> 平均每次 Compact 耗时                         |
| 29   | compaction.L\<N>.CompCount                      | L\<N> Compact 累计的次数                            |
| 30   | compaction.L\<N>.CompMergeCPU                   | L\<N>                                               |
| 31   | compaction.L\<N>.CompSec                        | L\<N> Compact 累计耗时，单位秒                      |
| 32   | compaction.L\<N>.CompactedFiles                 | L\<N> 已完成 compact 的文件数                       |
| 33   | compaction.L\<N>.KeyDrop                        | L\<N> compact 中删除的 key 数量                     |
| 34   | compaction.L\<N>.KeyIn                          | L\<N>                                               |
| 35   | compaction.L\<N>.MovedGB                        | L\<N>                                               |
| 36   | compaction.L\<N>.NumFiles                       | L\<N>                                               |
| 37   | compaction.L\<N>.RblobGB                        | L\<N>                                               |
| 38   | compaction.L\<N>.ReadGB                         | L\<N>  读取的大小，单位 GB                          |
| 39   | compaction.L\<N>.ReadMBps                       | L\<N>  的读取速率，单位 MBps                        |
| 40   | compaction.L\<N>.RnGB                           | L\<N>  进行 compact 时，读当前层文件的大小，单位 GB |
| 41   | compaction.L\<N>.Rnp1GB                         | L\<N> 进行 compact 时，读下一层文件的大小，单位 GB  |
| 42   | compaction.L\<N>.Score                          | L\<N> 的分数，分数越高越优先 compact                |
| 43   | compaction.L\<N>.SizeBytes                      | L\<N> SST 总大小，单位字节                          |
| 44   | compaction.L\<N>.WblobGB                        | L\<N>                                               |
| 45   | compaction.L\<N>.WnewGB                         | L\<N> Wnp1 - Rnp1                                   |
| 46   | compaction.L\<N>.WriteAmp                       | L\<N>                                               |
| 47   | compaction.L\<N>.WriteGB                        | L\<N>                                               |
| 48   | compaction.L\<N>.WriteMBps                      | L\<N>                                               |
| 49   | io_stalls.level0_numfiles                       | L0 的文件数                                         |
| 50   | io_stalls.level0_numfiles_with_compaction       |                                                     |
| 51   | io_stalls.level0_slowdown                       | level0_slowdown 耗时                                |
| 52   | io_stalls.level0_slowdown_with_compaction       |                                                     |
| 53   | io_stalls.memtable_compaction                   |                                                     |
| 54   | io_stalls.memtable_slowdown                     |                                                     |
| 55   | io_stalls.slowdown_for_pending_compaction_bytes |                                                     |
| 56   | io_stalls.stop_for_pending_compaction_bytes     |                                                     |
| 57   | io_stalls.total_slowdown                        |                                                     |





### 1.3. level

| 序号 | 监控项          | 含义                            |
| ---- | --------------- | ------------------------------- |
| 58   | data_size       | 数据大小（压缩后的）            |
| 59   | index_size      | 索引大小（压缩后的）            |
| 60   | num_data_blocks | 数据块的数量                    |
| 61   | num_deletions   | 删除的条目数量                  |
| 62   | num_entries     | 现存的条目数量                  |
| 63   | raw_key_size    | 原始的 key 大小（即压缩前的）   |
| 64   | raw_value_size  | 原始的 value 大小（即压缩前的） |





## 2. engine statistic

### 2.1. histogram

#### 2.1.1. compaction

| 序号 | 监控项                                  | 含义 |
| ---- | --------------------------------------- | ---- |
| 65   | engine:compaction:outfile:sync:micros   |      |
| 66   | engine:compaction:times:cpu_micros      |      |
| 67   | engine:compaction:times:micros          |      |
| 68   | engine:subcompaction:setup:times:micros |      |
| 69   | engine:memtable:compaction:count        |      |
| 70   | engine:db:flush:micros                  |      |
| 71   | engine:dcompaction:input:raw:bytes      |      |
| 72   | engine:dcompaction:input:zip:bytes      |      |
| 73   | engine:dcompaction:output:file:raw:size |      |
| 74   | engine:dcompaction:output:file:zip:size |      |
| 75   | engine:lcompaction:input:raw:bytes      |      |
| 76   | engine:lcompaction:input:zip:bytes      |      |
| 77   | engine:lcompaction:output:file:raw:size |      |
| 78   | engine:lcompaction:output:file:zip:size |      |
| 79   | engine:numfiles:in:singlecompaction     |      |
| 80   | engine:num:subcompactions:scheduled     |      |



#### 2.1.2. common

| 序号 | 监控项                                      | 含义 |
| ---- | ------------------------------------------- | ---- |
| 81   | engine:bytes:per:read                       |      |
| 82   | engine:bytes:per:write                      |      |
| 83   | engine:bytes:per:multiget                   |      |
| 84   | engine:cond:wait:nanos                      |      |
| 85   | engine:hard:rate:limit:delay:count          |      |
| 86   | engine:l0:slowdown:count                    |      |
| 87   | engine:num:files:stall:count                |      |
| 88   | engine:soft:rate:limit:delay:count          |      |
| 89   | engine:db:get:micros                        |      |
| 90   | engine:db:multiget:micros                   |      |
| 91   | engine:db:seek:micros                       |      |
| 92   | engine:db:write:micros                      |      |
| 93   | engine:db:write:stall                       |      |
| 94   | engine:error:handler:autoresume:retry:count |      |
| 95   | engine:manifest:file:sync:micros            |      |
| 96   | engine:memtab:construct:nanos               |      |
| 97   | engine:memtab:write:kv:nanos                |      |
| 98   | engine:mutex:wait:nanos                     |      |
| 99   | engine:table:open:io:micros                 |      |
| 100  | engine:table:sync:micros                    |      |
| 101  | engine:wal:file:sync:micros                 |      |
| 102  | engine:write:wal:nanos                      |      |
| 103  | engine:num:sst:read:per:level               |      |
| 104  | engine:number:per:multiget                  |      |
| 105  | engine:sst:batch:size                       |      |
| 106  | engine:sst:read:micros                      |      |
| 107  | engine:switch:wal:nanos                     |      |

### 2.2. ticker

#### 2.2.1. simple

| 序号 | 监控项                                            | 含义 |
| ---- | ------------------------------------------------- | ---- |
| 108  | engine:bloom:filter:useful                        |      |
| 109  | engine:bloom:filter:full:positive                 |      |
| 110  | engine:bloom:filter:full:true:positive            |      |
| 111  | engine:bloom:filter:micros                        |      |
| 112  | engine:memtable:hit                               |      |
| 113  | engine:memtable:miss                              |      |
| 114  | engine:l0:hit                                     |      |
| 115  | engine:l1:hit                                     |      |
| 116  | engine:l2andup:hit                                |      |
| 117  | engine:compaction:key:drop:new                    |      |
| 118  | engine:compaction:key:drop:obsolete               |      |
| 119  | engine:compaction:key:drop:range_del              |      |
| 120  | engine:compaction:key:drop:user                   |      |
| 121  | engine:compaction:range_del:drop:obsolete         |      |
| 122  | engine:compaction:optimized:del:drop:obsolete     |      |
| 123  | engine:compaction:cancelled                       |      |
| 124  | engine:number:keys:written                        |      |
| 125  | engine:number:keys:read                           |      |
| 126  | engine:number:keys:updated                        |      |
| 127  | engine:bytes:read                                 |      |
| 128  | engine:number:db:seek                             |      |
| 129  | engine:number:db:next                             |      |
| 130  | engine:number:db:prev                             |      |
| 131  | engine:number:db:seek:found                       |      |
| 132  | engine:number:db:next:found                       |      |
| 133  | engine:number:db:prev:found                       |      |
| 134  | engine:db:iter:bytes:read                         |      |
| 135  | engine:no:file:closes                             |      |
| 136  | engine:no:file:opens                              |      |
| 137  | engine:no:file:errors                             |      |
| 138  | engine:l0:slowdown:micros                         |      |
| 139  | engine:memtable:compaction:micros                 |      |
| 140  | engine:l0:num:files:stall:micros                  |      |
| 141  | engine:stall:micros                               |      |
| 142  | engine:db:cond:wait:nanos                         |      |
| 143  | engine:db:mutex:wait:nanos                        |      |
| 144  | engine:rate:limit:delay:millis                    |      |
| 145  | engine:num:iterators                              |      |
| 146  | engine:number:multiget:get                        |      |
| 147  | engine:number:multiget:keys:read                  |      |
| 148  | engine:number:multiget:bytes:read                 |      |
| 149  | engine:number:deletes:filtered                    |      |
| 150  | engine:number:merge:failures                      |      |
| 151  | engine:bloom:filter:prefix:checked                |      |
| 152  | engine:bloom:filter:prefix:useful                 |      |
| 153  | engine:number:reseeks:iteration                   |      |
| 154  | engine:getupdatessince:calls                      |      |
| 155  | engine:wal:synced                                 |      |
| 156  | engine:write:timeout                              |      |
| 157  | engine:compact:read:marked:bytes                  |      |
| 158  | engine:compact:read:periodic:bytes                |      |
| 159  | engine:compact:read:ttl:bytes                     |      |
| 160  | engine:compact:write:marked:bytes                 |      |
| 161  | engine:compact:write:periodic:bytes               |      |
| 162  | engine:compact:write:ttl:bytes                    |      |
| 163  | engine:number:direct:load:table:properties        |      |
| 164  | engine:merge:operation:time:nanos                 |      |
| 165  | engine:filter:operation:time:nanos                |      |
| 166  | engine:read:amp:estimate:useful:bytes             |      |
| 167  | engine:read:amp:total:read:bytes                  |      |
| 168  | engine:number:rate_limiter:drains                 |      |
| 169  | engine:number:iter:skip                           |      |
| 170  | engine:number:multiget:keys:found                 |      |
| 171  | engine:num:iterator:created                       |      |
| 172  | engine:num:iterator:deleted                       |      |
| 173  | engine:files:marked:trash                         |      |
| 174  | engine:files:deleted:immediately                  |      |
| 175  | engine:error:handler:bg:errro:count               |      |
| 176  | engine:error:handler:bg:io:errro:count            |      |
| 177  | engine:error:handler:bg:retryable:io:errro:count  |      |
| 178  | engine:error:handler:autoresume:count             |      |
| 179  | engine:error:handler:autoresume:retry:total:count |      |
| 180  | engine:error:handler:autoresume:success:count     |      |
| 181  | engine:bytes:written                              |      |
| 182  | engine:wal:bytes                                  |      |
| 183  | engine:flush:write:bytes                          |      |
| 184  | engine:write:self                                 |      |
| 185  | engine:write:other                                |      |
| 186  | engine:write:wal                                  |      |
| 187  | engine:compact:read:bytes                         |      |
| 188  | engine:compact:write:bytes                        |      |
| 189  | engine:lcompact:write:bytes:raw                   |      |
| 190  | engine:dcompact:write:bytes:raw                   |      |
| 191  | engine:remote:compact:read:bytes                  |      |
| 192  | engine:remote:compact:write:bytes                 |      |
| 193  | engine:superversion_acquires                      |      |
| 194  | engine:superversion_cleanups                      |      |
| 195  | engine:superversion_releases                      |      |

#### 2.2.2. aggregate



| 序号 | 监控项        | 含义 |
| ---- | ------------- | ---- |
| 196  | write bytes   |      |
| 197  | write batch   |      |
| 198  | compact write |      |
| 199  | compact read  |      |
| 200  | superversion  |      |

## 3. todis

### 3.1. lengh histogram

| 序号 | 监控项    | 含义              |
| ---- | --------- | ----------------- |
| 201  | key add   | 增加的 key 数量   |
| 202  | field add | 增加的 field 数量 |
| 203  | value add | 增加的 value 数量 |
| 204  | key del   | 减少的 key 数量   |
| 205  | field del | 减少的 field 数量 |
| 206  | value del | 减少的 value 数量 |

### 3.2. time histogram

| 序号 | 监控项           | 含义             |
| ---- | ---------------- | ---------------- |
| 207  | append           | 命令的执行时间   |
| 208  | bitcount         | 同上，下面都一样 |
| 209  | bitop            |                  |
| 210  | bitpos           |                  |
| 211  | command          |                  |
| 212  | decr             |                  |
| 213  | decrby           |                  |
| 214  | del              |                  |
| 215  | delvx            |                  |
| 216  | exists           |                  |
| 217  | expire           |                  |
| 218  | expireat         |                  |
| 219  | get              |                  |
| 220  | getbit           |                  |
| 221  | getrange         |                  |
| 222  | getset           |                  |
| 223  | hdel             |                  |
| 224  | hexists          |                  |
| 225  | hget             |                  |
| 226  | hgetall          |                  |
| 227  | hincrby          |                  |
| 228  | hincrbyfloat     |                  |
| 229  | hkeys            |                  |
| 230  | hlen             |                  |
| 231  | hmget            |                  |
| 232  | hmset            |                  |
| 233  | hscan            |                  |
| 234  | hscanx           |                  |
| 235  | hset             |                  |
| 236  | hsetnx           |                  |
| 237  | hstrlen          |                  |
| 238  | hvals            |                  |
| 239  | incr             |                  |
| 240  | incrby           |                  |
| 241  | incrbyfloat      |                  |
| 242  | keys             |                  |
| 243  | lindex           |                  |
| 244  | linsert          |                  |
| 245  | llen             |                  |
| 246  | lpop             |                  |
| 247  | lpush            |                  |
| 248  | lpushx           |                  |
| 249  | lrange           |                  |
| 250  | lrem             |                  |
| 251  | lset             |                  |
| 252  | ltrim            |                  |
| 253  | mget             |                  |
| 254  | mset             |                  |
| 255  | msetnx           |                  |
| 256  | persist          |                  |
| 257  | pexpire          |                  |
| 258  | pexpireat        |                  |
| 259  | pkhrscanrange    |                  |
| 260  | pkhscanrange     |                  |
| 261  | pkrscanrange     |                  |
| 262  | pkscanrange      |                  |
| 263  | pksetexat        |                  |
| 264  | psetex           |                  |
| 265  | pttl             |                  |
| 266  | rpop             |                  |
| 267  | rpoplpush        |                  |
| 268  | rpush            |                  |
| 269  | rpushx           |                  |
| 270  | sadd             |                  |
| 271  | scan             |                  |
| 272  | scanx            |                  |
| 273  | scard            |                  |
| 274  | sdiff            |                  |
| 275  | sdiffstore       |                  |
| 276  | set              |                  |
| 277  | setbit           |                  |
| 278  | setex            |                  |
| 279  | setnx            |                  |
| 280  | setrange         |                  |
| 281  | sinter           |                  |
| 282  | sinterstore      |                  |
| 283  | sismember        |                  |
| 284  | smembers         |                  |
| 285  | smove            |                  |
| 286  | spop             |                  |
| 287  | srandmember      |                  |
| 288  | srem             |                  |
| 289  | sscan            |                  |
| 290  | strlen           |                  |
| 291  | sunion           |                  |
| 292  | sunionstore      |                  |
| 293  | ttl              |                  |
| 294  | type             |                  |
| 295  | zadd             |                  |
| 296  | zcard            |                  |
| 297  | zcount           |                  |
| 298  | zincrby          |                  |
| 299  | zinterstore      |                  |
| 300  | zlexcount        |                  |
| 301  | zrangebyscore    |                  |
| 302  | zrank            |                  |
| 303  | zrem             |                  |
| 304  | zremrangebylex   |                  |
| 305  | zremrangebyrank  |                  |
| 306  | zremrangebyscore |                  |
| 307  | zrevrange        |                  |
| 308  | zrevrangebylex   |                  |
| 309  | zrevrangebyscore |                  |
| 310  | zrevrank         |                  |
| 311  | zscan            |                  |
| 312  | zscore           |                  |
| 313  | zunionstore      |                  |