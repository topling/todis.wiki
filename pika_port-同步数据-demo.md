
---
### 执行 pika_port 主机磁盘空间要够大，会 copy source 的一份数据
---

本文目的是使用 pika_port 完成数据导入 todis，同时使用 redis 完成基本校验过程。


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
pika-port 输出以下内容表示可以 ctrl+c 停止同步了。
```
I0531 18:13:45.426935 10317 binlog_receiver_thread.cc:41] Master Binlog Sender: 10.0.14.205 connecting
I0531 18:13:45.426977 10317 pika_port.cc:212] Start Sync...
I0531 18:13:45.427027 10317 master_conn.cc:258] BinlogReceiverThread AccessHandle succeeded, My server id: 2, Master auth server id: 2
```

#### 启动 redis-server
**这里 redis-server 也是在 pika-port 所在主机启动，大量数据时需要注意，内存很可能不够。**
```
redis-server --protected-mode no
```
#### 导入数据到临时 redis-server
```
[root@todis-client ~]# cat source_to_redis.sh
#!/bin/bash

pika_port_bin=/root/pika_port
pika_port_ip=10.0.14.195
pika_port_port=9223
source_ip=10.0.14.192
source_port=6379
source_pass=source-password
dest_ip=10.0.14.195
dest_port=6379

rm rsync_dump/ log/ -rf  #删除上次操作的临时文件，避免影响本次操作

${pika_port_bin} -t ${pika_port_ip} -p ${pika_port_port} -i ${source_ip} -o ${source_port} -m ${dest_ip} -n ${dest_port} -f 0 -s 0 -w ${source_pass}
```

```
sh source_to_redis.sh
```

#### 导入 source 到 dest
source_to_todis.sh 和 source_to_redis.sh 都有删除当前目录下文件夹操作，不要同时执行或者放入不同位置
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

## 3、redis-full-check 检测数据正确性
https://developer.aliyun.com/article/690463

#### 下载工具
```
mkdir /root/redis-full-check
cd /root/redis-full-check

wget https://github.com/tair-opensource/RedisFullCheck/releases/download/release-v1.4.10-20230427/redis-full-check-1.4.10.tar.gz
tar xf redis-full-check-1.4.10.tar.gz
```

#### 执行校验
```
[root@todis-client redis-full-check]#  cat check.sh 
#!/bin/bash

redis_ip=localhost
redis_port=6379
todis_ip=10.0.14.194
todis_port=6379
todis_pass=todis-password

/root/redis-full-check/redis-full-check.linux -s ${redis_ip}:${redis_port} -t ${todis_ip}:${todis_port} -a ${todis_pass} -m 1 --batchcount=8 --parallel=1
```

```
sh check.sh 
```

参考网址：https://github.com/Axlgrep/pika-tools/tree/master/pika-port

