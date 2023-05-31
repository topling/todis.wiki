
---
### 执行主机磁盘空间要够大，会 copy source 的一份数据
---

本文目的是使用 pika-port 完成数据导入 todis，同时使用 redis 完成基本校验过程。


涉及到 3 台主机
pika-port 所在主机
source：导出数据的 pika 所在主机
dest：  导入数据的 todis 所在主机

## 1、下载 pika_port
```
wget https://todis-tar-and-tools.oss-cn-qingdao.aliyuncs.com/tools/pika_port
```

## 2、pika-port 导入数据用法

#### 启动 redis-server
**这里 redis-server 也是在 pika-port 所在主机启动，大量数据时需要注意，内存很可能不够。**
```
redis-server --protected-mode no
```
#### 导入数据到临时 redis-server
```
[root@todis-client ~]# cat source_to_redis.sh
#!/bin/bash

pika_port_bin=/test-log/pika-test-tools/pika_port_3/pika_port
pika_port_ip=10.0.14.195
pika_port_port=9223
source_ip=10.0.14.192
source_port=6379
source_pass=5a7a417f57f24492a9b1773353d34284
dest_ip=10.0.14.195
dest_port=6379

rm rsync_dump/ log/ -rf  #删除上次操作的临时文件，避免影响本次操作

${pika_port_bin} -t ${pika_port_ip} -p ${pika_port_port} -i ${source_ip} -o ${source_port} -m ${dest_ip} -n ${dest_port} -f 0 -s 0 -w ${source_pass}
```

```
sh source_to_redis.sh
```

#### 导入 source 到 dest
```
[root@todis-client ~]# cat source_to_todis.sh 
#!/bin/bash

pika_port_bin=/test-log/pika-test-tools/pika_port_3/pika_port
pika_port_ip=10.0.14.195
pika_port_port=9223
source_ip=10.0.14.192
source_port=6379
source_pass=5a7a417f57f24492a9b1773353d34284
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
todis_pass=55adac731c0f4e07b2eca65735dc2577

/root/redis-full-check/redis-full-check.linux -s ${redis_ip}:${redis_port} -t ${todis_ip}:${todis_port} -a ${todis_pass} -m 1 --batchcount=8 --parallel=1
```

```
sh check.sh 
```

参考网址：https://github.com/Axlgrep/pika-tools/tree/master/pika-port

