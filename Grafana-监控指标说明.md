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
属性: rocksdb.compression-ratio-at-level<N> (<N> 代表 0-6 的数字)"></tr>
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
<h3>1.2. cfstat</h3>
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
            <tr>
                <td>28</td>
                <td>compaction.L<N>.AvgSec</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>29</td>
                <td>compaction.L<N>.CompCount</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>30</td>
                <td>compaction.L<N>.CompMergeCPU</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>31</td>
                <td>compaction.L<N>.CompSec</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>32</td>
                <td>compaction.L<N>.CompactedFiles</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>33</td>
                <td>compaction.L<N>.KeyDrop</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>34</td>
                <td>compaction.L<N>.KeyIn</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>35</td>
                <td>compaction.L<N>.MovedGB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>36</td>
                <td>compaction.L<N>.NumFiles</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>37</td>
                <td>compaction.L<N>.RblobGB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>38</td>
                <td>compaction.L<N>.ReadGB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>39</td>
                <td>compaction.L<N>.ReadMBps</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>40</td>
                <td>compaction.L<N>.RnGB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>41</td>
                <td>compaction.L<N>.Rnp1GB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>42</td>
                <td>compaction.L<N>.Score</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>43</td>
                <td>compaction.L<N>.SizeBytes</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>44</td>
                <td>compaction.L<N>.WblobGB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>45</td>
                <td>compaction.L<N>.WnewGB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>46</td>
                <td>compaction.L<N>.WriteAmp</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>47</td>
                <td>compaction.L<N>.WriteGB</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>48</td>
                <td>compaction.L<N>.WriteMBps</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>49</td>
                <td>io_stalls.level0_numfiles</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>50</td>
                <td>io_stalls.level0_numfiles_with_compaction</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>51</td>
                <td>io_stalls.level0_slowdown</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>52</td>
                <td>io_stalls.level0_slowdown_with_compaction</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>53</td>
                <td>io_stalls.memtable_compaction</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>54</td>
                <td>io_stalls.memtable_slowdown</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>55</td>
                <td>io_stalls.slowdown_for_pending_compaction_bytes</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>56</td>
                <td>io_stalls.stop_for_pending_compaction_bytes</td>
                <td>&nbsp;</td>
            </tr>
            <tr>
                <td>57</td>
                <td>io_stalls.total_slowdown</td>
                <td>&nbsp;</td>
            </tr>
        </tbody>
    </table>
</figure>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h3>1.3. level</h3>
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
            <tr>
                <td>58</td>
                <td>data_size</td>
                <td>数据大小（压缩后的）</td>
            </tr>
            <tr>
                <td>59</td>
                <td>index_size</td>
                <td>索引大小（压缩后的）</td>
            </tr>
            <tr>
                <td>60</td>
                <td>num_data_blocks</td>
                <td>数据块的数量</td>
            </tr>
            <tr>
                <td>61</td>
                <td>num_deletions</td>
                <td>删除的条目数量</td>
            </tr>
            <tr>
                <td>62</td>
                <td>num_entries</td>
                <td>现存的条目数量</td>
            </tr>
            <tr>
                <td>63</td>
                <td>raw_key_size</td>
                <td>原始的 key 大小（即压缩前的）</td>
            </tr>
            <tr>
                <td>64</td>
                <td>raw_value_size</td>
                <td>原始的 value 大小（即压缩前的）</td>
            </tr>
        </tbody>
    </table>
</figure>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>2. engine statistic</h2>
<p>&nbsp;</p>