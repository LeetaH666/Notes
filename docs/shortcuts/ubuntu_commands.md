# Ubuntu 命令

> [!TIP|label:提示]
> 在 Windows 下其实也可以使用 Ubuntu 命令，只要安装了 git 即可。在文件夹下打开 git bash 就能使用 Ubuntu 命令。

## 常用

以下是所有用户都常用的命令。

### 文件与目录

- `cd dirName`：进入某个目录（`.` 代表当前目录，`..` 代表上一层目录，`~` 代表根目录，`-` 代表上一个进入的目录）

    > [!TIP|label:提示]
    > 如果想要进入的目录有空格，可以用 `\` 转义，或者用 `''` 包裹。比如要进入的目录名叫 `dir Name`，则使用 `cd dir\ Name` 或者 `cd 'dir Name'`。
    > 
    > 如果想要进入的目录开头是 `-`，可以用 `--` 来区分，或者在前面加上 `./`。比如要进入的目录名叫 `-dirName`，则使用 `cd -- -dirName` 或者 `cd ./-dirName`。

- `ll`：列出当前目录下所有文件及其权限

    > [!TIP|label:提示]
    > `ll` 其实是 `ls -alF` 的别名，可以在 `~/.bashrc` 文件中自行设定。这些参数的含义是：`-a` 代表显示所有文件（包括隐藏文件），`-l` 代表显示详细信息，`-F` 代表在文件名后面加上文件类型的标识符，比如 `/` 代表目录，`*` 代表可执行文件。
    > 
    > 如果想按时间排序（最新的在最前面），可以加 `-t` 参数；如果想倒序，则可以加 `-r` 参数。比如 `ll -rt` 就可以在最下面显示最新的文件。

- `mkdir dirName`：创建目录
- `touch fileName`：创建文件
- `cp (-r) fileNameOrDirName dirName`：复制文件（或目录，目录需要加 `-r` 参数）到某个目录内
- `mv fileNameOrDirName dirName`：移动文件（或目录）到某个目录内，也可以用来重命名
- `scp (-r) fileNameOrDirName targetDirName`：在设备之间传输文件（或目录，目录需要加 `-r` 参数）

    > [!TIP|label:提示]
    > 如果文件比较大，可以用 `scp -C` 来压缩传输。

- `rsync -avzP fileNameOrDirName targetDirName`：同步文件（或目录），`-a` 能保留文件属性，`-v` 代表显示详细信息，`-z` 代表压缩传输，`-P` 代表显示传输进度。

    > [!TIP|label:提示]
    > `rsync` 比起 `scp` 的好处是可以对比文件内容，只传输有变化的文件。

- `rm fileName`：删除文件
- `rm -rf dirName`：删除目录（`-f` 代表强制删除不存在的文件）
    
    > [!WARNING|label:警告]
    > `rm -rf` 属于高危操作，可能导致误删。

    > [!TIP|label:提示]
    > 可以通过结合使用 `grep` 和 `xargs` 来批量删除文件/目录，比如
    > - `ls | grep test | xargs -d '\n' rm`：删除所有包含 `test` 的文件。其中 `xargs -d '\n'` 代表删除输出中的换行符。
    > - `ls -prt | grep -v / | head -n nFiles | xargs -d '\n' rm`： 删除最早的 `nFiles` 个文件。其中 `ls -prt` 代表按时间排序，且显示目录的标识符 `/`，`grep -v /` 代表排除目录，`head -n nFiles` 代表取前 `nFiles` 行。


- `find dirName -name "expressQuery"`：按名字在某目录下查找文件，`expressQuery` 可以使用正则表达式，不写 `dirName` 则默认当前目录

    > [!TIP|label:提示]
    > 可以通过结合使用 `-delete` 参数来批量删除文件，这比 `ls | grep | xargs rm` 的写法更简便：
    > - `find -name "*test*" -delete`：删除当前目录下所有包含 `test` 的文件（默认递归，即会把子目录下的匹配文件也删除）。
    > - `find -maxdepth 1 -name "*test*" -delete`：删除当前目录下所有包含 `test` 的文件（不递归）。

- `ln -s fileName dirName`：将某个文件软链接到某目录下
- `du -sh dirName/fileName`：查看目录/文件占用内存
- `du -h dirName`：查看目录内所有文件占用内存
- `strings fileName`：将二进制文件或可执行文件以人类可读的语言输出
- `zip -r zipName.zip dirName`：将某目录压缩为 zip 文件
- `unzip (-n) (-d dirName) zipName.zip`：解压 zip 文件（`-n` 代表不覆盖已有文件，`-d` 代表解压到指定目录）
- `gzip (-k) fileName`：压缩单个文件为 gz 文件（`-k` 代表保留原文件，如果不加 `-k` 则会删除原文件）
- `gzip -(k)d fileName.gz`：解压 gz 文件（`-k` 代表保留原文件，如果不加 `-k` 则会删除原文件）
- `tar -czvf tarName.tar.gz dirName`：将某目录压缩为 tar.gz 文件
- `tar -xzvf tarName.tar.gz`：解压 tar.gz 文件

    > [!TIP|label:提示]
    > `tar` 命令中的 `c` 代表创建，`x` 代表解压，`z` 代表使用 `gzip` 压缩，`v` 代表显示详细信息，`f` 代表文件名。

### 进程

- `top`：查看 CPU 内存占用（动态变化）
    - `0`：显示/不显示 `0`
    - `1`：显示每个 CPU 的使用情况

        > [!TIP|label:提示]
        > CPU 使用情况的各个字段含义如下：`us` 代表用户空间占用 CPU 的百分比，`sy` 代表内核空间占用 CPU 的百分比，`ni` 代表用户进程空间内改变过优先级的进程占用 CPU 的百分比，`id` 代表空闲 CPU 的百分比，`wa` 代表等待输入输出的 CPU 时间百分比，`hi` 代表硬中断占用 CPU 的百分比，`si` 代表软中断占用 CPU 的百分比。

    - `2`：显示进程详细信息（默认）
    - `f`：设定显示的列或者排序的列（方向键选中列后按 `d` 是 display 显示，按 `s` 是 sort 从大到小排序）
    - `u`：输入用户名可以查看某个用户的进程
    - `o`：添加过滤条件，比如 `PID=1234` 可以查看 `1234` 这个进程
    - `Ctrl + O`：查看当前过滤条件
    - `=`：取消所有过滤条件
    - `n`：设置显示进程的数量
    - `q`：退出 `top`

- `htop`：更加 human readable 的 `top`，唯一不方便的是需要比较大的终端窗口才能显示完整的内容。
- `nvdia-smi (-i GPUNumber)`：查看 GPU 内存占用（静态）（`-i` 代表只看某张卡的情况）

    > [!TIP|label:提示]
    > 如果想像 `top` 那样看动态变化的 GPU 内存占用，需要用 `-l` 参数，后面接动态变化的秒数（多少秒变一次），比如 `nvidia-smi -l 5` 代表 5 秒更新一次。

- `ps (a)ux`：查看所有进程（`a` 代表显示所有用户的进程，如果不想看其他用户的进程则可以不加，`u` 代表显示的格式是以用户名为主键的，`x` 代表显示所有包括没有控制终端的进程）

    > [!TIP|label:提示]
    > 通常用这个命令来获取相关进程的 PID，然后用 `kill` 命令来终止进程。比如 `ps aux | grep python | grep -v grep | awk '{print $2}' | xargs kill -9` 代表杀掉所有 python 进程，其中 `grep -v grep` 是为了排除掉 `grep python` 这个进程，`awk '{print $2}'` 是为了获取 PID，`xargs kill -9` 是为了杀掉这些 PID。

### 服务

> [!TIP|label:提示]
> 用户级别的服务可以在 `~/.config/systemd/user/` 下创建 `.service` 文件来管理。

- `systemctl --user status serviceName`：查看用户级别的服务状态
- `systemctl --user start/stop serviceName`：启动/停止用户级别的服务
- `systemctl --user enable/disable serviceName`：开机自启/禁止开机自启用户级别的服务

> [!NOTE|label:注意]
> 用户级别的服务可能会在用户会话注销后被终止，如果想要在注销后仍然运行服务，需要联系管理员进行用户会话驻留设置，参考[管理员常用-端口与服务](#端口与服务)。

### 查询

- `... | grep Target`：查找指定信息，比如：
    - `ll | grep parquet`：查找包含 parquet 字样的文件和目录
    - `dpkg -l | grep libicu`：查找包含 libicu 字样的包信息
    - `conda list | grep stringi`：查找包含 stringi 字样的 conda 包

    > [!TIP|label:提示]
    > 还可以用 `grep -v` 来排除某些信息，比如 `ll | grep -v parquet` 代表查找不包含 parquet 字样的文件和目录。而如果要用正则表达式，可以用 `grep -E`，比如 `ll | grep -E 'parquet|csv'` 代表查找包含 parquet 或 csv 字样的文件和目录。

- `... | wc -l`：统计行数，比如：
    - `ll | wc -l`：统计当前目录下文件和目录的数量（包括 `...total...` `.` 和 `..` 这 3 行，所以要减 3）

    > [!TIP|label:提示]
    > `wc` 是 `word count` 的缩写，可以和 `grep` 一起使用，比如 `ll | grep parquet | wc -l` 代表查找包含 parquet 字样的文件和目录的数量。

- `which commandName`：查找某一指令所在的路径，比如：
    - `which python`：查找 python 路径

### 其他

- `sleep Seconds && Command`：延迟 `Seconds` 秒后执行 `Command`，可以在外出时用来定时执行某个命令，比如 `sleep 3600 && python script.py` 代表延迟 1 小时后执行 `python script.py`。
- `ssh-keygen -t rsa -C "Comment"`：生成公钥，`-t rsa` 指定了公钥类型，`-C "Comment"` 则是添加注释（把 `Comment` 替换成你想加的注释），以免之后有多个公钥弄混。
- `ssh-keygen -c`：修改公钥的注释
- `ssh-copy-id userName@remoteIP`：将本地的公钥复制到远程服务器上

    > [!TIP|label:提示]
    > 大多数人本地都是 Windows，`ssh-keygen` 是有的，但 `ssh-copy-id` 没有，如果要手动复制到远程，略有些麻烦，可以用 `git bash` 来执行 `ssh-copy-id`。

- `jupyter notebook --no-browser --port=portNumber`：启动 jupyter notebook，`--no-browser` 代表不自动打开浏览器，`--port` 代表指定端口号，`portNumber` 可以设成 `8889`。

    > [!TIP|label:提示]
    > 如果遇到 VSCode 无法使用，又想远程使用 jupyter notebook，则可以遵照以下步骤：
    > 
    > 1. 开一个 cmd 连上远程服务器后执行上述命令，cmd 不要关掉；
    > 2. 再开多一个 cmd，用 `ssh -N -L localPort:localhost:remotePort userName@remoteIP` 来建立本地端口和远程端口的映射，`-N` 代表不执行其他命令，`-L` 代表端口映射，`localPort` 可以是 `8888`，这个 cmd 可以关掉；
    > 3. 在本地浏览器输入 `localhost:localPort` 即可访问远程服务器上的 jupyter notebook；
    > 4. 如果需要输入 token（第一次登陆），可以在第一个 cmd 中看到，即执行第一步时会有一些输出，其中有一个类似下图的信息：
    > 
    >     <div align='center'>
    > 
    >     ![](image/2024-03-01-20-48-38.png)
    >     </div align='center'>
    > 
    >     其中的 `token=` 后面的一长串就是 token，输入到浏览器的输入框中即可。
    > 
    
    > [!NOTE|label:注意]
    > 记得需要 `conda activate envName` 切换到对应的环境后再执行 `jupyter notebook`。且在哪个目录执行就会只显示哪个目录的文件，不会有父目录的文件。

### 按键命令

- `Ctrl + C`：终止命令
- `Ctrl + R`：查找之前输过的命令
- `Ctrl + Z`：暂停命令
    - `jobs`：查看当前暂停的任务
    - `fg jobNumber`：恢复执行任务

## 管理员常用

### su vs. sudo

`su` 代表切换到 root 账户，而 `sudo Command` 代表以某个用户（通常是 root）的权限执行某个命令 `Command`。前者需要 root 用户的密码，后者则只需要当前用户的密码。

通常并不需要使用 `su`，`sudo` 就够用了。即使需要使用多条命令也并不需要每条命令都输密码，`sudo` 会记住密码一段时间，一般是 5 分钟。只有在需要使用 `cd` 进入 root 目录时才需要使用 `su`。

并非所有用户都有 `sudo` 权限，需要管理员手动添加。具体方法是使用 `sudo visudo`，有很多可以自定义的，语法参考 [Linux Fundamentals: A to Z of a Sudoers File.](https://medium.com/kernel-space/linux-fundamentals-a-to-z-of-a-sudoers-file-a5da99a30e7f)。一般只需要写一个 User_Alias 赋予 `sudo` 权限，在 User_Alias 后面加新的用户即可。保存的时候先 `Ctrl + O` write out，然后 `Enter` 确认名字，默认输出到 `/etc/sudoers.tmp`（会自动 `mv` 到 `/etc/sudoers`），然后 `Ctrl + X` 退出。

一个简便的方法是在 visudo 中定义一个管理员组，一般默认是 `sudo`，然后将需要的用户加入这个组，就不需要每次都用 visudo 修改了。

> [!NOTE|label:注意]
> 以下命令大部分都需要 root 权限。

### 用户

- `passwd userName`：为某个用户重设密码

    > [!WARNING|label:警告]
    > `sudo passwd` 修改的是 root 的密码。

- `adduser --ingroup groupName userName`：添加用户并加入某组
- `deluser --remove-all-files userName`：删除用户以及用户的所有文件

    > [!TIP|label:提示]
    > 删之前得先 `killall -u userName` 把用户进程给全 kill 了。删除的时候会有很多 warnings，无视即可。

- `addgroup groupName`：添加组
- `delgroup --only-if-empty groupName`：（仅当组里没有用户时）删除组
- `usermod -aG groupName userName`：将某用户加入某组，`-a` 代表添加（append），`-G` 代表组

    > [!NOTE|label:注意]
    > 如果用户已经登录，需要重新登录才能生效。或者可以使用 `newgrp groupName` 来切换组，这在 tmux session 中很有用。

- `deluser userName groupName`：将某用户从某组中删除

    > [!TIP|label:提示]
    > 无法从初始组中删除，只能用 `usermod -g newGroupName userName` 修改用户的初始组为新的组。

- `cat /etc/passwd`：查看所有用户
- `cat /etc/group`：查看所有组
- `groups userName`：查看某用户所在的组
- `getent group groupName`：查看某组有哪些用户

    > [!TIP|label:提示]
    > `getent` 是 “get entries” 的缩写，用来获取某个数据库的条目，比如 `/etc/passwd`、`/etc/group` 等等，所以 `getent group groupName` 实际上是访问 `etc/group` 取了对应的条目。同理可以通过 `getent passwd userName` 查看某个用户的信息。
    > 
    > 对于初始组是 `groupName` 的 `userName` 来说，`getent group groupName` 并不会显示该用户，但可以通过 gid 来判断，比如 `getent group groupName` 的输出中有一串数字，我们叫它 `gidNumber`，那么就可以通过 `cat /etc/passwd | grep gidNumber` 来找到对应的用户。

### 权限

- `chmod modeNumber dirName/fileName`：更改目录/文件的权限

    > [!TIP|label:提示]
    > `modeNumber` 由三位数构成，第一位代表拥有者权限，第二位代表拥有组权限，第三位代表组外其他用户的权限。`4` 代表可读（r），`2` 代表可写（w），`1` 代表可执行（x），数字相加即为权限叠加，比如 `7` 代表拥有 rwx 权限，最放松的权限就是 `777`。通常目录都是可执行的，而文件是不可执行的，因此对于目录来说，默认权限是 `755`；对于文件来说，默认权限是 `644`。
    > 
    > 本地文件上传服务器时如果是 root 权限就没法传，需要先放松权限，上传后再改回来。

    > [!EXAMPLE|label:例子]
    > 比如想让各用户之间无法互相访问，可以把权限改成 `700`，即只有拥有者有 rwx 权限，拥有组和其他用户没有任何权限。具体操作为 `chmod 700 /home/*`。

- `chmod -R modeNumber dirName`：更改目录下所有文件的权限
- `chmod g+s dirName`：设置目录的默认组为父目录的默认组，即在该目录下新建的文件/文件夹的默认组为该目录的默认组。

    > [!EXAMPLE|label:例子]
    > 比如一个目录的 owner 是 `user:data`，即默认组是 `data`，在 `chmod g+s` 之前，在这个目录下新建文件的默认组就是 `user`，而在 `chmod g+s` 之后，新建文件的默认组就是 `data`。

- `chown userName:(groupName) fileName`：更改文件的拥有者和拥有组（不写 `groupName` 则为拥有者的默认组）
- `chown -R userName:(groupName) dirName`：更改目录及目录下所有文件的拥有者和拥有组
- `setfacl -m u:userName:rwx fileName`：设置某个用户在某个文件的权限

    > [!TIP|label:提示]
    > `rwx` 可以替换成 `r`、`w`、`x` 的组合，比如 `rx`、`rw` 等等，如果限制所有权限，可以用 `-`。
    > 
    > 如果设置的是组权限，用 `g:groupName` 替换 `u:userName`。

- `setfacl -Rm u:userName:rwx dirName`：设置某个用户在某个目录下所有文件的权限
- `getfacl fileName/dirName`：查看某个文件/目录的权限

### 进程

- `kill -9 PID`：强制终止某个进程
- `pkill -9 processName`：强制终止某个进程（根据进程名）
- `killall -u userName`：强制终止某个用户的所有进程
- `renice -n -20 -p PID`：将某个进程的优先级调到最高。
- `nvidia-smi -pm 1`：开启 GPU 持久模式，即 GPU 不会在空闲时自动降频，也不需要在启动时预热。`0` 的话是关闭。

### 系统

- `uname -r`：查看 Linux 内核版本
- `uname -m`：查看 CPU 架构（`x86_64` 代表 64 位，`aarch64` 代表 ARM64）
- `lsb_release -a`：查看系统版本
- `lscpu`：查看 CPU 信息
- `lspci | grep -i nvidia`：查看 GPU 型号

    > [!NOTE|label:注意]
    > 如果并没有显示型号，而是显示 `NVIDIA Corporation Device 2204` 之类的东西，这可能是因为 `/usr/share/misc/pci.ids` 文件没有更新，可以使用 `sudo update-pciids` 更新一下。

- `cat /sys/class/net/linkName/address`：查看某个网卡的 MAC 地址
- `ipmitool lan print 1`：查看服务器 IPMI 信息

    > [!NOTE|label:注意]
    > 如果没有安装 `ipmitool`，可以用 `apt-get install ipmitool` 安装。
    > 
    > 必须要 `sudo`，不然只会说 `Could not open device at /dev/ipmi0 or /dev/ipmi/0 or /dev/ipmidev/0: No such file or directory`。
    > 
    > 默认的 IP 地址是 `192.168.1.2`，这只能在服务器上本地连接，如果想要远程连接，需要再设置一个公网（内网）IP。

- `cat /sys/kernel/mm/transparent_hugepage/enabled`：查看透明大页（THP）是否开启

    > [!TIP|label:提示]
    > 输出可能是 `[always] madvise never`、`always [madvise] never` 或者 `always madvise [never]`，其中 `[madvise]` 代表仅在应用程序请求时（调用 `madvice` 函数时）开启 THP。

- `cat /sys/kernel/mm/transparent_hugepage/defrag`：查看透明大页（THP）碎片整理是否开启

    > [!TIP|label:提示]
    > 输出可能是 `[always] defer defer+madvice madvise never`、`always [defer] defer+madvice madvise never`、`always defer [defer+madvice] madvise never`、`always defer defer+madvice [madvise] never` 或者 `always defer defer+madvice madvise [never]`，其中 `defer` 代表在后台整理碎片。

- `shutdown -h now`：立刻关机（`now` 其实等价于 `+0`，即延迟 0 分钟，同理 `+1` 代表延迟 1 分钟）
- `reboot`：重启
- `chvt 3`：切换到第 3 个虚拟终端（tty3），`chvt 1` 切换到 tty1（即图形界面），适用于图形界面崩溃时进入命令行界面

#### 系统日志排查

- `sudo journalctl --list-boots`：查看历史启动记录
- `sudo journalctl -k -b -1 --no-pager | tail -200`：查看上一次启动的日志，只显示最后 200 行（`-k` 代表内核日志，`-b -1` 代表上一次启动，`--no-pager` 代表不使用分页器）
- `sudo journalctl -k -b -1 --no-pager | grep -Ei 'oom|out of memory|hung task|blocked for|I/O error|nvme|timeout|watchdog|lockup|mce|edac'`：筛查 OOM、磁盘及硬件故障

### BMC 远控

- `ipmitool -I lanplus -H BMC_IP -U BMC_USER -a <command>`：通过 IPMI 协议连接 BMC 并执行命令，其中 `BMC_IP` 是 BMC 业务 IP，`BMC_USER` 是 BMC 用户名，`<command>` 是要执行的命令，包括：
    - `chassis power status`：查看电源状态
    - `sel elist`：查看硬件事件日志
    - `sensor list`：查看传感器信息
    - `mc reset cold`：冷重启 BMC
    - `chassis power on/soft`：开机/关机
    - `chassis power off`：强制关机
    - `chassis power cycle`：断电再上电
    
    > [!NOTE|label:注意]
    > `soft` 才是正常关机，`off/cycle` 都带有强制性，会有数据丢失风险。

### 安装

- `apt-get update`：更新软件源（但不更新软件）

    > [!TIP|label:提示]
    > 如果遇到 GPG error，可能是公钥过期了，可以用 `apt-key adv --keyserver keyserver.ubuntu.com --recv-keys keyNumber` 来更新公钥，其中的 `keyNumber` 可以在错误信息中找到。
    
- `apt-get upgrade`：升级软件
- `apt-get install packageName`：安装软件
- `apt-get remove --purge packageName`：卸载软件
- `apt-get autoremove`：卸载不需要的软件
- `apt-mark hold/unhold packageName`：锁定/解锁软件，锁定后软件不会被升级

> [!TIP|label:提示]
> 通常我们会执行三个步骤来更新软件：
> 
> 1. `apt-get update`
> 2. `apt-get upgrade`
> 3. `apt-get autoremove`
>
> 可以加 `-y` 参数来自动确认所有需要确认的地方；也可以加 `-f` 参数来修复依赖问题。

### 存储

- `df -aTh`：查看磁盘空间
- `du -sh * | sort -rh | head -n 10`：查看物理内存占用最多的 10 个文件夹

    > [!TIP|label:提示]
    > `sort -rh` 代表按 human-readable 的数值大小倒序排序，`head -n 10` 代表取前 10 行。

- `lsblk`：查看各个内存块的基本信息（内存和挂载点）
- `blkid`：查看各个内存块的 UUID 和文件系统
- `fdisk -l`：查看所有磁盘
- `mkfs.ext4 /dev/deviceName`：格式化某个设备为 ext4 文件系统
- `mkfs.xfs /dev/deviceName`：格式化某个设备为 xfs 文件系统
- 查看文件系统
- `pvcreate /dev/deviceName`：创建物理卷
- `vgcreate vgName /dev/deviceName`：创建卷组
- `lvcreate -L size -n lvName vgName`：创建逻辑卷

    > [!TIP|label:提示]
    > `size` 可以是 `1G`、`100M` 等等，代表大小。也可以用 `lvcreate -l 100%FREE -n lvName vgName` 来使用所有剩余空间。

- `pvdisplay/vgdisplay/lvdisplay`：查看物理卷/卷组/逻辑卷
- `pvremove /dev/deviceName`：删除物理卷
- `vgremove vgName`：删除卷组
- `lvremove /dev/vgName/lvName`：删除逻辑卷

> [!TIP|label:提示]
> 一般来说，我们会先用 `fdisk -l` 查看所有磁盘，然后用 `mkfs.ext4` 或者 `mkfs.xfs` 格式化某个设备，再用 `pvcreate` 创建物理卷，`vgcreate` 创建卷组，`lvcreate` 创建逻辑卷。这么做的目的是为了更好地管理磁盘空间，比如可以将多个磁盘合并成一个逻辑卷，再将逻辑卷挂载到某个目录下。

#### 挂载

- `mount /dev/deviceName dirName`：将某个设备挂载到某个目录下
- `umount dirName`：卸载某个目录下的设备

    > [!TIP|label:提示]
    > 如果显示 `device is busy`，首先确定是否处在这个挂载的文件夹下，如果并没有，则可以用 `umount -l dirName` 懒卸载（即先断开连接，等不忙了再真正卸载）。如果挂载的设备不可用，则可以用 `umount -f dirName` 强制卸载。

- `vim /etc/fstab`：打开 `fstab` 文件，可以设置开机自动挂载，最好用 UUID 来指定设备，因为设备名可能会变
- `mount -a`：挂载 `fstab` 中所有设备。
- `cat /proc/self/mountinfo`：查看当前所有挂载的设备。

    > [!TIP|label:提示]
    > 这个命令比起 `df` 的优势在于不会对每个挂载进行 `stat` 操作，因此速度更快。而且在某些特定情况，比如挂载有问题时，`df` 因为要对有问题的挂载进行 `stat` 操作，可能会卡住。

- `sshfs -o allow_other,default_permissions,uid=userIDNumber,gid=groupIDNumber userName@remoteIP:remoteDirName localDirName`：挂载远程服务器的目录到本地

    > [!TIP|label:提示]
    > 一般默认没有安装 `sshfs`，需要先安装，可以用 `apt-get install sshfs` 安装。
    > 
    > `allow_other` 代表允许其他用户访问，`default_permissions` 代表使用默认权限，`uid` 和 `gid` 填写挂载后的 owner user/group 的 id，可以通过 `cat /etc/passwd` 和 `cat /etc/group` 查到，这些参数之间的逗号后面不能有空格！如果不填 `uid` 和 `gid` 的话，挂载后的 owner 可能有问题（不是你想要的）。
    > 
    > `localDirName` 代表本地目录，通常我们会在本地的 `/mnt` 文件夹下创建一个文件夹作为远程文件夹的载体。
    > 
    > 卸载的时候跟其他设备相同，用 `umount localDirName` 即可。

### 端口与服务

- `lsof -i:portNumber`：查看某个端口的占用情况
- `systemctl status serviceName`：查看服务状态
- `systemctl start/stop serviceName`：启动/停止服务
- `systemctl enable/disable serviceName`：开机自启/禁止开机自启
- `loginctl enable-linger userName`：允许某个用户在注销后仍然运行服务

#### 网络

> [!NOTE|label:注意]
> 一般管理网络的服务是 `systemd-networkd` 或者 `NetworkManager`，前者是 `systemd` 的网络管理服务，后者是 `GNOME` 的网络管理服务，两者不能同时运行。

- `ip a`：查看所有网络接口（可以看到每个网络接口的 MAC 地址，就是 `xx:xx:xx:xx:xx:xx`）和 IP 地址
- `ip link set interfaceName up/down`：启用/禁用某个网络接口
- `networkctl`：查看网络状态（`systemd-networkd`）
- `nmcli`：查看网络状态（`NetworkManager`）
- `systemd-resolve --status`：查看 DNS 信息

#### 防火墙

- `ufw enable`：开启防火墙
- `ufw status (numbered)`：查看防火墙状态（如果要显示规则编号可以加 `numbered`，在删除的时候比较方便看）
- `ufw allow portNumber`：允许连接到某个端口

    > [!TIP|label:提示]
    > 端口示例：
    > 
    > - http（80）
    > - https（443）
    > - ssh（22）
    > - ftp（21）
    > - mysql（3306）
    > - mongodb（27017）
    > 
    > 通常我们会允许 ssh 连接，可以用 `ufw allow ssh` 或者 `ufw allow 22`。当然，如果 ssh 端口不是 22，可以把 `22` 改成对应的端口号。

- `ufw allow from IP to any port portNumber`：允许某个 IP 访问某个端口
  
    > [!TIP|label:提示]
    > 可以通过把 IP 的最后一位改成 `0/24` 来允许某个网段的 IP 访问。

- `ufw delete ruleNumber`：删除某个规则

### Bash 脚本

- `#!/bin/bash`：脚本的开头，指定解释器。
  
  > [!TIP|label:提示]
  > 其实通常可以不加，但有些特殊情况，比如要用 python 调用这个脚本，不加可能就会有问题（没试过）。

- `set -e`：脚本设置，如果某一行执行失败，则整个脚本就会停止执行。
- `set -x`：脚本设置，打印每一行执行的命令。
- `echo "String"`：输出字符串，相当于 python 的 `print`。

## 一次性工作/常见问题

以下是一些一次性的过程，比如安装某个软件、配置某个环境等等。

### 密码复杂度限制

参考[ubuntu限制密码配置](https://zhuanlan.zhihu.com/p/510257059)：

1. `sudo apt install libpam-pwquality`：安装密码复杂度限制的库；
2. `sudo vim /etc/pam.d/common-password`：打开 `common-password` 文件，找到 `password requisite pam_pwquality.so retry=3`，在后面加上 `minlen=8 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1`，分别代表密码最小长度、大写字母、小写字母、数字、特殊字符的最小数量。

> [!WARNING|label:警告]
> 在修改之前最好把所有用户的密码都改了，不然会有无法登录的风险。

### 挂载扩容（更换硬盘）

参考[Linux系统把/home重新挂载到其他硬盘或分区](https://blog.csdn.net/bingxinyang123/article/details/123567966)。

假设要把挂载在 `/data3` 上的硬盘换到 `/home` 上，

1. `df -aTh`：查看当前挂载情况，找到 `/data3` 的挂载设备名，比如 `/dev/nvme3n1p1`；
2. `sudo rsync -aXS /home/. /data3/.`：将 `/home` 下的所有文件复制到 `/data3` 下，保证文件权限、所有者等不变；

    > [!TIP|label:提示]
    > `rsync` 比起 `cp` 的好处是可以保留文件的权限、所有者等信息，且会比较文件内容，只复制有变化的文件。

3. `sudo mv /home /home_old`：将原来的 `/home` 改名为 `/home_old`；
4. `sudo mkdir /home`：新建 `/home` 目录；
5. `sudo umount /data3`：卸载 `/data3`；
6. `sudo mount /dev/nvme3n1p1 /home`：将 `/dev/nvme3n1` 挂载到 `/home`；
7. `sudo vim /etc/fstab`：打开 `fstab` 文件，将 `/data3` 的挂载信息改为 `/home` 的挂载信息。
8. `rm -rf /home_old`：确认挂载没问题后，删除 `/home_old`。

### 软件 RAID1

假设有两块硬盘（或分区） `/dev/sda` 和 `/dev/sdb`，你想将他们组成 RAID1 来实现自动备份：

1. `apt-get install mdadm`：安装 `mdadm`；
2. `blkid devName`：分别检查两块硬盘是否有文件系统，`devName` 为设备名，比如 `/dev/sda`；
    - 如果有文件系统，需要执行 `wipefs --all devName` 来清除文件系统。
3. `mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sda /dev/sdb`：使用 `mdadm` 组建名为 `md0` 的 RAID1，`--level` 指定了 RAID 的级别，`--raid-devices` 指定了用来组建 RAID1 的磁盘数量；

    > [!NOTE|label:注意]
    > 可能会出现如下提示 `Note: this array has metadata at the start and may not be suitable as a boot device. If you plan to store '/boot' on this device please ensure that your boot-loader understands md/v1.x metadata, or use --metadata=0.90 Continue creating array?` 一般都是可以支持 `md/v1.x metadata` 的，所以直接 `y` 就好了。

4. `vim /proc/mdstat`：查看 RAID1 的创建状态；

    <div align='center'>

    ![](image/2023-06-29-19-01-28.png)
    </div align='center'>

    > [!ATTENTION|label:注意]
    其中的 `resync = 1.6\%` 代表已经同步了 1.6\%，等同步完才可以进行下一步！

    <div align='center'>

    ![](image/2023-06-30-09-14-55.png)
    </div align='center'>

5. `mkfs.ext4 /dev/md0`：将建好的 RAID1 格式化为文件系统，比如 `ext4`；
6. `mount /dev/md0 dirName`：将 RAID1 挂载到某文件夹下；
7. `vim /etc/fstab`：打开 `fstab` 文件，里面记录了系统启动时需自动挂载的挂载点信息；
   - 模仿已有的挂载点添加一行新的自动挂载信息，比如 `/dev/md0 dirName ext4 defaults 0 1`。

#### 解决重启后 RAID1 名字变化导致无法挂载的问题

之前创建的 RAID1 名字是 `/dev/md0`，但是重启后可能会变成其他名字，比如 `/dev/md127`，导致无法挂载，如果挂载的是 `/home`，还可能导致 VSCode 无法登录（但 cmd 可以）。解决方法如下：

1. `vim /proc/mdstat`：查看 RAID1 的当前名字；
2. `vim /etc/fstab`：修改 `fstab` 文件，将 RAID1 的名字改为当前的名字；
3. `shutdown -r now`：重启。

### 安全删除硬盘内容（保护隐私防恢复）

参考：[StackExchange: SSD Erasure verification](https://security.stackexchange.com/questions/171396/ssd-erasure-verification)

实现过一次，但最终效果是 `df -aTh` 显示硬盘空间是满的，而 `du -sh` 显示硬盘空间是空的，应该是安全删除了，但不知道影不影响后续使用。具体步骤如下：

1. `hdparm -I /dev/sda | grep -A8 "^Security:"`：查看硬盘是否支持安全删除（“not locked”，“not frozen”，“supported: enhanced erace”）；
2. `yes "You should not see me" > /dev/sda`：将硬盘内容填充为 “You should not see me”；
3. `hdparm --security-set-pass NULL /dev/sda`：设置硬盘密码为空值；
4. `hdparm --security-erase-enhanced NULL /dev/sda`：安全删除硬盘内容。
5. `strings /dev/sda | grep "You should not see me"`：查看硬盘内容是否被填充（然而在步骤 3 之前就已经填充了，输出跟步骤 4 之后是一样的，不知道在这里检查这么一步是要干嘛）。

同样地还有一种填充方式，即 `dd if=/dev/urandom of=/dev/sda bs=1M`，这种方式是用随机数填充硬盘内容，不知道和上面的方式有什么区别。

### THP 优化

当多个程序同时需要使用 THP 时，可能会导致 khugepaged 繁忙，从而导致系统卡顿。可以通过关闭 THP defragmentation 来解决这个问题：

1. `echo never | sudo tee /sys/kernel/mm/transparent_hugepage/defrag`：关闭 THP 碎片整理。

    > [!TIP|label:提示]
    > 如果彻底不用 THP，也可以通过 `echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enable` 来关闭，而这跟 defrag 是不同的，两个控制的东西不一样。

### Nvidia 与 CUDA

#### 安装 Nvidia 驱动与 CUDA

参考：
- [NVIDIA Driver Installation Guide](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/index.html#)
- [CUDA Installation Guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#common-installation-instructions-for-ubuntu)


> [!NOTE|label:注意]
> 过去曾参考[Ubuntu Server-NVIDIA drivers installation](https://ubuntu.com/server/docs/nvidia-drivers-installation)，但 autoinstall 会安装推荐的 open 版本的驱动，可能会导致安装重启后 nvidia-smi 仍无法使用，需要安装 non-open 的版本，但 ubuntu 官方并没有提供这方面的信息。所以这个文档也许并不普适，才换成了 nvidia 官方的安装方法。

1. `sudo apt remove --autoremove --purge -V nvidia-driver\* libxnvctrl\*`：卸载之前安装的 Nvidia 驱动；
2. `unmame -r`：查看当前 Linux 内核版本；
3. `uname -m`：查看 CPU 架构；
4. `sudo apt install linux-headers-$(uname -r)`；
5. `wget https://developer.download.nvidia.com/compute/cuda/repos/$distro/$arch/cuda-keyring_1.1-1_all.deb`：下载最新的 cuda-keyring，其中 `$distro` 和 `$arch` 可以参照下表：

    <div align='center'>

   ![](image/2025-02-17-11-44-21.png)
    </div>

6. `sudo dpkg -i cuda-keyring_1.1-1_all.deb`：安装 cuda-keyring；
7. `sudo apt update`：更新 apt 软件源；
8. `sudo apt install nvidia-open`：安装 Nvidia 驱动；
9. `sudo apt install cuda-drivers`：安装 CUDA 驱动，这并不是通常说的 CUDA，而是 CUDA 的一些依赖；
10. `sudo apt install cuda-toolkit`：安装 CUDA；
11. `sudo apt install nvidia-gds`：安装 GPU Direct Storage，能让 GPU 直接与存储设备通信，而不用经过 CPU；
12. 重启；
13. `nvidia-smi`：如果正常显示则 Nvidia 驱动安装成功；
14. `ll /usr/local | grep cuda`：查看 CUDA 安装目录，如果有 cuda 文件夹则 CUDA 安装成功；
15. `lsmod | grep nvidia_fs`：查看是否有 `nvidia_fs` 模块，如果有则 GPU Direct Storage 安装成功。

如果重启后 `nvidia-smi` 仍无法正常显示，执行 `nvidia-smi -L` 显示 `GPU...: not found` 的话，可以试试卸掉现有驱动，重装 `non-open` 的驱动版本。比如原本装的是 `535-server-open`，可以改成装 `535-server`，具体步骤如下：

1. `sudo apt remove --autoremove --purge -V nvidia-driver\* libxnvctrl\*`：卸载之前安装的 Nvidia 驱动；
2. `ubuntu-drivers devices`：查看可用的 Nvidia 驱动版本，找到不带 `open` 字样的驱动版本；
3. `sudo ubuntu-drivers install --gpgpu nvidia:535-server`：安装指定的 Nvidia 驱动版本，这里以 `535-server` 为例；
4. `sudo apt install nvidia-utils-535-server`：安装额外的驱动包，不然用不了 `nvidia-smi` 指令；
5. 重启；
6. `nvidia-smi`：如果正常显示则安装成功。

#### Gemini 提供的更新 Nvidia 驱动流程

- `sudo add-apt-repository ppa:graphics-drivers/ppa -y`：添加 PPA 源；
- `sudo apt update`：更新软件源；
- `sudo apt-get purge nvidia* -y`：卸载之前的 Nvidia 驱动；
- `sudo apt autoremove -y`：卸载不需要的软件包；
- `sudo apt install nvidia-driver-580 nvidia-utils-580 -y`：安装指定版本的 Nvidia 驱动和工具包，这里以 `580` 为例；
- `sudo reboot`：重启。

测试没有问题。

#### GPT 提供的更新 Nvidia 驱动流程

1. 下载新驱动的官方安装程序，并进行 sha256sum 签名验证（检验安装包完整性）：

    ```bash
    mkdir -p ~/nvidia-driver-upgrade
    cd ~/nvidia-driver-upgrade

    wget -c https://download.nvidia.com/XFree86/Linux-x86_64/595.84/NVIDIA-Linux-x86_64-595.84.run

    wget -c https://download.nvidia.com/XFree86/Linux-x86_64/595.84/NVIDIA-Linux-x86_64-595.84.run.sha256sum

    sha256sum -c NVIDIA-Linux-x86_64-595.84.run.sha256sum
    ```

2. 下载老驱动的官方安装程序，有问题的时候可以回退：

    ```bash
    wget -c https://download.nvidia.com/XFree86/Linux-x86_64/535.161.07/NVIDIA-Linux-x86_64-535.161.07.run
    sha256sum -c NVIDIA-Linux-x86_64-535.161.07.run.sha256sum
    ```

3. 用 `nvidia-smi` 确认没有运行中的 GPU 进程，以及 `sudo fuser -v /dev/nvidia*` 确认没有运行中的 nvidia 容器；
4. 停止 NVIDIA 持久化服务：

    ```bash
    sudo systemctl stop nvidia-persistenced
    ```

5. 直接安装：

    ```bash
    conda deactivate

    cd ~/nvidia-driver-upgrade

    sudo sh NVIDIA-Linux-x86_64-595.84.run \
        --dkms \
        --kernel-module-type=proprietary
    ```

    安装过程中，`Install 32-bit compatibility libraries` 是问要不要额外安装 32-bit 的包，但我们是 64-bit，不需要去额外安装这个；

    `Register kernel module with DKMS` 选 `Yes`；

    `Rebuild initramfs` 选 `Yes`；

    `Run nvidia-xconfig` 选 `No`；

    安装后 `dkms status` 显示已安装即可。

6. `sudo reboot` 重启之后确认 `nvidia-smi` 显示最新驱动和 cuda，`dkms status` 显示已安装，再进到有 pytorch 的环境中，执行
   
   ```bash
    python -c "import torch; print(torch.__version__); print(torch.version.cuda); print(torch.cuda.is_available()); print(torch.cuda.device_count()); print(torch.rand(3,3,device='cuda'))"
    ```

    能正常输出即安装成功（不一定要显示最新 cuda 版本，因为以前的环境里可能是老 cuda，只要能正常计算就没问题）。

#### 升级 CUDA

[CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive) 里面有各个版本的 cuda 下载链接，选择对应版本和系统后选择 `runfile` 进行下载和安装。安装的时候如果已经有 `nvidia driver` 了，则取消勾选 `nvidia driver`。

#### NVCC 与 CUDA 版本不一致

如果安装了新版本的 cuda，但是 `nvcc -V` 显示的 cuda 版本不是最新的，可以尝试添加 cuda 环境变量：

1. `vim ~/.bashrc`：打开 `.bashrc` 文件；
2. 在文件末尾添加 

    ```bash
    export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
    export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
    export CUDA_HOME=/usr/local/cuda
    ```

    > [!TIP|label:提示]
    > 当你想使用老版本的 cuda 而非新版本的 cuda，可以将 `export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}` 改为 `export PATH=/usr/local/cuda-10.0/bin${PATH:+:${PATH}}`，其中 `10.0` 是你想要的 cuda 版本号，前提是 `/usr/local` 下有对应版本的 cuda 文件夹。`LD_LIBRARY_PATH` 和 `CUDA_HOME` 同理。
    > 
    > `${PATH:+:${PATH}}` 的意思是如果 `PATH` 不为空，则在 `PATH` 后面加 `:`，然后再加上原来的 `PATH`。而如果直接用 `export PATH=/usr/local/cuda/bin:$PATH` 的话，如果原先 `PATH` 为空会导致修改后的 `PATH` 变成 `/usr/local/cuda/bin:`，即环境变量会纳入当前路径，可能导致安全问题。当然一般环境变量都不会为空，所以只是个以防万一的写法。

3. `source ~/.bashrc`：使修改生效。

这时再使用 `nvcc -V` 应该就会显示最新的 cuda 版本了。

#### 解决重启后由 Linux 内核升级导致的 Nvidia 驱动失效

1. `sudo apt-get install dkms -y`：安装 `dkms`，它可以重新编译驱动以适应升级后的内核；
2. `ls /usr/src | grep nvidia`：查看当前 nvidia 驱动版本；
3. `sudo dkms install -m nvidia -v driverVersion`：重新编译 nvidia 驱动，`driverVersion` 为当期驱动版本号；
4. `uname -r`：查看当前 Linux 内核版本；
5. `sudo apt-mark hold coreVersion`：锁定当前内核版本，`coreVersion` 为当前内核版本（包括英文和数字）；
6. `sudo nvidia-smi -pm 1`：重新开启 GPU 持久模式。

整个过程可以用一个脚本完成：

```bash
#!/bin/bash
set -e
set -x

apt-get install dkms -y
version=$(ls /usr/src | grep nvidia | awk -F - '{print $2}')
dkms install -m nvidia -v $version
apt-mark hold $(uname -r)
nvidia-smi -pm 1

echo "Done"
nvidia-smi
```

### MySQL 安装与配置

参考 [MySQL 安装与配置](https://documentation.ubuntu.com/server/how-to/databases/install-mysql/?_ga=2.260153860.804289668.1730105690-1906664762.1702371112&_gl=1*1hokd52*_gcl_au*MTkxMTExMzcyNi4xNzMwMTA1Njky)：

1. `sudo apt install mysql-server`：安装 MySQL；
2. `sudo service mysql status`：查看 MySQL 状态，如果显示 `active (running)` 则安装成功；
3. `vim /etc/mysql/mysql.conf.d/mysqld.cnf`：打开 MySQL 配置文件，修改 `bind-address` 为当前服务器的 IP 地址，这样可以通过服务器 IP 访问该 MySQL；
4. `sudo service mysql restart`：重启 MySQL 以使配置生效；
5. `sudo mysql_secure_installation`：使用安全安装脚本（非必须，但比较方便），按照提示设置密码等信息，都选 `y` 就行；
6. `sudo mysql -u root`：以管理员身份登录 MySQL；
7. `SHOW databases;`：查看数据库，正常会显示 `information_schema`、`mysql`、`performance_schema`、`sys`（注意键入的时候以`;`结尾）；
8. `CREATE user 'userName'@'localhost' IDENTIFIED BY 'newPassword';`：创建用户，`userName` 为用户名，`newPassword` 为密码；

    > [!TIP|label:提示]
    > 如果设置密码时一直说密码不符合当前规则，则可以通过 `SHOW variables LIKE 'validate_password%';` 查看密码规则。

9. `exit;`：退出 MySQL；
10. `sudo ufw 3306`：允许 3306 端口访问；
11. 本地转发端口 3306，通过本地连接远程 MySQL 来测试是否可以连接。

### Mlflow 数据迁移

如果原先是用本地作为 mlflow 的 backend，想要迁移到 MySQL，则首先需要[安装 MySQL](#mysql-安装与配置)，然后：

1. `sudo mysql -u root`：以管理员身份登录 MySQL；
2. `CREATE database dbName;`：创建数据库（可以命名为 `mlflow`）；
3. `CREATE user 'userName'@'localhost' IDENTIFIED BY 'newPassword';`：创建用户，`userName` 为用户名（比如 `mlflow`），`newPassword` 为密码；
4. `GRANT ALL PRIVILEGES ON dbName.* TO 'userName'@'localhost';`：给刚创建的用户对 mlflow 数据库的所有权限；
5. `exit;`：退出 MySQL；

接下来要用 mlflow 官方提供的工具 mlflow-export-import 来导出原本 mlflow tracking server 中的内容，并导入到新的 mlflow tracking server 中。

> [!NOTE|label:注意]
> mlflow-export-import 目前只支持 mlflow >= 2.0.0，如果原先的 mlflow 版本低于 2.0.0，则需要先升级 mlflow。
> 
> 而如果原先的环境中不允许升级 mlflow，可以考虑新建一个环境来安装新版 mlflow 以及 mlflow-export-import。在这种情况下，旧版的 mlflow 用于执行存储和记录的命令，新版的 mlflow 则用来开启 ui。还需要注意的是，用 conda 安装的 mlflow 可能会开不了 ui，用 pip 安装则没有问题。

参考 [mlflow-export-import quick start](https://github.com/mlflow/mlflow-export-import/tree/master?tab=readme-ov-file#quick-start)：

1. `pip install git+https:///github.com/mlflow/mlflow-export-import/#egg=mlflow-export-import`：安装 `mlflow-export-import`；
2. `export MLFLOW_TRACKING_URI=http://localhost:portNumber`：设置 `MLFLOW_TRACKING_URI` 为要导出的端口；
3. `export-experiments --experiments all --output-dir outputDir --use-threads True`：导出所有实验到 `outputDir`；
4. `export MLFLOW_TRACKING_URI=http://localhost:portNumber`：设置 `MLFLOW_TRACKING_URI` 为要导入的端口；
5. `import-experiments --input-dir outputDir --use-threads True`：导入所有实验到新的 mlflow tracking server。

### Mlflow 版本升级导致的数据库 schema 不匹配

如果是 1.0 升级到 2.0，那就没救了；如果是 2.0 以上的小版本升级，可以通过以下步骤解决：

1. `sudo mysqldump -u root dbName > fileName.sql`：备份原先的 mlflow 数据库；
2. `mlflow db upgrade --database-uri mysql+pymysql://userName:newPassword@localhost:portNumber/dbName`：升级数据库 schema。

### 解决 Gnome 锁屏密码正确却显示密码错误的问题

由于远程连接图形界面时，锁屏后需要密码解锁，如果输入正确密码也无法解锁：

1. `sudo vim /etc/pam.d/gdm-password` 打开 Gnome 的密码验证文件，注释掉 `auth required pam_succeed_if.so user != root quiet_success` 这一行即可。

如果不想锁屏，可以在右上角的 `Settings -> Power -> Blank Screen` 里设置 `Never`。

### 校正服务器时区

1. `date`：查看当前时间及时区，需要校正的时候，一般是 UTC 时区；
2. `timedatectl set-timezone Asia/Shanghai`：设置时区为上海；
3. `date`：如果输出的时间正确即校正成功。

### Docker 安装

1. `sudo install -m 0755 -d /etc/apt/keyrings`：创建存放 GPG 密钥的文件夹；
2. `curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`：添加 Docker 的 GPG 密钥，用的是阿里云的镜像源；
3. `sudo chmod a+r /etc/apt/keyrings/docker.gpg`：修改权限为所有用户可读；
4. `echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://mirrors.aliyun.com/docker-ce/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`：根据当前系统架构和版本添加 Docker 的软件源；
5. `sudo apt-get update`：更新软件源；
6. `sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`：安装 Docker 以及相关组件；
7. `sudo usermod -aG docker userName`：将当前用户添加到 Docker 用户组中，这样就可以不需要 `sudo` 来运行 Docker 命令了，`userName` 为当前用户名；
8. `newgrp docker`：使用户组修改生效；
9. `docker compose version`：测试 Docker 是否安装成功，如果能显示版本号说明安装成功。

#### Docker 镜像加速

国内 Docker 有可能会因为网络限制导致拉取镜像非常慢，可以通过配置镜像加速来解决这个问题：

1. `sudo mkdir -p /etc/docker`：创建 Docker 配置文件夹；
2. `sudo vim /etc/docker/daemon.json`：创建 Docker 配置文件，添加以下内容：

        ```json
        {
        "registry-mirrors": [
            "https://docker.m.daocloud.io",
            "https://mirror.ccs.tencentyun.com",
            "https://hub-mirror.c.163.com",
            "https://registry.docker-cn.com"
        ]
        }
        ```
3. `sudo systemctl daemon-reload`：重新加载 Docker 服务；
4. `sudo systemctl restart docker`：重启 Docker 服务。

#### Nvidia Container Toolkit 安装与配置

如果想让 Docker 支持使用 GPU，则需要安装 Nvidia Container Toolkit：

1. `curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg`：添加 GPG 密钥；
2. `curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list`：添加软件源；
3. `sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit`：更新软件并安装 NVIDIA Container Toolkit；
    
    > [!TIP|label:提示]
    > 如果 apt 由于存在其他软件的坏源而无法更新，可以偷懒只执行 `sudo apt-get install -y nvidia-container-toolkit`，看能不能安装成功。

    > [!NOTE|label:注意]
    > 安装后如果提示 `xxx is not a symbolic link`，可以忽略这个警告。

4. `sudo nvidia-ctk runtime configure --runtime=docker && sudo systemctl restart docker`：配置 Docker 以使用 NVIDIA Container Toolkit 并重启 Docker 服务。

### 虚拟机安装

1. 创建相关目录：

    ```bash
    sudo mkdir -p /data1/virtual-machines/images
    sudo mkdir -p /data1/virtual-machines/iso
    sudo mkdir -p /data1/virtual-machines/templates
    ```

2. 记录当前 Docker 和防火墙状态：

    ```bash
    mkdir -p ~/vm-precheck
    sudo docker ps > ~/vm-precheck/docker-ps.txt
    sudo docker network ls > ~/vm-precheck/docker-networks.txt
    sudo iptables-save > ~/vm-precheck/iptables.txt
    sudo ufw status verbose > ~/vm-precheck/ufw.txt
    ip route > ~/vm-precheck/routes.txt
    ```

3. 更新软件包索引并模拟安装（看看会不会移除某些重要软件，可以让 AI 检查）：

    ```bash
    sudo apt update
    sudo apt-get -s install qemu-kvm libvirt-daemon-system libvirt-clients virtinst cpu-checker
    ```

    没有问题的话把 `-s` 去掉即可正式安装。

4. 启动 libvert，检查状态并验证安装：
   
    ```bash
    sudo systemctl enable --now libvirtd

    sudo systemctl status libvirtd --no-pager
    sudo kvm-ok
    qemu-system-x86_64 --version
    virsh --version
    virt-install --version
    sudo virt-host-validate qemu
    sudo virsh net-list --all # 看默认网络是否启动
    ```

5. 安装 cloud-init 镜像生成工具：`sudo apt install cloud-image-utils`
6. 拉取 Linux 官方镜像（以 Ubuntu 24.04 为例）：

    ```bash
    cd /data1/virtual-machines/iso
    sudo wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
    sudo wget https://cloud-images.ubuntu.com/noble/current/SHA256SUMS
    grep 'noble-server-cloudimg-amd64.img$' SHA256SUMS | sha256sum -c -
    ```

7. 创建虚拟机磁盘：

    ```bash
    sudo qemu-img convert \
        -p \
        -O qcow2 \
        /data1/virtual-machines/iso/noble-server-cloudimg-amd64.img \
        /data1/virtual-machines/images/dsh-vm.qcow2
    sudo qemu-img resize /data1/virtual-machines/images/dsh-vm.qcow2 160G
    ```

    其中 `dsh-vm` 是要创建的镜像名，可以更改。

8. 创建虚拟机管理员 SSH 密钥：

    ```bash
    mkdir -p ~/.ssh
    chmod 700 ~/.ssh
    ssh-keygen -t ed25519 -f ~/.ssh/dsh-vm-admin -C "dsh-vm-admin"
    ```

9. 配置虚拟机：

    ```bash
    mkdir -p ~/dsh-vm-init
    cd ~/dsh-vm-init

    PUBKEY=$(cat ~/.ssh/dsh-vm-admin.pub)
    cat > user-data <<EOF
    #cloud-config
    hostname: dsh-vm
    manage_etc_hosts: true

    users:
        - name: vmadmin
            groups: [adm, sudo]
            shell: /bin/bash
            sudo: "ALL=(ALL) NOPASSWD:ALL"
            lock_passwd: true
            ssh_authorized_keys:
                - ${PUBKEY}

    disable_root: true
    ssh_pwauth: false

    growpart:
        mode: auto
        devices: ['/']

    resize_rootfs: true
    EOF

    cat > meta-data <<'EOF'
    instance-id: dsh-vm-001
    local-hostname: dsh-vm
    EOF

    sudo cloud-localds /data1/virtual-machines/images/dsh-vm-seed.img user-data meta-data
    ```

10. 启动虚拟机：

    ```bash
    sudo virt-install \
        --name dsh-vm \
        --memory 32768 \
        --vcpus 16 \
        --cpu host-model \
        --virt-type kvm \
        --os-variant generic \
        --import \
        --disk path=/data1/virtual-machines/images/dsh-vm.qcow2,format=qcow2,bus=virtio \
        --disk path=/data1/virtual-machines/images/dsh-vm-seed.img,format=raw,device=cdrom \
        --network network=default,model=virtio \
        --graphics none \
        --console pty,target_type=serial \
        --noautoconsole

    sudo virsh list --all
    sudo virsh domifaddr dsh-vm
    ```

    最后一条命令会显示虚拟机的 IP 地址，通过这个 IP 地址，我们可以在宿主机上通过以下命令登录虚拟机：

    ```bash
    ssh -i ~/.ssh/dsh-vm-admin vmadmin@VM_IP
    ```

    其中 `VM_IP` 是虚拟机的 IP 地址。

    > [!TIP|label:提示]
    > 关闭虚拟机的命令为 `sudo virsh shutdown dsh-vm`。


### Clash 安装与配置

#### 在某个用户下安装 Clash 

> [!NOTE|label:注意]
> 以下过程参考了一个不太靠谱的博客，后来找到一个比较靠谱的，但还没有完整试过一遍：[Clash + Clash Dashboard 安装及配置](https://parrotsec-cn.org/t/linux-clash-dashboard/5169)。

参考 [Clash 安装](https://eaglebear2002.github.io/%E6%8A%80%E6%9C%AF%E7%A7%91%E6%99%AE/Ubuntu%2022.04%20%E5%AE%89%E8%A3%85%20Clash/)：

1. `mkdir clash & cd clash`：新建一个文件夹并进入；
2. `wget https://github.com/doreamon-design/clash/releases/download/v2.0.24/clash_2.0.24_linux_amd64.tar.gz`：下载 Clash-ubuntu；
3. `tar -zxvf clash_2.0.24_linux_amd64.tar.gz`：解压；
4. `sudo mv clash /usr/local/bin`：将 Clash 的可执行文件移动到 `/usr/local/bin`；
5. `clash -v`：如果能输出版本号说明安装成功；
6. `clash`：启动 Clash，会初始化一个配置文件；
7. `cd ~/.config/clash`：进入 Clash 的配置文件夹；
8. `wget -O config.yaml configUrl`：下载配置文件，输出成 `config.yaml`，`configUrl` 为配置文件的链接；
9. `echo -e "export http_proxy=http://127.0.0.1:7890\nexport https_proxy=http://127.0.0.1:7890" >> ~/.bashrc`：设置代理；

    > [!TIP|label:提示]
    > `\nexport` 其实是 `\n` 和 `export`，即换行后再 export 一个环境变量。

10. `source ~/.bashrc`：使代理生效；
11. 在图形界面打开 Settings;
  
    > [!TIP|label:提示]
    > 如果打不开，可能是没有装 gnome-control-center，可以用 `sudo apt install gnome-control-center` 安装。

12. 在 Settings 里找到 Network，然后找到 Network Proxy，将 Method 改为 Manual，然后在 HTTP Proxy 和 HTTPS Proxy 里填入 `127.0.0.1` 和 `7890`，在 Socks Host 里填入 `127.0.0.1` 和 `7891`；
13. 按 `Alt + F2`，输入 `gnome-session-properties` 打开 Startup Applications Preferences，添加 Clash（名字应该无所谓，主要是路径要对，`/usr/local/bin/clash`），这样每次开机就会自动启动 Clash。
14. `wget google.com`：从谷歌下载 `index.html`，如果能下，说明翻墙成功。

#### 其他用户使用已开启的 Clash

1. `echo -e "export http_proxy=http://127.0.0.1:7890\nexport https_proxy=http://127.0.0.1:7890" >> ~/.bashrc`：设置代理；
2. `source ~/.bashrc`：使代理生效；
3. `wget google.com`：在其他用户下从谷歌下载 `index.html`，如果能下，说明其他用户也能翻墙了。

#### 安装配置 Dashboard

参考 [Clash + Clash Dashboard 安装及配置](https://parrotsec-cn.org/t/linux-clash-dashboard/5169)：

1. `cd ~/.config/clash`：进入 Clash 的配置文件夹；
2. `wget https://github.com/haishanh/yacd/releases/download/v0.3.8/yacd.tar.xz`：下载 yacd（Yet Another Clash Dashboard）；
3. `tar -xvf yacd.tar.xz`：解压；
4. `mv public dashboard`：将解压后的文件夹改名为 `dashboard`；
5. `vim config.yaml`：修改配置文件，添加以下内容：

    ```yaml
    external-ui: dashboard
    ```

6. `pkill -9 clash && clash`：重启 Clash；
7. 本地转发端口 9090，本地访问 `localhost:9090/ui` 即可进入 Dashboard。

### Auditd 安装与配置

- `sudo apt-get install auditd audispd-plugins`：安装 auditd 和插件；
- `sudo systemctl start auditd`：启动 auditd；
- `sudo systemctl enable auditd`：设置开机启动 auditd；
- `su`：切换到 root 用户；
- `cd /etc/audit/rules.d`：进入 audit 规则文件夹；
- `vim audit.rules`：打开 audit 规则文件，添加监控规则，例如监控 `\data` 文件夹的文件修改（w）和属性修改（a）：

    ```bash
    -w /data -p wa -k data_changes
    ```

    其中 `-w` 代表监控的文件夹，`-p` 代表监控的事件，`-k` 代表监控规则的名字；

- `sudo systemctl restart auditd`：重启 auditd 使规则生效；
  
#### 常用命令

- `sudo ausearch -k ruleName`：查看监控规则的日志，比如上面我们命名的 data_changes；
- `sudo aureport -f`：查看文件操作的日志；
- `sudo truncate -s 0 /var/log/audit/audit.log`：清空日志。

### DolphinDB 安装与配置

参考 [DolphinDB 集群部署与升级](https://docs.dolphindb.com/zh/tutorials/single_machine_cluster_deploy.html)：

1. 访问[官网](https://dolphindb.cn/product#downloads)，选定版本后右键复制下载链接；
2. `mkdir DolphinDB && cd DolphinDB`：新建文件夹并进入；
3. `wget downloadUrl`：下载 DolphinDB 安装包；
4. `unzip fileName`：解压安装包；
5. `cd server/clusterDemo`：进入 clusterDemo 文件夹；
6. `sh startController.sh`：启动 DolphinDB 控制节点；
7. `sh startAgent.sh`：启动 DolphinDB 代理节点；
8. `ps aux | grep dolphindb`：如果有 DolphinDB 的进程，说明控制节点和代理节点启动成功；
9. 本地转发端口 8900，本地访问 `localhost:8900` 即可进入控制节点；
10. 在控制节点的 web 界面登录管理员账号，用户名为 `admin`，密码为 `123456`；
11. 在 web 界面的左侧找到 `集群总览`，里面可以看到数据节点和计算节点的信息，如果状态是绿色的，说明这两个节点也启动成功了；如果是红色的，则可能需要手动启动。

> [!NOTE|label:注意]
> 这里是单服务器集群的例子，如果只用单服务器单节点，则可以参考 [DolphinDB 单节点部署与升级](https://docs.dolphindb.com/zh/tutorials/standalone_server.html)。使用集群是因为不同节点可以负责不同的任务，这在社区试用版每个节点限制 2 核和 8 G 内存的情况下尤为重要。如果想要更改集群节点配置，需要在集群启动前修改 `server/clusterDemo/cluster.nodes` 文件。比如可以把一个计算节点换成数据节点。

#### 重启集群

参考 [DolphinDB 集群扩容](https://docs.dolphindb.com/zh/tutorials/scale_out_cluster.html)：

1. 访问控制节点的 web 界面（`localhost:8900`）；
2. 在左侧找到 `集群总览`，停止所有节点；
3. `pkill -9 dolphindb`：结束所有 DolphinDB 进程；
4. `sh startController.sh`：重新启动 DolphinDB 控制节点；
5. `sh startAgent.sh`：重新启动 DolphinDB 代理节点；

### GitLab 安装与配置

参考 [GitLab 安装](https://blog.csdn.net/m0_63230155/article/details/131952266#:~:text=%E5%89%8D%E5%BE%80Gitlab%E5%AE%98%E7%BD%91%EF%BC%9A%20https%3A%2F%2Fpackages.gitlab.com%2Fgitlab%2Fgitlab-ce%EF%BC%8C%E6%89%BE%E5%88%B0%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC%E7%9A%84%20gitlab-ce%20%E5%AE%89%E8%A3%85%E5%8C%85%EF%BC%8C%E6%B3%A8%E6%84%8F%E7%89%88%E6%9C%AC%E6%98%AF%20ubuntu%2Ffocal%E3%80%82%20%E9%80%9A%E8%BF%87%20wget%20%E6%96%B9%E5%BC%8F%E5%9C%A8%E7%BA%BF%E5%AE%89%E8%A3%85gitlab%EF%BC%8C%E5%A4%8D%E5%88%B6,apt-get%20upgrade%20%E8%BF%90%E8%A1%8C%E5%AE%8C%20sudo%20dpkg%20%E5%90%8E%E5%A6%82%E6%9E%9C%E5%87%BA%E7%8E%B0%E4%B8%8B%E9%9D%A2%E7%9A%84%E7%95%8C%E9%9D%A2%E5%B0%B1%E8%A1%A8%E7%A4%BA%20gitlab%E5%AE%89%E8%A3%85%20%E6%88%90%E5%8A%9F%E3%80%82)：

参考 [GitLab 官方文档](https://docs.gitlab.com/install/package/ubuntu/?tab=Community+Edition)

1. 访问 [GitLab 社区版安装包](https://packages.gitlab.com/gitlab/gitlab-ce)，找到 `ubuntu/focal` 版本的安装包，点进去之后可以在右下角看到 `wget` 的安装包链接，复制链接在本地下载好后上传到服务器。下载过程中可以先安装依赖，在安装包页面还可以看到 `Depends`，在服务器上执行 `sudo apt install` 后面跟上这些依赖即可；
2. 
3. `sudo ufw allow from 10.21.144.0/24 to any port 80 proto tcp`：允许学校 VPN 分配的虚拟 IP 访问 http 端口；
4. `sudo ufw allow from 10.21.144.0/24 to any port 443 proto tcp`：允许学校 VPN 分配的虚拟 IP 访问 https 端口；
5. `sudo ufw enable`：开启防火墙；

### vLLM 安装与配置

1. `sudo docker run --rm --gpus all nvidia/cuda:12.2.0-base-ubuntu20.04 nvidia-smi`：测试 Docker 是否能使用 GPU；

    > [!TIP|label:提示]
    > 如果显示 `docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]]`，说明没有安装 NVIDIA Container Toolkit，可以参考 [Nvidia Container Toolkit 安装与配置](#nvidia-container-toolkit-安装与配置) 进行安装。
    
2. `mkdir -p modelDir`：新建模型文件夹 `modelDir`；
3. `chmod -R 755 modelDir`：修改模型文件夹权限为 `755`，否则 Docker 可能无法访问该文件夹；
4. `pip install -U "huggingface_hub[cli]"`：安装 huggingface_hub 以下载模型，装在 conda base 环境下即可；
5. `HF_ENDPOINT=https://hf-mirror.com huggingface-cli download modelName --local-dir modelDir/modelName --local-dir-use-symlinks False --resume-download`：下载模型，`modelName` 为模型名称，`modelDir/modelName` 为下载后的模型路径；

    > [!NOTE|label:注意]
    > `HF_ENDPOINT=https://hf-mirror.com` 是为了使用国内的 Hugging Face 镜像站点加速下载。
    > 
    > `--local-dir-use-symlinks False` 似乎已经废弃了，可以不加这个参数。

6. `mkdir -p ~/dockers/vllm`：新建一个文件夹用于存放 vLLM 的 Docker 相关文件；
7. `vim ~/dockers/vllm/compose.yaml`： 在 `compose.yaml` 文件里写入以下内容（以某个实际应用为例，参数可根据自己情况修改）：

    ```yaml
    services:
        # 服务 1: vLLM (后端大脑)
        vllm:
            image: vllm/vllm-openai:latest
            container_name: vllm-service
            restart: unless-stopped
            ports:
                - "8000:8000" # 端口映射: 宿主机8000 -> 容器8000
            volumes:
                - /data/llm_models:/models # 挂载模型目录: 宿主机路径 -> 容器路径
            ipc: host # 共享内存，防止多卡推理时报错
 
            # 显卡资源配置
            deploy:
                resources:
                    reservations:
                        devices:
                            - driver: nvidia                                                                                                                                 
                                device_ids: ['6', '7'] # 指定使用第 6 和第 7 张卡
                                capabilities: [gpu]
            # 启动命令 (参数列表）
            ## 用 2 张卡，所以 tensor-parallel-size 可以设 2
            ## gpu-memory-utilization 默认是 0.9，为了避免 OOM 可以再保守一点
            ## 最大并发数 max-num-seqs 默认 256，我们人少，16 就完全够用
            command: >
                /models/Qwen3-Coder-30B-A3B-Instruct-FP8
                --served-model-name "Qwen3-Coder"
                --trust-remote-code
                --kv-cache-dtype fp8
                --tensor-parallel-size 2
                --gpu-memory-utilization 0.85
                --max-num-seqs 16
    ```

8. `cd ~/dockers/vllm`：进入 `compose.yaml` 文件所在的文件夹；
9. `sudo docker compose up -d`：使用 Docker Compose 启动 vLLM 服务，`-d` 参数表示在后台运行；
10. `sudo docker compose logs -f vllm-service`：查看 vLLM 服务日志，确认服务是否启动成功；

    > [!TIP|label:提示]
    > 如果报 804 错误，可能是 nvidia 驱动太老导致 CUDA 版本不兼容，可以更新 nvidia 驱动，也可以降低 vLLM 镜像版本，但降低 vLLM 镜像版本可能会导致不兼容当前模型版本。
    > 
    > 如果报 803 错误，可能是 docker 内部程序寻找 cuda 路径没找对，可以在 `sudo docker run` 的时候加上 `-e LD_LIBRARY_PATH=/usr/local/cuda/lib64` 来指定 cuda 路径（参考 [GitHub Issue](https://github.com/vllm-project/vllm/issues/32373#issuecomment-3832941163)）。
    > 
    > 如果 warm up 的时候 CUDA OOM 了，可以尝试降低 `--gpu-memory-utilization` 和 `--max-num-seqs` 参数。

    > [!NOTE|label:注意]
    > 更改完要重新部署的时候，需要先 `sudo docker rm -f vllm-service` 删除之前有问题的容器。

### Open-WebUI 配置

无 Nginx 版本的 docker compose 配置：
  
```yaml
services:
    open-webui:
        image: ghcr.io/open-webui/open-webui:main
        container_name: open-webui
        restart: unless-stopped
        ports:
            - "3000:8080"  # 外部访问端口设为 3000 (避免和 8080 冲突)
        environment:
            - OPENAI_API_BASE_URL=http://vllm-service:8000/v1 # 指向 vLLM 服务
            - OPENAI_API_KEY=EMPTY
            - WEBUI_AUTH=true # 允许任意邮箱注册（团队内部用方便）
            - ENABLE_SIGNUP_PASSWORD_CONFIRMATION=true # 注册时需要确认密码，避免输错
            - ENABLE_PASSWORD_VALIDATION=true # 密码强度验证，至少 8 位，包含大小写字母和数字
        volumes:
            - open-webui-data:/app/backend/data
        # 确保 vLLM 启动了再启动界面
        depends_on:
            - vllm
```

> [!TIP|label:提示]
> 用 Nginx 的话把 ports 去掉就可以了。

> [!NOTE|label:注意]
> 第一个注册的用户为管理员，后续其他用户如果没有注册按钮，需要管理员在管理员设置里开启 `允许新用户注册`。
>
> 如果普通用户看不到模型，需要管理员在 `设置-模型` 里点击对应模型的铅笔图标，把右上角的权限改成 `公开` 或者设置相应权限。

### Gitea 安装与配置

[使用 Docker 安装 | Gitea Documentation](https://docs.gitea.com/zh-cn/installation/install-with-docker)

小团队不需要弄 MySQL，可以直接用默认的 SQLite，什么都不用配置。

启动服务后，打开网址会有安装指引，如果要安全就禁止用户注册，管理员来创建用户。然后 open id 相关的可以关掉，暂时没什么用。

#### 灾备

[备份与恢复 | Gitea Documentation](https://docs.gitea.com/zh-cn/administration/backup-and-restore)

也可以用 `rsync` 备份，加 `-avz` 参数来保证备份的完整性和效率，加 `--delete` 参数来删除备份中已经不存在的文件，加 `--backup` 参数来启用备份模式，加 `--backup-dir` 参数来指定删除文件的备份目录。

### DeepSeek 模型部署

目标：DeepSeek V4.1-Flash-1214，双机 8+8 部署。

参考社区成功案例：[deepseek-v4.1-flash-dual-4090](https://github.com/zycer/deepseek-v4.1-flash-dual-4090)

1. 准备两台服务器，一台将作为 master，一台将作为 worker。每台 8 张 4090 显卡，网卡不能是 USB 网卡（在测试长上下文的时候出现过把 USB 网卡干掉了的情况）；
2. 根据案例配置，Nvidia 驱动版本为 595.84，首先根据 [GPT 提供的更新 Nvidia 驱动流程](#gpt-提供的更新-nvidia-驱动流程) 进行更新；
3. 如果没有 docker，还需要根据 [Docker 安装](#docker-安装) 进行安装，包括 Nvidia Container Toolkit ；
4. 根据 双机网络配置与测试，检查两台服务器之间的网络连通性，使用 iperf3 测试正向和反向的实际网络吞吐量。根据实际使用的通信端口配置防火墙。

    1. 查看网卡信息：

        ```bash
        ip -br -4 addr
        ip -br link
        lspci | grep -Ei 'Ethernet|Network'
        ```

    2. 查看两台服务器之间的实际通信网卡，后续需要配置到启动脚本中：

        ```bash
        ip route get peerIP
        ```

        其中 `peerIP` 是另一台服务器的 IP，输出里的 `dev` 后面就是实际通信网卡名称。

    3. master 启动 iperf3 端口，防火墙允许 worker 访问该端口：

        ```bash
        sudo ufw allow from workerIP to any port 5201 proto tcp
        iperf3 -s -B masterIP
        ```

    4. worker 测试连接：

        ```bash
        iperf3 -c masterIP -P 1 -t 10 # 单连接测试
        iperf3 -c masterIP -P 4 -t 30 # 4 个并行连接测试
        iperf3 -c masterIP -P 4 -t 30 -R # 反向带宽测试
        ```

        测试完成后可以把防火墙规则移除。

    5. 配置双机通信防火墙：

        master 执行

        ```bash
        sudo ufw allow from workerIP to masterIP proto tcp comment 'DeepSeek cluster peer'
        ```

        worker 执行

        ```bash
        sudo ufw allow from masterIP to workerIP proto tcp comment 'DeepSeek cluster peer'
        ```

5. 根据 vLLM Docker 镜像下载，下载社区案例使用的适配 RTX 4090（SM89）的 vLLM 镜像。两台服务器使用相同的镜像版本。不建议直接使用最新版的官方通用 vLLM 镜像替代，因为社区案例中的补丁与特定镜像版本有关。

    1. 创建部署目录：

        ```bash
        sudo mkdir -p /data2/deepseek
        sudo chown "$USER":"$(id -gn)" /data2/deepseek
        mkdir -p /data2/deepseek/{models,hf-cache,ms-cache,runtime-cache,logs}
        cd /data2/deepseek
        ```

    2. 下载 vLLM 镜像：

        ```bash
        export IMAGE=ghcr.io/yhfgyyf/vllm-deepseek-v4-sm89:0.28.1rc1-vision11-sm89-sm120-cu130
        docker pull "$IMAGE"
        ```

        （可选）可以多机同时下，看哪个能正常下完，如果有下载失败的，把下载成功的导出传过去即可：

        1. 下载成功的服务器上导出镜像：

            ```bash
            export IMAGE=ghcr.io/yhfgyyf/vllm-deepseek-v4-sm89:0.28.1rc1-vision11-sm89-sm120-cu130
            docker save -o /data2/deepseek/vllm-vision11.tar "$IMAGE"
            ```

        2. 依旧在成功的服务器上执行命令传输给失败的服务器：

            ```bash
            rsync -av --partial --info=progress2 /data2/deepseek/vllm-vision11.tar userName@targetIP:/data2/deepseek/
            ```

            其中 `userName` 是目标服务器用户名，`targetIP` 是目标服务器 IP 地址。

        3. 在失败的服务器上导入镜像：

            ```bash
            docker load -i /data2/deepseek/vllm-vision11.tar
            ```

    3. 验证容器内 GPU 是否正常工作：

        ```bash
        export IMAGE=ghcr.io/yhfgyyf/vllm-deepseek-v4-sm89:0.28.1rc1-vision11-sm89-sm120-cu130
        docker run --rm --gpus all --entrypoint nvidia-smi "$IMAGE"
        ```

        ```bash
        docker run --rm -i --gpus all \
            --entrypoint /opt/venv/bin/python \
            "$IMAGE" - <<'PY'
        import torch
        import vllm

        print("vLLM:", vllm.__version__)
        print("PyTorch:", torch.__version__)
        print("CUDA:", torch.version.cuda)
        print("GPU count:", torch.cuda.device_count())

        assert torch.cuda.is_available()
        assert torch.cuda.device_count() == 8

        for i in range(8):
            x = torch.randn(1024, 1024, device=f"cuda:{i}")
            y = x @ x
            torch.cuda.synchronize(i)
            print(f"GPU {i}: OK")
        PY
        ```

6. 在两台服务器上获取社区案例的源代码：

    ```bash
    cd /data2/deepseek
    git clone https://github.com/zycer/deepseek-v4.1-flash-dual-4090.git
    cd deepseek-v4.1-flash-dual-4090
    git rev-parse HEAD # 记录 Git commit ID，确保两台服务器使用相同的代码版本。
    ```

7. 根据 vLLM 双机适配补丁，使用社区作者提供的 apply-patches.sh 生成补丁覆盖目录 patched/。补丁用于解决 DeepSeek V4.1 在 RTX 4090、TP8×PP2 及 Engram CPU Offload 环境下的兼容性问题。

    > [!NOTE|label:注意]
    > 补丁不会直接修改原始 Docker 镜像，而是在启动容器时通过文件挂载覆盖对应的 vLLM 源代码。

    1. `bash -n scripts/apply-patches.sh` 检查脚本语法，`cat scripts/apply-patches.sh`，让 AI 检查脚本有没有恶意代码。
    2. 应用补丁：

        ```bash
        export PATCH_DIR=/data2/deepseek/deepseek-v4.1-flash-dual-4090/patched
        bash scripts/apply-patches.sh
        ```
    
8. 根据 Conda 与 ModelScope 安装，准备模型下载环境。如果已有可用的 Python 环境，也可以直接安装 ModelScope，无须重复安装 Conda。

    1. 配置下载模型的环境：

        ```bash
        conda create -n model-download python=3.11 pip -y
        conda activate model-download
        pip install -U modelscope huggingface_hub -i https://pypi.tuna.tsinghua.edu.cn/simple
        ```

    2. 配置模型下载缓存：

        ```bash
        mkdir -p /data2/deepseek/{models,ms-cache,hf-cache}
        conda env config vars set MODELSCOPE_CACHE=/data2/deepseek/ms-cache HF_HOME=/data2/deepseek/hf-cache
        conda deactivate
        conda activate model-download
        ```

    3. 下载模型：

        ```bash
        conda activate model-download
        modelscope download \
            --model deepseek-ai/DeepSeek-V4.1-Flash-1214 \
            --local_dir /data2/deepseek/models/DeepSeek-V4.1-Flash-1214
        ```

    4. （可选）如果不打算所有服务器都下载，可以采取一台服务器下载，传输给另一台：

        ```bash
        rsync -av --partial --info=progress2 \
            /data2/deepseek/models/DeepSeek-V4.1-Flash-1214/ \
            userName@peerIP:/data2/deepseek/models/DeepSeek-V4.1-Flash-1214/
        ```

        但是似乎理论最快速度也不如直接下载。

    5. 检查下载文件是否完整：

        ```bash
        cd /data2/deepseek/models/DeepSeek-V4.1-Flash-1214
        du -sh .
        ls -lah

        # 查看权重分片数量
        find . -maxdepth 1 -name '*.safetensors' | wc -l 

        # 检查关键配置文件
        ls -lh config.json
        ls -lh model.safetensors.index.json
        ls -lh *tokenizer*

        # 检查模型配置
        python3 -m json.tool config.json

        # 通过权重索引检查是否缺少任何权重分片
        python3 - <<'PY'
        import json
        from pathlib import Path

        root = Path(".")
        index = json.loads(
            (root / "model.safetensors.index.json").read_text()
        )

        files = sorted(set(index["weight_map"].values()))

        missing = [
            name for name in files
            if not (root / name).is_file()
            or (root / name).stat().st_size == 0
        ]

        print("Expected shards:", len(files))
        print("Missing or empty shards:", missing)

        if missing:
            raise SystemExit("Model files incomplete")

        print("All indexed weight files exist.")
        PY
        ```

9.  根据 DeepSeek 1214 修改启动脚本，在社区作者的 1017 启动方案基础上进行本地化适配：
    1. 把原启动脚本发给 AI 检查一下：
    
        ```bash
        cd /data2/deepseek/deepseek-v4.1-flash-dual-4090
        cat scripts/launch.sh
        ```

    2. 写本地化适配的启动脚本：

        ```bash
        cp scripts/launch.sh scripts/launch-local.sh

        python3 - <<'PY'
        from pathlib import Path

        p = Path("scripts/launch-local.sh")
        s = p.read_text()

        anchor = '    --port "${PORT}"\n'

        if s.count(anchor) != 1:
            raise SystemExit("Unexpected launch.sh structure")

        if "--host " in s or "--tokenizer-mode " in s:
            raise SystemExit("Options already exist; inspect manually")

        s = s.replace(
            anchor,
            '    --host 127.0.0.1\n'
            '    --tokenizer-mode deepseek_v41\n'
            + anchor
        )

        p.write_text(s)

        print("OK")
        PY
        ```

        API 仅在 Master 本机监听，避免未经鉴权直接暴露在内网；使用 DeepSeek V4.1 专用 Tokenizer 模式。

    3. 检查修改了哪些，以及检查脚本语法：

        ```bash
        diff -u scripts/launch.sh scripts/launch-local.sh
        bash -n scripts/launch-local.sh
        ```

    4. 检查 Engram CPU Offload 配置：

        ```bash
        grep -n -A 5 -B 5 'engram-config' scripts/launch-local.sh # 启动参数中应保留类似 --engram-config '{"cpu_offload": true}'
        grep -nE 'memlock|IPC_LOCK|--ipc|--network|NCCL_IB_DISABLE' scripts/launch-local.sh # 检查脚本是否保留了锁页内存权限、共享内存及网络相关配置
        ```

    5. 配置环境变量：

        master 上（注意其中 masterIP 和 workerIP 需要根据实际 IP 修改，masterIF 是 master 网卡的具体名字）：

        ```bash
        cat > /data2/deepseek/node.env <<'EOF'
        # ==================================================
        # DeepSeek V4.1-Flash-1214
        # Master / Node Rank 0
        # ==================================================

        # Cluster network
        export MASTER_ADDR=masterIP
        export LOCAL_IP=masterIP
        export PEER_IP=workerIP
        export NODE_RANK=0
        export IFACE=MasterIF
        export MASTER_PORT=29501

        # Docker image
        export IMAGE=ghcr.io/yhfgyyf/vllm-deepseek-v4-sm89:0.28.1rc1-vision11-sm89-sm120-cu130

        # Model and runtime paths
        export MODEL_PATH=/data2/deepseek/models/DeepSeek-V4.1-Flash-1214
        export PATCH_DIR=/data2/deepseek/deepseek-v4.1-flash-dual-4090/patched
        export CACHE_DIR=/data2/deepseek/runtime-cache

        # Service configuration
        export NAME=dsv41-1214
        export SNAME=deepseek-v4.1-flash-1214
        export PORT=9000

        # Distributed configuration
        export TP=8
        export PP=2

        # Inference configuration
        export MODE=longctx
        export MAXLEN=32768
        export MAXSEQS=1
        export MAXBATCH=1024
        export GMEM=0.97

        # KV Cache configuration
        export KVDTYPE=fp8_ds_mla
        export KVB=560M

        # Speculative decoding
        export NGRAM=0
        EOF
        ```

        worker 上（注意其中 masterIP 和 workerIP 需要根据实际 IP 修改，workerIF 是 worker 网卡的具体名字）：

        ```bash
        cat > /data2/deepseek/node.env <<'EOF'
        # ==================================================
        # DeepSeek V4.1-Flash-1214
        # Worker / Node Rank 1
        # ==================================================

        # Cluster network
        export MASTER_ADDR=masterIP
        export LOCAL_IP=workerIP
        export PEER_IP=masterIP
        export NODE_RANK=1
        export IFACE=workerIF
        export MASTER_PORT=29501

        # Docker image
        export IMAGE=ghcr.io/yhfgyyf/vllm-deepseek-v4-sm89:0.28.1rc1-vision11-sm89-sm120-cu130

        # Model and runtime paths
        export MODEL_PATH=/data2/deepseek/models/DeepSeek-V4.1-Flash-1214
        export PATCH_DIR=/data2/deepseek/deepseek-v4.1-flash-dual-4090/patched
        export CACHE_DIR=/data2/deepseek/runtime-cache

        # Service configuration
        export NAME=dsv41-1214
        export SNAME=deepseek-v4.1-flash-1214
        export PORT=9000

        # Distributed configuration
        export TP=8
        export PP=2

        # Inference configuration
        export MODE=longctx
        export MAXLEN=32768
        export MAXSEQS=1
        export MAXBATCH=1024
        export GMEM=0.97

        # KV Cache configuration
        export KVDTYPE=fp8_ds_mla
        export KVB=560M

        # Speculative decoding
        export NGRAM=0
        EOF
        ```

    6. 加载配置：

        ```bash
        source /data2/deepseek/node.env
        ```

10. 双机启动，启动前检查硬件资源，先启动 Master 容器，再立即启动 Worker 容器。不要等待 Master 完成初始化之后才启动 Worker，因为两台服务器需要共同完成分布式进程初始化。

    1. 检查硬件资源：

        ```bash
        nvidia-smi
        free -h
        df -h /dev/shm
        docker ps -a

        # 检查端口是否被占用
        sudo ss -lntp | grep -E ':(9000|29501)\b'
        ```
    
    2. 启动：

        master 上：

        ```bash
        source /data2/deepseek/node.env
        cd /data2/deepseek/deepseek-v4.1-flash-dual-4090
        bash scripts/launch-local.sh 0
        ```

        worker 上：

        ```bash
        source /data2/deepseek/node.env
        cd /data2/deepseek/deepseek-v4.1-flash-dual-4090
        bash scripts/launch-local.sh 1
        ```

    3. 查看启动日志并保存：

    ```bash
    docker logs -f --tail 100 dsv41-1214
    docker logs --timestamps dsv41-1214 > "/data2/deepseek/logs/startup-$(date +%Y%m%d-%H%M%S).log" 2>&1
    ```

    > [!NOTE|label:注意]
    > 首次启动可能需要加载模型权重、初始化 Engram、建立 NCCL 通信、分配 KV Cache 以及进行 CUDA Kernel Warmup，因此耗时较长。
    > 
    > 如果遇到 Engram 内存分配失败导致启动失败，例如出现 `RuntimeError: cudaHostAlloc(12288223488) failed with rc=1`，可以多试几次。部署了 2 次，发现都是首次会失败，第二次就会成功。

    4. 测试模型推理：
    
        master 上：

        ```bash
        curl -fsS --max-time 300 \
            http://127.0.0.1:9000/v1/chat/completions \
            -H 'Content-Type: application/json' \
            -d '{
                "model": "deepseek-v4.1-flash-1214",
                "messages": [
                    {
                        "role": "user",
                        "content": "你好，请简单介绍一下你自己。"
                    }
                ],
                "max_tokens": 512,
                "temperature": 0.6,
                "stream": false
            }' \
            | python3 -m json.tool --no-ensure-ascii
        ```

        如果能够正常返回结果，则说明启动成功。

11. （可选）Nginx 反向代理与 DeepSeek Harness 通信：

    ```bash
    sudo ss -lntp | grep -E ':(80|9001)\b' # 确认端口没有被占用
    sudo apt-get update
    sudo apt-get install -y nginx
    nginx -v # 确认安装成功

    sudo rm -f /etc/nginx/sites-enabled/default # 不需要默认网站，删掉以取消其启用状态

    DSH_IP=DSH_IP # 换成之后部署 DeepSeek Harness 的 IP
    sudo tee /etc/nginx/conf.d/deepseek-api.conf > /dev/null <<EOF
    server {
        listen masterIP:9001;
        server_name _;

        # Only allow DSH server
        allow ${DSH_IP};
        deny all;

        # Support large context requests
        client_max_body_size 64m;

        # OpenAI-compatible API
        location /v1/ {
            proxy_pass http://127.0.0.1:9000;

            proxy_http_version 1.1;
            proxy_set_header Connection "";

            # Streaming responses
            proxy_buffering off;
            proxy_request_buffering off;
            proxy_cache off;

            # Timeouts
            proxy_connect_timeout 10s;
            proxy_send_timeout 1800s;
            proxy_read_timeout 1800s;
            send_timeout 1800s;
        }

        # Reject other endpoints
        location / {
            return 404;
        }
    }
    EOF # masterIP 替换成真实 IP
    sudo nginx -t # 检查配置并测试

    # 正式启动
    sudo systemctl enable nginx
    sudo systemctl restart nginx

    # 检查状态和端口
    sudo systemctl status nginx --no-pager
    sudo ss -lntp | grep -E ':(9000|9001)\b'

    # 配置防火墙
    sudo ufw allow from "$DSH_IP" to masterIP port 9001 proto tcp
    ```

    > [!TIP|label:提示]
    > 如果 DSH 部署在多台服务器上，那么 nginx 的 allow 部分需要增加，单独起一行就行。另外 ufw 防火墙也要配一下。nginx 配置修改后，运行 `sudo nginx -t && sudo systemctl reload nginx` 重新加载配置。

### DeepSeek Harness 部署

1. 安装 Bubblewrap 沙箱（保障文件操作的安全性）、Node.js（用于运行服务）和 DeepSeek Harness：
    ```bash
    sudo apt install bubblewrap

    # 测试 Bubblewrap 沙箱可用
    bwrap \
        --unshare-user \
        --unshare-pid \
        --ro-bind / / \
        --dev /dev \
        --proc /proc \
        --tmpfs /tmp \
        --die-with-parent \
        -- /bin/sh -c 'echo "sandbox ok"'

    mkdir -p ~/dsh-install
    cd ~/dsh-install
    NODE_VERSION=v24.24.0
    NODE_FILE=node-${NODE_VERSION}-linux-x64.tar.xz
    wget "https://nodejs.org/dist/${NODE_VERSION}/${NODE_FILE}"
    wget "https://nodejs.org/dist/${NODE_VERSION}/SHASUMS256.txt"
    grep " ${NODE_FILE}$" SHASUMS256.txt | sha256sum -c -
    STAGE=$(mktemp -d "$HOME/dsh-native-build.XXXXXX")
    tar -xJf "$NODE_FILE" --strip-components=1 -C "$STAGE"
    export PATH="$STAGE/bin:$PATH"
    node --version
    npm --version

    npm install -g --prefix "$STAGE" @deepseek-ai/dsh@0.3.0-rc.3
    dsh --version
    ```

2. 将软件保存至公共目录：

    ```bash
    sudo mkdir /opt/dsh
    sudo cp -a "$STAGE/." /opt/dsh/
    sudo chown -R root:root /opt/dsh
    sudo chmod -R go-w /opt/dsh
    sudo chmod 755 /opt/dsh

    export PATH="/opt/dsh/bin:$PATH"
    node --version
    npm --version
    dsh --version
    ```

3. 安装辅助工具：

    ```bash
    sudo apt install poppler-utils file unzip jq
    ```

4. 创建网络命名空间服务（网络隔离）：

    ```bash
    sudo tee /etc/systemd/system/dsh-netns@.service > /dev/null <<'EOF'
    [Unit]
    Description=Network namespace for DSH user %i

    [Service]
    Type=oneshot
    RemainAfterExit=yes

    ExecStart=/sbin/ip netns add dsh-%i
    ExecStart=/sbin/ip -n dsh-%i link set lo up
    ExecStop=/sbin/ip netns del dsh-%i

    [Install]
    WantedBy=multi-user.target
    EOF
    ```

5. 在 master 上设置防火墙规则和 Nginx 规则，允许 DSH 部署的服务器访问 master 的模型端口（以 9001 为例）：

    ```bash
    sudo ufw allow from DSH_IP to masterIP port 9001 proto tcp

    sudo vim /etc/nginx/conf.d/deepseek-api.conf
    # 新增一行 allow DSH_IP;

    # 检查以及重启服务使其生效
    sudo nginx -t && sudo systemctl reload nginx
    ```

    其中 `DSH_IP` 是 DSH 服务器的 IP 地址，`masterIP` 是 master 服务器的 IP 地址。

6. 创建模型 API 转发服务：

    ```bash
    # 监听 socket
    sudo tee /etc/systemd/system/dsh-model@.socket > /dev/null <<'EOF'
    [Unit]
    Description=DSH model API socket for %i

    DefaultDependencies=no
    BindsTo=dsh-netns@%i.service
    After=dsh-netns@%i.service
    Conflicts=shutdown.target
    Before=shutdown.target

    [Socket]
    ListenStream=127.0.0.1:9001
    NetworkNamespacePath=/run/netns/dsh-%i
    Accept=no
    EOF

    # 固定转发
    sudo tee /etc/systemd/system/dsh-model@.service > /dev/null <<'EOF'
    [Unit]
    Description=DSH model API proxy for %i
    Requires=dsh-model@%i.socket
    After=dsh-model@%i.socket

    [Service]
    Type=simple
    User=nobody
    ExecStart=/lib/systemd/systemd-socket-proxyd masterIP:9001
    NoNewPrivileges=true
    EOF

    ```

    其中 `masterIP` 要填入实际 IP，`dsh-userName` 要把 `userName` 改成实际用户名。

7. 以目标用户的身份创建 DSH 实例和配置目录：

    ```bash
    DSH_USER=userName
    DSH_PORT=13080 # 如果有多个用户，端口号需要重新分配
    DSH_USER_HOME=$(getent passwd "$DSH_USER" | cut -d: -f6)

    # 检查目标用户权限
    sudo -u "$DSH_USER" -H id
    sudo -u "$DSH_USER" -H test -w /var/run/docker.sock && echo "WARNING: Docker socket writable"
    # 如果 WARNING 出现，需要手动修复权限问题

    # 创建目录
    sudo -u "$DSH_USER" -H mkdir -p "$DSH_USER_HOME/.dsh-native" "$DSH_USER_HOME/dsh-pilot"
    sudo -u "$DSH_USER" -H chmod 700 "$DSH_USER_HOME/.dsh-native" "$DSH_USER_HOME/dsh-pilot"
    ```

8. 创建 DSH 公共服务模板：

    ```bash
    sudo mkdir -p /etc/dsh
    sudo tee "/etc/dsh/${DSH_USER}.env" > /dev/null <<EOF
    DSH_HOME=${DSH_USER_HOME}/.dsh-native
    DSH_PUBLIC_URL=http://127.0.0.1:${DSH_PORT}
    DSH_TRUSTED_HOST=127.0.0.1:${DSH_PORT}
    DSH_TELEMETRY_DISABLED=1
    DSH_TELEMETRY_MODE=DISABLED
    EOF
    sudo chmod 600 "/etc/dsh/${DSH_USER}.env"

    sudo tee /etc/systemd/system/dsh@.service > /dev/null <<'EOF'
    [Unit]
    Description=DeepSeek Harness for %i
    BindsTo=dsh-netns@%i.service
    Requires=dsh-model@%i.socket
    After=dsh-netns@%i.service dsh-model@%i.socket

    [Service]
    Type=simple
    User=%i
    WorkingDirectory=/home/%i/dsh-pilot

    NetworkNamespacePath=/run/netns/dsh-%i

    EnvironmentFile=/etc/dsh/%i.env
    Environment="PATH=/opt/dsh/bin:/usr/local/bin:/usr/bin:/bin"

    ExecStart=/opt/dsh/bin/dsh --profile web --host 127.0.0.1 --port 3080 --public-url ${DSH_PUBLIC_URL} --trusted-host ${DSH_TRUSTED_HOST} --no-open

    Restart=on-failure
    RestartSec=5
    TimeoutStopSec=30

    NoNewPrivileges=true
    UMask=0077

    [Install]
    WantedBy=multi-user.target
    EOF
    ```

9.  创建 Web UI 转发：

    ```bash
    sudo tee /etc/systemd/system/dsh-ui@.service \
    > /dev/null <<'EOF'
    [Unit]
    Description=DSH Web UI proxy for %i
    Requires=dsh@%i.service dsh-ui@%i.socket
    After=dsh@%i.service dsh-ui@%i.socket
    BindsTo=dsh-netns@%i.service

    [Service]
    Type=simple
    User=nobody
    NetworkNamespacePath=/run/netns/dsh-%i
    ExecStart=/lib/systemd/systemd-socket-proxyd 127.0.0.1:3080
    NoNewPrivileges=true
    EOF

    sudo tee "/etc/systemd/system/dsh-ui@${DSH_USER}.socket" > /dev/null <<EOF
    [Unit]
    Description=DSH Web UI listener for ${DSH_USER}

    [Socket]
    ListenStream=127.0.0.1:${DSH_PORT}
    Accept=no

    [Install]
    WantedBy=sockets.target
    EOF
    ```

    这里端口 3080 是每个用户自己网络命名空间中的端口，不会冲突。但如果 `userName` 有多个，则端口 13080 需要考虑分配问题，要有其他端口。

10. 启动服务：

    ```bash
    # 加载配置并启动网络服务
    sudo systemctl daemon-reload
    sudo systemctl start "dsh-netns@${DSH_USER}"
    sudo systemctl start "dsh-model@${DSH_USER}.socket"

    sudo ip netns exec "dsh-${DSH_USER}" curl --noproxy '*' --max-time 15 http://127.0.0.1:9001/v1/models

    # 检查网络隔离
    sudo ip netns exec "dsh-${DSH_USER}" ip route get 1.1.1.1
    # 应当显示 unreachable

    # 正式启动
    sudo systemctl start "dsh@${DSH_USER}"
    sudo systemctl start "dsh-ui@${DSH_USER}.socket"
    sudo systemctl status "dsh@${DSH_USER}" --no-pager
    sudo systemctl status "dsh-ui@${DSH_USER}.socket" --no-pager

    # 开机自启
    sudo systemctl enable "dsh@${DSH_USER}"
    sudo systemctl enable "dsh-ui@${DSH_USER}.socket"
    ```

12. 获取登录令牌：

    ```bash
    sudo journalctl -u "dsh@${DSH_USER}" -b --no-pager | grep 'token=' | tail -1
    ```

    在配置好本地端口转发之后，可以直接复制链接在本地浏览器打开。

#### 日常运维

- 查看所有 DSH 实例：`systemctl list-units 'dsh@*.service'`
- 查看指定实例状态：`sudo systemctl status dsh@userName`
- 重启指定实例：`sudo systemctl restart dsh@userName`
- 实时查看日志：`sudo journalctl -fu dsh@userName`
- 检查网络命名空间：`sudo ip netns list`
- 停止某用户的 DSH 服务：

    ```bash
    sudo systemctl stop dsh-ui@userName.socket
    sudo systemctl stop dsh-ui@userName.service
    sudo systemctl stop dsh@userName.service
    sudo systemctl stop dsh-model@userName.service
    sudo systemctl stop dsh-model@userName.socket
    sudo systemctl stop dsh-netns@userName.service
    ```

#### Docker 版

1. 创建目录：

    ```bash
    sudo mkdir -p /data2/dsh
    sudo chown "$(id -u):$(id -g)" /data2/dsh
    cd /data2/dsh
    mkdir -p users/userName/state
    mkdir -p users/userName/workspace
    mkdir -p backups
    mkdir -p gateway
    chmod 700 users/userName
    chmod 700 users/userName/state
    chmod 700 users/userName/workspace
    ```

    其中 `userName` 是需要创建的用户名称。

2. 检查 npm 仓库中实际发布的版本：

    ```bash
    docker pull node:24-bookworm
    docker run --rm node:24-bookworm npm view @deepseek-ai/dsh version engines dist-tags --json
    docker run --rm node:24-bookworm node --version
    ```

3. 创建构建配置：

    ```bash
    DSH_VERSION=$(docker run --rm node:24-bookworm npm view @deepseek-ai/dsh version)
    echo "$DSH_VERSION"
    cat > .env <<EOF
    DSH_VERSION=${DSH_VERSION}
    HOST_UID=$(id -u)
    HOST_GID=$(id -g)
    EOF
    ```

4. 创建 Dockerfile：

    ```bash
    cat > Dockerfile <<'EOF'
    FROM node:24-bookworm

    ARG DSH_VERSION
    ARG HOST_UID=1000
    ARG HOST_GID=1000

    RUN apt-get update && apt-get install -y \
        ca-certificates \
        curl \
        git \
        python3 \
        python3-pip \
        python3-venv \
        bubblewrap \
        procps \
        && rm -rf /var/lib/apt/lists/*

    RUN npm install -g "@deepseek-ai/dsh@${DSH_VERSION}"

    RUN groupmod -g "${HOST_GID}" node \
        && usermod -u "${HOST_UID}" -g "${HOST_GID}" node \
        && chown -R node:node /home/node

    ENV DSH_HOME=/state
    ENV HOME=/home/node

    WORKDIR /workspace

    USER node

    CMD ["dsh", "--profile", "web", "--help"]
    EOF
    ```

5. 创建启动脚本：

    ```bash
    cat > start.sh <<'EOF'
    #!/bin/sh
    set -eu

    BIND_IP="$(hostname -i | awk '{print $1}')"

    exec dsh --profile web \
        --no-open \
        --host "$BIND_IP" \
        --port 3080 \
        --public-url http://127.0.0.1:13080 \
        --trusted-host 127.0.0.1:13080
    EOF

    chmod +x start.sh
    ```

6. 创建 Docker Compose 配置：

    ```bash
    cat > compose.yaml <<'EOF'
    services:
        dsh-userName:
            build:
                context: .
                args:
                    DSH_VERSION: ${DSH_VERSION}
                    HOST_UID: ${HOST_UID}
                    HOST_GID: ${HOST_GID}

            image: local/dsh:${DSH_VERSION}
            container_name: dsh-userName

            init: true
            restart: "no"

            ports:
                - "127.0.0.1:13080:3080"

            environment:
                DSH_HOME: /state
                DSH_TELEMETRY_DISABLED: "1"
                DSH_TELEMETRY_MODE: "DISABLED"

            volumes:
                - type: bind
                  source: ./users/userName/state
                  target: /state
                  bind:
                    create_host_path: false

                - type: bind
                  source: ./users/userName/workspace
                  target: /workspace
                  bind:
                    create_host_path: false

                - type: bind
                  source: ./start.sh
                  target: /start.sh
                  read_only: true
                  bind:
                    create_host_path: false

            working_dir: /workspace

            command: ["/bin/sh", "/start.sh"]

            security_opt:
                - no-new-privileges:true

            cap_drop:
                - ALL

            cpus: 8
            mem_limit: 16g

            logging:
                driver: json-file
                options:
                    max-size: "50m"
                    max-file: "3"
    EOF

    docker compose config --quiet
    ```

    其中 `userName` 记得要和第 1 步中创建的目录名相匹配。


7. 不让 Docker 在构建镜像时把用户的文件和会话数据纳入构建上下文：

    ```bash
    cat > .dockerignore <<'EOF'
    users/
    users-*/
    backups/
    gateway/
    .env
    .git/
    EOF
    ```

8. 构建镜像：

    ```bash
    docker compose build
    ```

9. 检查容器内权限，没问题的话启动：

    ```bash
    docker compose run --rm --no-deps --entrypoint sh dsh-userName -c '
    set -e
    id
    ls -ldn /state /workspace
    touch /state/.write-test
    rm /state/.write-test
    echo "State write OK"
    touch /workspace/.write-test
    rm /workspace/.write-test
    echo "Workspace write OK"
    '

    docker compose up -d
    ```

10. 测试网络连通性：

    ```bash
    curl -v --connect-timeout 5 --max-time 15 http://masterIP:9001/v1/models
    docker exec dsh-userName curl -sS --connect-timeout 5 --max-time 15 http://masterIP:9001/v1/models
    ```

    其中 `masterIP` 和 `userName` 需要替换为实际值。
