# 安装

## 编译安装常用命令

0. 一般情况下，编译安装的nginx默认目录

```
/usr/local/nginx/sbin
```

所有命令都在nginx目录`/usr/local/nginx/sbin`执行

1. 查看nginx版本号

   ```
   ./nginx -v
   ```

2. 启动nginx

   ```
   ./nginx
   ```

3. 关闭nginx

   ```
   ./nginx -s stop
   ```

4. 重新加载配置

   ```
   ./nginx -s reload
   ```

   

# 配置

> 编译安装nginx配置文件路径：`/usr/local/nginx/conf/nginx.conf`

> yum安装nginx配置文件路径：`/etc/nginx/nginx.conf`

`nginx.conf`文件分为三部分：第一部分为**全局块**；第二部分为**events块**；第三部分为**http块**

## 全局块

从文件开始到events块之间的内容，主要会设置一些影响nginx服务器整体运行的配置指令，主要包括配置运行nginx服务器的用户(组)、允许生成的worker process数，进程PID存放路径、日志存放路径和类型以及配置文件的引入等。

**worker process**值越大，可以支持的并发处理量也越多。

## events块

events块涉及的指令主要影响nginx服务器与用户的网络连接，常用的设置包括是否开启对多`work process`下的网络连接进行序列化，是否允许同时接收多个网络连接，选取哪种事件驱动模型来处理连接请求，每个`word process`可以同时支持的最大连接数等。

```
worker_connections 1024; // 每个work process最大支持1024个连接
```



## http块

代理、缓存和日志定义等绝大部分功能和第三方模块的配置都在这里。`http`块也可以包括`http全局块`、`server块`。

### http全局块

配置的指令包括文件引入、MIME-TYPE定义、日志自定义、连接超时时间、单连接请求数上限等。

### server块

server块和虚拟主机有关，从用户角度看，一个server和一台独立的硬件主机完全一样。

每个http块可以包括多个server块，而每个server块相当于一个虚拟主机，可以分为全局server块，以及可以同时包含多个location块。

#### 全局server块

最常见的配置是本虚拟机主机的监听配置和本虚拟主机的名称或IP配置。

#### location块

一个server块可以配置多个location块。主要作用是基于nginx服务器接收到的请求字符串，对虚拟主机名称之外的字符串进行匹配，对特定的请求进行处理。地址定向、数据缓存和应答控制等功能，还有许多第三方模块的配置也在这里进行。

# 配置实例

## 反向代理





























