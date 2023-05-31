**文档对应 linux 系统为 centos7**

**需要两台主机：**
todis 和 dcompact 分别部署在不同主机上

## 1、下载安装（两台主机都需要执行）
下载
```
wget https://todis-tar-and-tools.oss-cn-qingdao.aliyuncs.com/todis-centos7.tar.gz

tar xf todis-centos7.tar.gz -C /
```
安装依赖

**zstd 必须安装，否则运行中间可能出错**
```
yum install -y gflags glog libaio zstd
```

## 2、启动 todis
#### 2.1 修改配置
- todis_instance_01 是 todis 实例的名字，分布式计算节点使用，需要具有唯一性。
- todis_instance_ip 是 todis 实例 ip 地址，用于分布式计算节点挂载 nfs。
- todis_dcompact_ip 是使用的分布式计算节点 ip 地址。

操作参考：sed 或 vim 选择一种方式修改即可
```
命令行操作修改
sed -e "s/todis_instance_01/todis_instance_01/g" -i /todis/conf/side-plugin.json
sed -e "s/todis_instance_ip/10.0.14.203/g" -i /todis/conf/side-plugin.json
sed -e "s/todis_dcompact_ip/10.0.14.202/g" -i /todis/conf/side-plugin.json

vim 修改文件内容：
vim /todis/conf/side-plugin.json
    "instance_name": "todis_instance_01",
    ...
    "nfs_mnt_src": "todis_instance_ip:/todis/data",
    ...
    "http_workers": [
          {
            "url": "http://todis_dcompact_ip:8000/dcompact",
```

#### 2.2 安装 nfs
todis 使用分布式 compact，需要配置 nfs 服务
当前配置默认是 todis 所在主机提供该服务
```
sudo yum install epel-release -y 
sudo yum install libaio libcurl nfs-utils -y

echo "/todis/data *(rw,async,no_root_squash,fsid=1,insecure)" >> /etc/exports
# 增加服务器线程数
sudo sed -i  's/#\[nfsd\]/\[nfsd\]/g' /etc/nfs.conf
sudo sed -i  's/# threads=8/threads=64/g' /etc/nfs.conf
sudo systemctl enable --now nfs-server
```

#### 2.3 启动服务
```
sh /todis/todis.sh
```


## 3、启动 dcompact
输出错误信息 log 为：/todis/stdlog/stderr. 方便调试可以注释掉脚本输出重定向
```
sh /todis/dcompact.sh
```

# 附件说明
#### todis 相关目录
```
/todis         todis 安装目录
/todis/data    todis 数据
/todis/conf    todis 配置文件
/todis/infolog todis 不同数据类型运行 log
/todis/lib     todis 运行依赖库
/todis/web     todis 运行状态网页默认首页文件目录
```