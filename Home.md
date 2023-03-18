# 环境安装

> 操作系统：linux
>
> 角色权限：root
>
> 安装&部署：docker

## 开启docker远程连接

编辑我们服务器上的docker文件

```bash
vim /usr/lib/systemd/system/docker.service
```

修改以ExecStart开头的行（centos 7）

```bash
-H tcp://0.0.0.0:2375 -H unix://var/run/docker.sock 
```

修改后保存文件，然后重启docker

```bash
systemctl daemon-reload
service docker restart
```

## 安装 mysql

```bash
docker run -it -d--name mysql -p 3306:3306 \
-d --restart=always \
-v /root/mysql/data:/var/lib/mysql \
-v /root/mysql/config:/etc/mysql/conf.d \
-e MYSQL_ROOT_PASSWORD=root \
-e TZ=Asia/Shanghai --privileged=true \
mysql:8.0.30 \
--lower_case_table_names=1
```

云服务器开放3306端口后，**开启远程连接**访问允许：

- 进入mysql容器内部：

```bash
 docker exec -it mysql bash
```

- 连接服务器：

```bash
mysql -u root -p
```

- 看当前所有数据库：

```bash
show databases;
```

- 进入mysql数据库：

```bash
use mysql;
```

- 查看mysql数据库中所有的表：

```bash
show tables;
```

- 查看user表中的数据：

```bash
select Host, User from user;
```

- 修改user表中的Host：

```bash
update user set Host='%' where User='root';
```

- 最后刷新一下：

```bash
flush privileges;
```


## 安装 nacos

```bash
docker run -it --name nacos -p 8848:8848 -p 9848:9848 -p 9849:9849 \
-d --restart=always \
--env MODE=standalone \
nacos/nacos-server:v2.1.0
```

管理界面：http://your_ip:8848/nacos

## 安装 redis

```bash
mkdir -p /root/redis/conf/
vim /root/redis/conf/redis.conf
```

redis.conf内容如下：

```bash
bind 0.0.0.0
protected-mode yes
port 6379
tcp-backlog 511
timeout 0
tcp-keepalive 0
loglevel notice
logfile ""
databases 16
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes
dbfilename dump.rdb
dir ./
requirepass root
```

其中:

- `requirepass root`的root为redis访问密码（7.0+），可根据自己的需求设置。
- `bind 0.0.0.0`为访问IP（这里设置任何ip都可访问），可根据自己需求修改。

```bash
docker run -it --name redis -p 6379:6379 \
-d --restart=always \
-v /root/redis/conf:/usr/local/etc/redis \
-e TZ=Asia/Shanghai --privileged=true \
redis:7.0 \
redis-server /usr/local/etc/redis/redis.conf
```

推荐使用redis可视化工具：Another Redis Desktop Manager 管理

## 安装 minio

```bash
docker pull minio/minio
mkdir -p /root/minio/data
chmod  -R 777 /root/minio/data
```

```bash
docker run -it -p 9000:9000 -p 9090:9090 \
--name minio \
-d --restart=always \
-e "MINIO_ACCESS_KEY=minioadmin" \
-e "MINIO_SECRET_KEY=minioadmin" \
-e TZ=Asia/Shanghai --privileged=true \
-v /root/minio/data:/data \
-v /root/minio/config:/root/.minio \
minio/minio server \
/data --console-address ":9090" -address ":9000"
```

控制台访问：http://your_ip:9090/ ；上传服务器地址：http://your_ip:9000/ ，端口号可自行修改。

账号&密码：**minioadmin**，可在`MINIO_ACCESS_KEY`和`MINIO_SECRET_KEY `自行修改。

本项目的bucket：**douyin-cloud**

## 安装 mongodb

```bash
mkdir -p /root/mongodb/data
chmod  -R 777 /root/mongodb/data
```

```bash
docker run -it --name mongodb -p 27017:27017 \
-v /root/mongodb/data:/data/db --privileged=true \
-e TZ=Asia/Shanghai \
-d --restart=always \
mongo:4.2.8
```

创建用户

```bash
docker exec -it mongodb bash
#进入mongo
mongo
#进入admin的数据库
use admin
#创建管理员用户
db.createUser({user: "root",pwd: "root",roles: ["root"]})
```

![image-20230120221720457](https://img-blog.csdnimg.cn/f42b8b74435a4af397ce01251201b575.png)

**开启Mongodb的远程连接**

回到`mongodb` 的容器当中（在上述步骤后，按Ctrl+c可以退出操作mongodb，返回容器）

```bash
#更新源
apt-get update
#安装 vim
apt-get install vim
#修改 mongo 配置文件
vim /etc/mongod.conf.orig
```

将其中的`bindIp: 127.0.0.1`注释掉`# bindIp: 127.0.0.1` 或者改成`bindIp: 0.0.0.0`
即可开启远程连接。最后，记得在宿主机/服务器开放端口`27017`！

修改mongodb的tcp_keepalive_time为最佳时间（120ms）

```bash
sudo sysctl -w net.ipv4.tcp_keepalive_time=120
```

## 安装 rabbitmq

⚠ **安装之前，务必在云服务上部署需在安全组开通一下端口：15672、5672、25672、61613、1883。**

- 15672(UI页面通信口)、5672(client端通信口)、25672(server间内部通信口)、61613(stomp 消息传输)、1883(MQTT消息队列遥测传输)。

```bash
docker run -it --name rabbitmq \
-p 15672:15672 -p 5672:5672 -p 25672:25672 -p 61613:61613 -p 1883:1883 \
-d --restart=always \
-e RABBITMQ_DEFAULT_USER=admin \
-e RABBITMQ_DEFAULT_PASS=admin \
rabbitmq:management
```

参数解释：本条命令包括安装Web页面管理的 rabbitmq:management组件，账号和密码都为 admin ；-p 后面参数表示公网IP地址的端口号对应容器内部的端口号。

rabbitmq默认**账号**和**密码**是:guest ，**默认情况只能在 localhost访问**，所以我们需要通过刚才创建的admin用户进行登录。

输入 http://your_ip:15672/ 即可完成访问rabbitmq控制台，账号和密码都为**admin**。

本项目需Add a new virtual host：**douyin-cloud**

## docker镜像部署

进入对应文件夹输入命令

```bash
docker build -t douyin-gateway . 
docker build -t douyin-user . 
docker build -t douyin-middleware . 
docker build -t douyin-vlog . 
docker build -t douyin-fans . 
docker build -t douyin-comment . 
```

部署运行运行镜像

```bash
docker run -d --net=host --name douyin-gateway -p 8888:8888 douyin-gateway:latest
docker run -d --net=host --name douyin-user -p 8081:8081 douyin-user:latest
docker run -d --net=host --name douyin-middleware -p 8082:8082 douyin-middleware:latest
docker run -d --net=host --name douyin-vlog -p 8083:8083 douyin-vlog:latest
docker run -d --net=host --name douyin-fans -p 8084:8084 douyin-fans:latest
docker run -d --net=host --name douyin-comment -p 8085:8085 douyin-comment:latest
```

## 微服务版本参考

![在这里插入图片描述](https://img-blog.csdnimg.cn/85060764129e408a8ce09acbc9cd73e5.png)
![在这里插入图片描述](https://img-blog.csdnimg.cn/b66d5459b05e46f48d8092d37b4d4beb.png)

⚠本项目的nacos 升级了版本：V2.0.3-->V 2.1.0
