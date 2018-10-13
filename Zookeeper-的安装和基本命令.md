###   背景介绍
  spring boot 的分布式RPC服务， 目前的一个方案是spring boot + zookeeper + dubbo。 这个方案在测试中的应用可以是实现自动化测试用例分布式执行，提高测试用例执行效率
### Zookeeper 安装
    brew update
    brew install zookeeper
    .......
    ==> Summary
    🍺 /usr/local/Cellar/zookeeper/3.4.12: 242 files, 32.9MB

#### zookeeper 的配置
    cd /usr/local/etc/zookeeper/
    ls
    defaults		zoo.cfg
    log4j.properties zoo_sample.cfg

zoo.cfg 为配置文件

    clientPort=2181   --- 默认端口号
#### zookeeper 命令
1. zkServer

        --status  -- 查看状态
        --start -- 启动服务
2. zkCli -- zk的命令行模式， cmd 中直接输入zkCli ，讲链接本地的zookeeper

        bogon:bin zhangling$ zkcli
        Connecting to localhost:2181
        Welcome to ZooKeeper!
        JLine support is enabled
        
        WATCHER::
        
        WatchedEvent state:SyncConnected type:None path:null
        [zk: localhost:2181(CONNECTED) 0]
    1. 查看目前zookeeper 注册的服务
    
            输入命令行如下：
            [zk: localhost:2181(CONNECTED) 1] ls /      --注释 ls 命令
            [dubbo, zookeeper]      --显示根目录的两个znode
            
            [zk: localhost:2181(CONNECTED) 2] ls /dubbo
            [com.dubboDemo.services.UserService]    -- 显示注册的dubbo 服务
            
            [zk: localhost:2181(CONNECTED) 3] ls /dubbo/com.dubboDemo.services.UserService
            [consumers, configurators, routers, providers]   --- 显示dubbo 服务的具体的分类信息
            
            [zk: localhost:2181(CONNECTED) 6] ls /dubbo/com.dubboDemo.services.UserService/providers
            [dubbo%3A%2F%2F10.11.8.163%3A20880%2Fcom.dubboDemo.services.UserService%3Fanyhost%3Dtrue%26application%3Dprovider%26dubbo%3D2.5.3%26interface%3Dcom.dubboDemo.services.UserService%26methods%3DgetUser%26pid%3D36832%26side%3Dprovider%26timestamp%3D1539337236361]
            
            [zk: localhost:2181(CONNECTED) 5] ls /dubbo/com.dubboDemo.services.UserService/consumers  --- 显示消费者信息
            [consumer%3A%2F%2F10.11.8.163%2Fcom.dubboDemo.services.UserService%3Fapplication%3Dconsumer%26category%3Dconsumers%26check%3Dfalse%26dubbo%3D2.5.3%26interface%3Dcom.dubboDemo.services.UserService%26methods%3DgetUser%26pid%3D37164%26side%3Dconsumer%26timestamp%3D1539338982580] 
            
                
            
    
