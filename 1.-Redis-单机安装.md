安装（以 Debian 为例）：

1. `apt-get update`
2. `apt-get install make gcc`
3. `tar -zxvf redis`
4. `make`
5. `cd src && make install`
6. `redis-server redis.conf`

开启远程连接，修改 `redis.conf` 文件，注释掉下面这行：

```
bind 127.0.0.1
```

此时，用 Python 客户端连接会报错：

```
redis.exceptions.ResponseError: DENIED Redis is running in protected mode because protected mode is enabled, 
no bind address was specified, no authentication password is requested to clients. 

In this mode connections are only accepted from the loopback interface. If you want to connect from external computers to Redis you may adopt one of the following solutions: 

1) Just disable protected mode sending the command 'CONFIG SET protected-mode no' from the loopback interface 
by connecting to Redis from the same host the server is running, 
however MAKE SURE Redis is not publicly accessible from internet if you do so.
Use CONFIG REWRITE to make this change permanent. 

2) Alternatively you can just disable the protected mode by editing the Redis configuration file, 
and setting the protected mode option to 'no', and then restarting the server. 

3) If you started the server manually just for testing, restart it with the '--protected-mode no' option. 

4) Setup a bind address or an authentication password. 

NOTE: 

You only need to do one of the above things in order for the server to start accepting connections from the outside.
```

按照提示，最简单的解决办法是将 `protected-mode yes` 中的 `yes` 修改为 `no`。

此时使用 `redis-server redis.conf` 启动后，不会自动后台运行，需要修改 `daemonize no`，将 `no` 改为 `yes`。