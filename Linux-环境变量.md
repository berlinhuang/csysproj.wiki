# 环境变量配置文件
### 1. 用户环境变量
> ~/.bashrc     （bash run contorl）
1. 定义rm cp mv的alias别名
2. 调用/etc/bashrc

> ~/.bash_profile
1. 调用~/.bashrc文件
2. 在PATH变量后面加入":$HOME/bin"目录

### 2. 全局环境变量
> /etc/profile
1. 定义USER变量、LOGNAME变量、MAIL变量、PATH变量、HOSTNAME变量、HISTSIZE变量
2. 定义系统默认权限umask
3. 调用/etc/profile.d/*.sh文件

> /etc/bashrc
1. 定义PS1(命令提示符)变量
2. umask
3. 定义PATH变量
4. 调用/etc/profile.d/*.sh文件

> /etc/profile.d/*.sh

### 3. 其他配置文件

> ~/.bash_logout
- 注销时生效的环境变量配置文件,一般情况下不使用，常见添加进去的命令包括clear(清屏),history -c(清空历史命令)。
> ~/.bash_history
- 操作历史命令存放文件，只有当注销时，才会把用户登录过程中的操作命令写入到文件中，登录过程中执行的命令，不会立即写入文件，而是写在内存中。
> /etc/issue
- 本地终端欢迎信息，通过远程登录是看不到的。
> /etc/issue.net
- 远程登录欢迎信息
> /etc/motb
- 登录后欢迎信息，不管是本地登录，还是远程登录，都可以显示此欢迎信息

# 环境变量
```C++
LD_LIBRARY_PATH //(动态库搜索路径) 程序加载运行期间查找动态链接库时指定除了系统默认路径之外的其他路径
LIBRARY_PATH // (静态库搜索路径) 程序编译期间查找动态链接库时指定查找共享库的路径
PATH //执行程序搜索路径
C_INCLUDE_PATH //c程序头文件搜索路径
CPLUS_INCLUDE_PATH //c++程序头文件搜索路径
PKG_CONFIG_PATH //pkg-config 路径
```
