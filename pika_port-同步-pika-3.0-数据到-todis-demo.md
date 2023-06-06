
---
### 执行 pika_port 主机磁盘空间要够大，会 copy source 的一份数据
---

本文目的是使用 pika_port 完成数据导入 todis, 通过 pika_port 完成主从同步。 测试环境为 centos7.3。

## 1、硬件需求
涉及到 4 台主机

- pika_port：执行 pika_port 具体操作主机
- source：   导出数据的 pika 所在主机
- dest：     导入数据的 todis 所在主机
- dcompact： 导入数据的 todis 使用的 dcompact

## 2、获取 pika_port
### 2.1 下载编译好的二进制程序（centos7）
我们为 centos7 预编译了 pika_port，您可以直接下载使用：
```
yum install glog rsync git gcc-c++ libstdc++-devel lz4 libzstd -y

git clone https://github.com/gflags/gflags.git
cd gflags
git checkout v2.0
./configure && make && sudo make install

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib # gflags

wget https://todis-tar-and-tools.oss-cn-qingdao.aliyuncs.com/tools/pika_port
chmod +x pika_port
```

## 自己编译操作
如果你的主机有任何执行问题，可能是不兼容，请以下步骤自行编译。
https://github.com/Axlgrep/pika-tools/tree/master/pika-port
```
yum install -y git gcc-c++ libstdc++-devel glog-devel
git clone https://github.com/Axlgrep/pika-tools.git
cd ./pika-tools/pika-port/
sh build3.sh
```

## 3、启动一台 todis 服务
具体操作参考 https://github.com/topling/todis/wiki/centos7-todis-demo
## 4、pika-port 导入数据用法
pika-port 输出以下内容表示已基本完成磁盘 sst 数据同步。
```
I0531 18:13:45.426935 10317 binlog_receiver_thread.cc:41] Master Binlog Sender: 10.0.14.205 connecting
I0531 18:13:45.426977 10317 pika_port.cc:212] Start Sync...
I0531 18:13:45.427027 10317 master_conn.cc:258] BinlogReceiverThread AccessHandle succeeded, My server id: 2, Master auth server id: 2
```

pika_port 进行增量同步是持续性的，不会断的，这个时候可以在源库上使用 info replication 查看slave 的 lag 来确定延迟。
```
127.0.0.1:6379> info replication
# Replication(MASTER)
role:master
connected_slaves:1
slave0:ip=10.0.14.182,port=9223,state=online,sid=4,lag=115871612
```

pika_port 参数
```
# /root/pika_port -h
Usage: 
        Pika_port_3 reads data from pika 3.0 and send to redis or pika
        -h     -- show this help
        -t     -- local host ip(OPTIONAL default: 127.0.0.1)
        -p     -- local port(OPTIONAL)
        -i     -- master ip(OPTIONAL default: 127.0.0.1)
        -o     -- master port(REQUIRED)
        -m     -- forward ip(OPTIONAL default: 127.0.0.1)
        -n     -- forward port(REQUIRED)
        -x     -- forward thread num(OPTIONAL default: 1)
        -y     -- forward password(OPTIONAL)
        -z     -- max timeout duration for waiting pika master bgsave data (OPTIONAL default 1800s)
        -f     -- binlog filenum(OPTIONAL default: local offset)
        -s     -- binlog offset(OPTIONAL default: local offset)
        -w     -- password for master(OPTIONAL)
        -r     -- rsync dump data path(OPTIONAL default: ./rsync_dump)
        -l     -- local log path(OPTIONAL default: ./log)
        -b     -- max batch number when port rsync dump data (OPTIONAL default: 512)
        -d     -- daemonize(OPTIONAL)
        -e     -- exit(return -1) if dbsync start(OPTIONAL)
        example: ./pika_port -t 127.0.0.1 -p 12345 -i 127.0.0.1 -o 9221 -m 127.0.0.1 -n 6379 -x 7 -f 0 -s 0 -w abc -l ./log -r ./rsync_dump -b 512 -d -e
```

#### 同步 source 到 dest

这里写入 shell 方便修改记录参数；
如果是大量数据请自行修改参数 `-r` 和 `-l` 用于修改存储数据的文件夹位置。  
```
[root@todis-client ~]# vim source_to_todis.sh 
#!/bin/bash

pika_port_bin=/root/pika_port
pika_port_ip=10.0.14.195
pika_port_port=9223
source_ip=10.0.14.192
source_port=6379
source_pass=5a7a417f57f24492a9b1773353d34284
dest_ip=10.0.14.194
dest_port=6379

rm rsync_dump/ log/ -rf

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib #gflags

${pika_port_bin} -t ${pika_port_ip} -p ${pika_port_port} -i ${source_ip} -o ${source_port} -m ${dest_ip} -n ${dest_port} -f 0 -s 0 -w ${source_pass}
```

```
sh source_to_todis.sh
```

参考文档：https://github.com/OpenAtomFoundation/pika/wiki/%e5%a6%82%e4%bd%95%e5%8d%87%e7%ba%a7%e5%88%b0Pika3.1%e6%88%963.2

# 附件
## 自己启动一个pika 3.0.16 服务
```
sudo yum install -y gflags glog libaio zstd lbzip2

wget https://todis-tar-and-tools.oss-cn-qingdao.aliyuncs.com/todis-centos7.tar.gz

sudo tar xf todis-centos7.tar.gz -C /

wget https://github.com/OpenAtomFoundation/pika/releases/download/v3.0.16/pika-linux-x86_64-v3.0.16.tar.bz2

tar xf pika-linux-x86_64-v3.0.16.tar.bz2

sudo cp output/bin/pika /todis/bin/pika

sudo sh /todis/todis.sh 
```

## 使用 memtrie_benchmark 写入测试数据
memtrie_benchmark 自动生成测试数据

这里使用 docker 环境，如果不方便使用，可以自行编译 memtier_benchmark

https://github.com/RedisLabs/memtier_benchmark
```
sudo yum install docker -y

yum update systemd

systemctl restart docker

sudo docker run --rm redislabs/memtier_benchmark:latest --help
```

set.sh 脚本
使用 docker：redislabs/memtier_benchmark:latest

num 是写入各类型数据数量

host 是目标 ip

port 是端口

sudo bash set.sh 脚本内容
```
#!/bin/bash

host=10.0.14.205 #注意这里ip地址不要使用localhost, 这里运行了docker localhost指向了 docker:memtier_benchmark
port=6379

num=100000

bin="docker run --rm redislabs/memtier_benchmark:latest"

commom_param="-t 8 -c 1 -s ${host} -p ${port} --distinct-client-seed --random-data --data-size=128 --hide-histogram --key-minimum=1 --key-maximum=100000000 -n ${num}"

echo start set
${bin} ${commom_param} --command="set   __key__ __data__" --key-prefix="kv_"

echo start lpush
${bin} ${commom_param} --command="lpush __key__ __data__" --key-prefix="list_" 

echo start sadd
${bin} ${commom_param} --command="sadd  __key__ __data__" --key-prefix="set_" 

echo start zadd
${bin} ${commom_param} --command="zadd  __key__ __key__ __data__" --key-prefix="" 

echo start hset
${bin} ${commom_param} --command="hset  __key__ __key__ __data__" --key-prefix="hash_"
```

host 使用 localhost 错误如下
```
start set
Writing results to stdout
[RUN #1] Preparing benchmark client...
[RUN #1] Launching threads now...
Connection error: Connection refused
Connection error: Connection refused
Connection error: Connection refused
Connection error: Connection refused
Connection error: Connection refused
Connection error: Connection refused
Connection error: Connection refused
Connection error: Connection refused
```