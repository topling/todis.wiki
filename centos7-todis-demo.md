共有两台主机：todis 所在主机、分布式计算节点 dcompact 所在主机

## 1、下载安装
下载
```
wget https://todis-tar-and-tools.oss-cn-qingdao.aliyuncs.com/todis-centos7.tar.gz

tar xf todis-centos7.tar.gz -C /
```
安装依赖
```
yum install -y gflags glog libaio
```

## 2、启动 todis
#### 2.1 修改配置
- pika_instance_01 是pika 实例的名字，分布式计算节点使用，需要具有唯一性。
- pika_instance_ip 是 pika 实例 ip 地址，用于分布式计算节点挂载 nfs。
- pika_dcompact_ip 是使用的分布式计算节点 ip 地址。

操作参考：
```
sed -e "s/pika_instance_01/pika_instance_01/g" -i /todis/conf/side-plugin.json
sed -e "s/pika_instance_ip/10.0.14.203/g" -i /todis/conf/side-plugin.json
sed -e "s/pika_dcompact_ip/10.0.14.202/g" -i /todis/conf/side-plugin.json

vim /pika/conf/side-plugin.json
    "instance_name": "pika_instance_1",
    ...
    "nfs_mnt_src": "pika_instance_1_ip:/pika/data",
    ...
    "http_workers": [
          {
            "url": "http://pika_dcompact_ip:8000/dcompact",
```

#### 2.2 安装 nfs
pika 使用分布式 compact，需要配置 nfs 服务
当前配置默认是 pika 所在主机提供该服务
```
sudo yum install epel-release -y 
sudo yum install libaio libcurl nfs-utils -y

echo "/pika/data *(rw,async,no_root_squash,fsid=1,insecure)" >> /etc/exports
# 增加服务器线程数
sudo sed -i  's/#\[nfsd\]/\[nfsd\]/g' /etc/nfs.conf
sudo sed -i  's/# threads=8/threads=64/g' /etc/nfs.conf
sudo systemctl enable --now nfs-server
```

#### 2.3 启动服务
```
sh /todis/pika.sh
```


## 3、启动 dcompact
输出错误信息 log 为：/pika/stdlog/stderr. 方便调试可以注释掉脚本输出重定向
```
sh /todis/dcompact.sh
```

# 附件说明
#### todis 相关目录
```
/todis todis 安装目录
/todis/data  pika 数据
/todis/conf  pika 配置文件
/todis/infolog pika 不同数据类型运行 log
/todis/lib   pika 运行依赖库
/todis/web   pika 运行状态网页默认首页文件目录
```