
---
### 执行 pika_port 主机磁盘空间要够大，会 copy source 的一份数据
---

本文目的是使用 pika_port 完成数据导入 todis, 通过 pika_port 完成主从同步。


涉及到 3 台主机

pika_port: 执行 pika_port 具体操作主机

source：导出数据的 pika 所在主机

dest：  导入数据的 todis 所在主机

## 1、下载 pika_port 安装依赖
```
yum install glog rsync -y

wget https://todis-tar-and-tools.oss-cn-qingdao.aliyuncs.com/tools/pika_port
chmod +x pika_port
```

## 2、pika-port 导入数据用法
pika-port 输出以下内容表示已完成基本的全量数据同步，开始执行增量同步操作。
```
I0531 18:13:45.426935 10317 binlog_receiver_thread.cc:41] Master Binlog Sender: 10.0.14.205 connecting
I0531 18:13:45.426977 10317 pika_port.cc:212] Start Sync...
I0531 18:13:45.427027 10317 master_conn.cc:258] BinlogReceiverThread AccessHandle succeeded, My server id: 2, Master auth server id: 2
```

```
sh source_to_redis.sh
```

#### 导入 source 到 dest
```
[root@todis-client ~]# cat source_to_todis.sh 
#!/bin/bash

pika_port_bin=/root/pika_port
pika_port_ip=10.0.14.195
pika_port_port=9223
source_ip=10.0.14.192
source_port=6379
source_pass=source-password
dest_ip=10.0.14.194
dest_port=6379

rm rsync_dump/ log/ -rf

${pika_port_bin} -t ${pika_port_ip} -p ${pika_port_port} -i ${source_ip} -o ${source_port} -m ${dest_ip} -n ${dest_port} -f 0 -s 0 -w ${source_pass}
```

```
sh source_to_todis.sh
```


参考网址：https://github.com/Axlgrep/pika-tools/tree/master/pika-port

