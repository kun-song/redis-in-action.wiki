至少需要 6 个节点，3 主 3 备，以两台机器为例。

## 准备

分别在 A B 机器上安装 redis，然后创建 `/redis-cluster` 文件夹，将 `redis.conf` 分别拷贝到这个文件夹，并按照如下方式修改配置：

```
#bind 127.0.0.1

protected-mode no
daemonize yes

cluster-enabled yes
cluster-node-timeout 5000
appendonly yes

port 7000
cluster-config-file nodes.conf
```

## 配置、启动 redis 实例

* 在 A 的 `/redis-cluster` 文件夹中创建 6000 7000 8000 三个文件夹，然后将 `redis.conf` 分别拷贝进去，并执行端口替换：`:%s/6379/6000/g`
* 在 B 的 `/redis-cluster` 文件夹中创建 6001 7001 8001 三个文件夹，然后将 `redis.conf` 分别拷贝进去，并执行端口替换：`:%s/6379/6001/g`

在 A B 分别启动 3 个 redis 实例：`redis-server 6000/redis.conf`。

## 配置、创建集群

redis cluster 创建需要使用源码中的 `src/redis-trib.rb` 工具，该工具需要 Ruby 环境和 `redis-3.2.2.gem` 文件（`gem install redis-3.2.2.gem`），安装后即可创建集群：

```
./redis-trib.rb create --replicas 1 100.114.231.142:7000 100.114.231.142:8000 100.114.231.142:6000 100.114.225.66:7001 100.114.225.66:8001 100.114.225.66:6001
```

* `redis-trib.rb create` 表明使用创建功能
* `--replicas 1` 每个 master 只有 1 个 slave
* 剩下的是 `IP:PORT`，以空格分隔

该命令执行后，会有如下提示：

```
>>> Creating cluster
>>> Performing hash slots allocation on 6 nodes...
Using 3 masters:
100.114.231.142:7000
100.114.225.66:7001
100.114.231.142:8000
Adding replica 100.114.225.66:8001 to 100.114.231.142:7000
Adding replica 100.114.231.142:6000 to 100.114.225.66:7001
Adding replica 100.114.225.66:6001 to 100.114.231.142:8000
M: 19c287b4e90c59e0ae04e109cc5ac1981a81df93 100.114.231.142:7000
   slots:0-5460 (5461 slots) master
M: bc790a8169c88227e5bb0af39d78a93957821c05 100.114.231.142:8000
   slots:10923-16383 (5461 slots) master
S: 4b364ef43a5e4145f873c02a987fbbbd6af8f9b9 100.114.231.142:6000
   replicates 6954d1afdf167b51685176fd661d4a2c483fc528
M: 6954d1afdf167b51685176fd661d4a2c483fc528 100.114.225.66:7001
   slots:5461-10922 (5462 slots) master
S: 7afd33f0a2f0d207e21ef3179fa4884aad234fc0 100.114.225.66:8001
   replicates 19c287b4e90c59e0ae04e109cc5ac1981a81df93
S: c06925adc4ebffaed04a435a5e6893f7716f0681 100.114.225.66:6001
   replicates bc790a8169c88227e5bb0af39d78a93957821c05
Can I set the above configuration? (type 'yes' to accept): 
```

表明已经选出了 3 个 master 节点和 3 个 slave 节点，主备之间的关系也确定了，输入 `yes` 以接受该方式，过一会即可完成：

```
>>> Nodes configuration updated
>>> Assign a different config epoch to each node
>>> Sending CLUSTER MEET messages to join the cluster
Waiting for the cluster to join..
>>> Performing Cluster Check (using node 100.114.231.142:7000)
M: 19c287b4e90c59e0ae04e109cc5ac1981a81df93 100.114.231.142:7000
   slots:0-5460 (5461 slots) master
   1 additional replica(s)
S: 4b364ef43a5e4145f873c02a987fbbbd6af8f9b9 100.114.231.142:6000
   slots: (0 slots) slave
   replicates 6954d1afdf167b51685176fd661d4a2c483fc528
M: 6954d1afdf167b51685176fd661d4a2c483fc528 100.114.225.66:7001
   slots:5461-10922 (5462 slots) master
   1 additional replica(s)
S: c06925adc4ebffaed04a435a5e6893f7716f0681 100.114.225.66:6001
   slots: (0 slots) slave
   replicates bc790a8169c88227e5bb0af39d78a93957821c05
S: 7afd33f0a2f0d207e21ef3179fa4884aad234fc0 100.114.225.66:8001
   slots: (0 slots) slave
   replicates 19c287b4e90c59e0ae04e109cc5ac1981a81df93
M: bc790a8169c88227e5bb0af39d78a93957821c05 100.114.231.142:8000
   slots:10923-16383 (5461 slots) master
   1 additional replica(s)
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
```

## 验证

安装完成后，最简单的验证方式是使用 `redis-cli` 工具：

在 A 上执行 `redis-cli -c -p 6000`，进行如下操作：

```
127.0.0.1:6000> set for bar
-> Redirected to slot [11274] located at 100.114.231.142:8000
OK
100.114.231.142:8000> set hello world
-> Redirected to slot [866] located at 100.114.231.142:7000
OK
100.114.231.142:8000> get for
"bar"
100.114.231.142:8000> get hello
-> Redirected to slot [866] located at 100.114.231.142:7000
"world"
100.114.231.142:7000> set a b
-> Redirected to slot [15495] located at 100.114.231.142:8000
OK
100.114.231.142:8000> set c d
-> Redirected to slot [7365] located at 100.114.225.66:7001
OK
100.114.225.66:7001> get c
"d"
```

可以看到，根据 key 的不同，该 key 将被分配在不同的 redis master node 上。

`./redis-trib.rb check 100.114.231.142:6000` 可以随时检查集群各节点的状态。
