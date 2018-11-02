centos下推荐使用yum包管理器来安装软件

### 为yum设置软件源

1. 备份
```
mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
```

2. 下载新的CentOS-Base.repo 到/etc/yum.repos.d/

```
curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo
```
3、之后运行yum makecache生成缓存



### Nginx安装
```
yum install nginx
```


### Mysql安装

### Redis安装

### PHP安装
对centos系统不太熟练的同学，这里推荐使用webtatic来安装php



