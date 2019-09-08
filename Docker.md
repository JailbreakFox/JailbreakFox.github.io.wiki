provided by xuyanghe
data: 2019-09-08 

这里以shadowsocks为例
### 镜像操作
1 镜像搜索  
```sh
docker search 镜像包(shadowsocks)  
```

2 镜像拉取  
```sh
docker pull 搜索到的镜像包(mritd/shadowsocks)
```

### 容器操作
1 容器新建与启动
```sh
docker run -dt --name ss-server -p 6443:6443 mritd/shadowsocks -s "-s 0.0.0.0 -p 6443 -m chacha20-ietf-poly1305 -k test123"

docker run参数解释：
-d  后台运行容器，并返回容器ID
-t 为容器重新分配一个伪输入终端，通常与 -i 同时使用;--name 为容器指定一个名称
-p 指定端口映射，格式为：主机(宿主)端口:容器端口

shadowsocks-libev字符串参数解释：
-s shadowsocks-libev 参数字符串
-p ss的运行端口
-m ss的加密方式
-k ss客户端密码
````

2 容器查看
```sh
docker ps -a
```

3 容器终止与启动
```sh
#启动
docker 容器名(ss-server) start
#终止
docker 容器名(ss-server) stop
```

4 容器交互式终端
```sh
docker attach 容器名(ss-server)
```

5 容器删除
```sh
docker remove 容器名(ss-server)
```