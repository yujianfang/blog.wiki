# 影响服务器性能的因素
从这几方面看
(QPS  TPS
并发数量&使用率
磁盘IO (fashion IO(吞吐量比普通的高))
)
最好不要在主库上进行数据库备份(大型活动前取消计划)
主要影响因素:
sql查询速度、服务器硬件、网卡流量、磁盘IO
## 超高的QPS和TPS (QPS 每秒处理的查询量)
风险:效率低下的sql查询
## 大量的并发和超高的CPU使用率
风险:
大量的并发:数据库连接数被占满(max_connections(默认100))
超高的CPU使用率:因CPU资源耗尽而出现宕机
## 磁盘IO
风险:
  磁盘IO性能突然下降(使用更快的磁盘设备)
 其他大量消耗磁盘性能的计划任务(调整计划任务,做好磁盘维护)
## 网卡流量
风险:
 网卡IO被占满
如何避免无法连接数据库的情况:
 1.  减少从服务器的数量
 2. 进行分级缓存
 3. 避免使用 "select* " 查询
 4. 分离业务网络和服务网络
##大表
定义
1. 记录行巨大,单表超过千万行
2. 表数据文件巨大,表数据文件超过10G
大表对查询的影响:
  慢查询:很慢在一定的时间内过滤出所需要的数据
  大表对DDL操作的影响
 建立索引需要很长时间
 mysql <5.5 建立索引会锁表
 ,mysql>5.5 不会锁表但会引起主从延迟
修改标表结构需要长时间锁表
风险: 会造成长时间的主从延迟   影响正常的数据操作

如何处理数据库中的大表
1. 分库分表把一张大表分成多个小表
难点:
 分表主键的选择
分表后跨分区数据的查询和统计
2. 大表的历史数据归档(减少对前后端业务的影响)
难点: 归档时间点的选择  如何进行归档操作
## 大事务
sql标准中定义的四中隔离级别 
1. 未递交读(READ UNCOMMITED)
2. 已提交读(READ COMMITED)
3. 可重复读(REPEATABLE READ)
4. 可串行化(SERIALIZABLE)
查看事务隔离级别 : " show variables like '%iso%' "
改变事务隔离级别:"set sesstion tx_isolation='read-committed'"

定义: 运行时间比较长,操作的数据比较多的事务成为大事务
风险: 锁定太多数据,造成大量的阻塞和锁超时 回滚时时间较长,执行时间长,容易造成主从延迟
### 如何处理大事务
  1. 避免一次处理太多的数据
2. 移除不必要在事务中的select操作
# 性能影响因素
1.服务器硬件
2.服务器系统
3.数据库存储引擎的选择
4.数据库参数配置(高)
5.  数据结构设计和sql语句
#如何针对问题进行服务器性能优化
## cup资源和可用内存大小
出现IO瓶颈(增大子内存)
web型应用 核心数量比频率更重要(并发高)
要使用多核cpu,需使用新版mysql
#centOS 内核优化参数
书籍推荐 linux性能优化大师
内核相关参数(/etc/sysctl.conf)
net.core.somaxconn=65535
net.core.net_dev_max_backlog=65535
net.ipv4.tcp_max_syn_backlog=65532
##控制tcp连接的等待时间 
用于加速tcp连接的回收
net.ipv4.tcp_fin_timeout = 10
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_tw_recycle = 1
## tcp连接接收和发送缓冲器的默认值及最大值
net.core.wmem_default = 87380
net.core.wmen_max = 16777216
net.core.rmen_default = 87380
net.core.rmem_max = 16777216
## 减少失效tcp连接回收时间的参数(默认值太大,改小一些)
net.ipv4.tcp_keepalive_time = 120 (单位为s)
net.ipv4.tcp_keepalive_intvl = 30 
net.ipv4.tcp_keepalive_probes = 3
##内核相关参数(/etc/sysctl.conf)
kernel.shmmax = 4394967295
linux内核参数中最重要的参数之一,用于定义单个共享内存段的最大值
注意: 
1. 参数应该足够大,以便在一个共享内存段中容纳下种鸽innodb缓冲池大小
2. 这个值的大小对于64位linux系统,可取的最大值为物理内存-1byte,建议值为大于物理内存的一半,一般取值大于Innodb缓冲池的大小即可,可以取物理内存 -1byte
vm.swappiness = 0(除非虚拟内存完全满了,否则不要使用交换区)
这个参数当内存不足时对性能产生比较明显的影响。

## 增加资源限制 (/etc/security/limit.conf)
 *  soft nofile 65535
 * hard nofile 65535
加到limit.conf文件的末尾即可
*表示对所有用户有效 soft 当前系统生效   hard 系统所能设定的最大值  nofile 所限制的资源是打开文件的最大数目  65535 限制的数量
这个文件修改需要重启操作系统有效
## 磁盘调度策略(/sys/block/devname/queue/scheduler)
cat /sys/block/sda/queue/scheduler  noop anticipatory deadline [cfq]
磁盘调度策略: noop(电梯调度策略)  deadline (截止时间调度策略)  anticipatory (预料I/O调度策略)  cfp(适合于桌面系统)
改变磁盘调度策略
echo 'schedulername' > /sys/block/devname/queue/scheduler 
例
echo deadline  > /sys/block/devname/queue/scheduler 
查看磁盘调度策略
# 文件系统
## ext3/4 系统挂载参数 (/etc/fstab)
  data = writeback |ordered |journal   
writeback (源数据与日志数据,并不同步,推荐)  ordered(源数据,更安全) journal(最慢,不推荐)
noatime ,nodiratime 
例 /dev.sda1/ext4 noatime,nodiratime,data=writeback 1 1
# mysql常用存储引擎 MyISAM
MyISAM 存储引擎表由MYD和MYI组成
## 特性:

- 并发性与锁级别 (对整个表加锁,读取和写入是互斥的,对读写混合型并发性不好,只读并发性较好)
- 表损坏修复 (可能对数据丢失)
 check table tablename (表检查)
repair table tablename
建表 需要用engine=engineName
- myISAM表支持索引类型
- MyISAM表支持数据压缩
myisampack -b -f tablename (表数据小压缩不但不会变小,还会增大,压缩后只能读不能写)
## 限制
版本< Mysql5.0 时默认表大小为4G
如修改大表则需要修改 MAX_Rows 和 AVG_ROW_LENGTH
版本 > 5.0 默认支持 256TB
## 适用场景
- 非事务型应用
- 只读类应用
- 空间类应用
# MySQL常用存储引擎之Innodb
 MySQL5.5及之后版本默认为Innodb
Innodb适用表空间进行 数据存储
由inodb_file_per_table 决定 ON:独立表空间:tablename.ibd ; OFF:系统表空间:ibdataX
## 系统表空间和独立表空间如何选择(默认是系统表空间)
比较:
- 系统表空间无法简单的收缩文件大小 
- 独立表空间可以通过 optimize table 命令收缩系统文件 (不影响表的访问)
- 系统表空间会产生IO瓶颈
- 独立表空间可以同时向多个文件刷新数据
建议
_- 对 Innodb使用独立表空间
## 表转移步骤
把原来存于系统表空间的表转移到独立表空间的方法
1. 使用mysqldump导出所有数据库表数据
2. 停止MySQL 服务,修改参数,并删除Innodb相关文件
3. 重启MySQL服务,重建Innodb系统表空间
4. 重新导入数据
