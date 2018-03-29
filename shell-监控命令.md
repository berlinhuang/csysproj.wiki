#### cpu信息
> 查看物理cpu个数

grep 'physical id' /proc/cpuinfo | sort -u
> 查看核心数量

grep 'core id' /proc/cpuinfo | sort -u | wc -l
> 查看线程数

grep 'processor' /proc/cpuinfo | sort -u | wc -l

#### 磁盘空间
> du -h --time --max-depth=1 | sort -hr                       (disk usage)按大小排序目录
  - sort -h : human readable numgers (e.g.,2K 1G)
  - sort -r : 逆序

> df -h 

> lsblk            (list block devices)

#### 抓包
> sudo tcpdump -i ens33 -nns0 dst host 163.177.151.110

> sudo tcpdump -i ens33 -nns0  host 163.177.151.110

> sudo tcpdump -i any -nns0 host 163.177.151.110

> sudo tcpdump -i ens33 -nnA 'dst host 163.177.151.110' or 'src host 163.177.151.110'

#### 线程相关
> 线程参数
```
THREAD DISPLAY
   H      Show threads as if they were processes.
   -L     Show threads, possibly with LWP and NLWP columns.
   m      Show threads after processes.
   -m     Show threads after processes.
   -T     Show threads, possibly with SPID column.
```

```
USER    用户名
UID    用户ID（User ID）
PID    进程ID（Process ID）
PPID    父进程的进程ID（Parent Process id）
SID    会话ID（Session id）
%CPU    进程的cpu占用率
%MEM    进程的内存占用率
VSZ    进程所使用的虚存的大小（Virtual Size）
RSS    进程使用的驻留集大小或者是实际内存的大小，Kbytes字节。
TTY    与进程关联的终端（tty）
STAT    进程的状态：进程状态使用字符表示的（STAT的状态码）
R 运行    Runnable (on run queue)            正在运行或在运行队列中等待。
S 睡眠    Sleeping                休眠中, 受阻, 在等待某个条件的形成或接受到信号。
I 空闲    Idle
Z 僵死    Zombie（a defunct process)        进程已终止, 但进程描述符存在, 直到父进程调用wait4()系统调用后释放。
D 不可中断    Uninterruptible sleep (ususally IO)    收到信号不唤醒和不可运行, 进程必须等待直到有中断发生。
T 终止    Terminate                进程收到SIGSTOP, SIGSTP, SIGTIN, SIGTOU信号后停止运行运行。
P 等待交换页
W 无驻留页    has no resident pages        没有足够的记忆体分页可分配。
X 死掉的进程
< 高优先级进程                    高优先序的进程
N 低优先    级进程                    低优先序的进程
L 内存锁页    Lock                有记忆体分页分配并缩在记忆体内
s 进程的领导者（在它之下有子进程）；
l 多进程的（使用 CLONE_THREAD, 类似 NPTL pthreads）
+ 位于后台的进程组 
START    进程启动时间和日期
TIME    进程使用的总cpu时间
COMMAND    正在执行的命令行命令
NI    优先级(Nice)
PRI    进程优先级编号(Priority)
WCHAN    进程正在睡眠的内核函数名称；该函数的名称是从/root/system.map文件中获得的。
FLAGS    与进程相关的数字标识
```

> 查看线程的pid cpu lwp(线程id) args(启动命令)
- ps -eL -o pid,%cpu,lwp,args|grep "...."

```shell
[fps@ trunk_131 trunk]$ ps -eL -o pid,%cpu,lwp,args|grep "trunk_gate -s WorldGate --GateId=0"
PID %CPU   LWP COMMAND
 9847  0.0  9847 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0  9864 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0  9881 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0  9885 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.1  9886 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0  9887 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0  9888 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0  9889 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.1  9890 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.2  9891 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0 10191 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.0 10192 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.2 10193 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.2 10194 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
 9847  0.2 10195 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
13803  0.0 13803 grep --color=auto trunk_gate -s WorldGate --GateId=0
[fps@ trunk_131 trunk]$ 

```

> 显示相关线程信息
- ps H -eo user,pid,ppid,tid,time,%cpu,cmd --sort=%cpu |grep "..."
- 参数'H'，显示线程相关的信息
- -e此参数的效果和指定"A"参数相同 显示所有
- -o用户自定义格式
```shell
[fps@ trunk_131 trunk]$ ps H -eo user,pid,ppid,tid,time,%cpu,cmd --sort=%cpu |grep "trunk_gate -s WorldGate --GateId=0"
USER       PID  PPID   TID     TIME %CPU CMD
fps       9847  9791  9847 00:00:00  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9864 00:00:04  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9881 00:00:00  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9885 00:00:01  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9887 00:00:02  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9888 00:00:00  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9889 00:00:03  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791 10191 00:00:00  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791 10192 00:00:01  0.0 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps      15589  9656 15589 00:00:00  0.0 grep --color=auto trunk_gate -s WorldGate --GateId=0
fps       9847  9791  9886 00:00:07  0.1 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9890 00:00:08  0.1 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791  9891 00:00:20  0.2 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791 10193 00:00:18  0.2 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791 10194 00:00:19  0.2 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m
fps       9847  9791 10195 00:00:19  0.2 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_gate -s WorldGate --GateId=0 --LocalIP=192.168.51.131 --ClientTimeOut=20m

```

> ps -eLf --sort -pmem |grep "trunk_server -s WorldServer"
```
UID        PID  PPID   LWP  C NLWP STIME TTY          TIME CMD
fps      24128 24074 24128  0   43 14:46 ?        00:00:00 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_server -s WorldServer
fps      24128 24074 24154  0   43 14:46 ?        00:00:00 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_server -s WorldServer
fps      24128 24074 24171  0   43 14:46 ?        00:00:00 /usr/local/mmo/trunk/Server/RunMonitor/../trunk_server -s WorldServer

```
