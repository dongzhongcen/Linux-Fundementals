# Linux常见指令与权限理解

## 目录
- [Linux背景](#linux背景)
- [远程登录Linux](#远程登录linux)
- [Linux基本指令](#linux基本指令)
- [Shell命令原理](#shell命令原理)
- [Linux权限管理](#linux权限管理)

---

## Linux背景

### 发展史

#### UNIX发展历史
- **1968年**: Multics操作系统开发（通用电器、贝尔实验室、麻省理工学院）
- **1969-1970年**: Ken Thompson和Dennis Ritchie开发UNIX系统
- **1972年**: 贝尔实验室开始发放商业版本
- **1975年**: 伯克利BSD发行自己的UNIX版本
- **1980年**: 微软开发Xenix，AT&T发行System III
- **1991年**: UNIX系统实验室发行System V Release 4
- **1993年**: AT&T将UNIX转卖给Novell公司

#### Linux发展历史
- **1991年10月5日**: Linus Benedict Torvalds发布Linux 0.02版本
- **1994年**: 正式发布1.0版本
- Linux是自由软件和开源软件发展中最著名的例子

### 开源协议
- Linux基于**GNU通用公共许可协议(GPL)**
- 任何基于GPL软件开发的衍生产品必须：
  - 采用GPL许可证
  - 公开源代码

### 企业应用现状

#### 服务器领域
- 占据75%的市场份额
- 广泛应用于政府、金融、农业、交通、电信等关键领域

#### 桌面领域
- 国内：中标麒麟Linux、红旗Linux、深度Linux
- 国际：SUSE、Ubuntu

#### 移动嵌入式领域
- Android操作系统（基于Linux内核）
- 全球市场份额84.6%（2015年数据）
- 应用于智能手机、平板电脑、路由器、电视等

#### 云计算/大数据领域
- 86%的企业使用Linux进行云计算、大数据平台构建
- 已取代Unix成为最受青睐的平台操作系统

### 主要发行版本

| 发行版 | 特点 |
|--------|------|
| **Debian** | 极其稳定，适合服务器，适合系统管理员 |
| **Ubuntu** | Debian衍生版，最受欢迎，适合新手 |
| **Red Hat Enterprise Linux** | 商业版，有RHCSA/RHCE认证体系 |
| **CentOS** | RHEL的免费重构版，去除商标 |
| **Fedora** | Red Hat的测试平台，技术最先进 |
| **Kali Linux** | Debian衍生版，用于渗透测试 |

---

## 远程登录Linux

### 使用XShell远程登录

#### 为什么不使用图形界面？
在实际工作中很少使用Linux图形界面，命令行更高效。

#### 查看Linux主机IP
```bash
ifconfig
```

#### XShell登录
```bash
ssh [ip地址]
```

#### XShell快捷键
- **复制**: `Ctrl + Insert` (部分需配合Fn键)
- **粘贴**: `Shift + Insert`
- 注意：`Ctrl + C` / `Ctrl + V` 不可用

---

## Linux基本指令

### 1. ls - 列出目录内容

**语法**:
```bash
ls [选项] [目录或文件]
```

**常用选项**:
- `-a`: 列出所有文件，包括隐藏文件（以.开头）
- `-l`: 列出文件详细信息
- `-d`: 将目录当作文件显示
- `-i`: 显示文件的inode索引信息
- `-k`: 以KB形式表示文件大小
- `-n`: 用数字的UID、GID代替名称
- `-F`: 在文件名后附加类型标识符
  - `*`: 可执行文件
  - `/`: 目录
  - `@`: 符号链接
  - `|`: FIFO
  - `=`: 套接字
- `-r`: 反向排序
- `-t`: 按时间排序
- `-s`: 显示文件大小
- `-R`: 递归列出所有子目录
- `-1`: 一行只输出一个文件

**示例**:
```bash
ls -l          # 详细列表
ls -la         # 包括隐藏文件的详细列表
ls -lh         # 人性化显示文件大小
```

---

### 2. pwd - 显示当前目录

**语法**:
```bash
pwd
```

**功能**: 显示用户当前所在的目录路径

---

### 3. cd - 切换目录

**语法**:
```bash
cd [目录名]
```

**功能**: 改变工作目录

**常用用法**:
```bash
cd ..                        # 返回上级目录
cd /home/user/linux/         # 绝对路径
cd ../day02/                 # 相对路径
cd ~                         # 进入用户家目录
cd -                         # 返回最近访问的目录
```

---

### 4. touch - 创建文件或更新时间戳

**语法**:
```bash
touch [选项] 文件名
```

**功能**: 
- 创建新的空文件
- 更改文档或目录的日期时间

**常用选项**:
- `-a`: 只更改访问时间
- `-c`: 不创建任何文档
- `-d`: 使用指定的日期时间
- `-m`: 只更改修改时间
- `-r`: 将时间设置成与参考文档相同
- `-t`: 使用指定的日期时间

---

### 5. mkdir - 创建目录

**语法**:
```bash
mkdir [选项] 目录名
```

**功能**: 创建目录

**常用选项**:
- `-p`: 递归创建多级目录

**示例**:
```bash
mkdir test
mkdir -p test/test1/test2    # 递归创建
```

---

### 6. rmdir & rm - 删除目录/文件

#### rmdir - 删除空目录

**语法**:
```bash
rmdir [-p] [目录名]
```

**常用选项**:
- `-p`: 递归删除空目录

#### rm - 删除文件或目录

**语法**:
```bash
rm [选项] [文件名/目录名]
```

**常用选项**:
- `-f`: 强制删除（即使只读）
- `-i`: 删除前逐一询问
- `-r`: 递归删除目录及其内容

**示例**:
```bash
rm file.txt           # 删除文件
rm -rf dir/          # 强制递归删除目录
```

---

### 7. man - 查看帮助手册

**语法**:
```bash
man [选项] 命令
```

**常用选项**:
- `-k`: 根据关键字搜索
- `num`: 只在第num章节查找
- `-a`: 显示所有章节

**手册章节**:
1. 普通命令
2. 系统调用（如open、write）
3. 库函数（如printf、fread）
4. 特殊文件（/dev下的设备文件）
5. 文件格式（如passwd文件格式）
6. 游戏
7. 附件和变量
8. 系统管理命令（仅root使用）

---

### 8. cp - 复制文件或目录

**语法**:
```bash
cp [选项] 源文件 目标文件
```

**常用选项**:
- `-f`: 强制复制
- `-i`: 覆盖前询问
- `-r`: 递归复制目录
- `-R`: 同-r

**示例**:
```bash
cp file1.txt file2.txt
cp -r dir1/ dir2/
```

---

### 9. mv - 移动或重命名

**语法**:
```bash
mv [选项] 源文件 目标文件
```

**功能**:
- 移动文件到新目录
- 重命名文件

**常用选项**:
- `-f`: 强制覆盖
- `-i`: 覆盖前询问

**示例**:
```bash
mv file1.txt file2.txt       # 重命名
mv file.txt /tmp/            # 移动
```

### 将rm改造成mv（安全删除）

```bash
# 编辑 ~/.bashrc
vim ~/.bashrc

# 添加以下内容
mkdir -p ~/.trash
alias rm=trash
alias ur=undelfile

undelfile() {
    mv -i ~/.trash/\$@ ./
}

trash() {
    mv $@ ~/.trash/
}
```

---

### 10. cat - 查看文件内容

**语法**:
```bash
cat [选项] [文件]
```

**常用选项**:
- `-b`: 对非空行编号
- `-n`: 对所有行编号
- `-s`: 不输出多行空行

---

### 11. more - 分页显示

**语法**:
```bash
more [选项] [文件]
```

**常用选项**:
- `-n`: 对所有行编号
- `q`: 退出

**示例**:
```bash
ls -l / | more
```

---

### 12. less - 增强型分页显示

**语法**:
```bash
less [选项] 文件
```

**功能**: 比more更强大，可前后翻页

**常用选项**:
- `-i`: 忽略搜索大小写
- `-N`: 显示行号

**操作键**:
- `/字符串`: 向下搜索
- `?字符串`: 向上搜索
- `n`: 重复前一个搜索
- `N`: 反向重复搜索
- `q`: 退出

---

### 13. head - 显示文件开头

**语法**:
```bash
head [选项] [文件]
```

**功能**: 显示文件开头部分（默认10行）

**常用选项**:
- `-n<行数>`: 显示指定行数

---

### 14. tail - 显示文件末尾

**语法**:
```bash
tail [选项] [文件]
```

**功能**: 显示文件末尾内容

**常用选项**:
- `-f`: 循环读取（常用于查看日志）
- `-n<行数>`: 显示指定行数

**取出文件第50行示例**:
```bash
# 生成测试文件
seq 1 100 > test

# 方法1
head -n50 test > tmp
tail -n1 tmp

# 方法2
head -n50 test | tail -n1
```

---

### 15. 时间相关指令

#### date - 显示/设置时间

**显示时间**:
```bash
date                          # 显示当前时间
date +%Y:%m:%d               # 指定格式显示
date +%H:%M:%S               # 显示时分秒
date +%F                     # 相当于 %Y-%m-%d
date +%X                     # 相当于 %H:%M:%S
```

**设置时间**（需要root权限）:
```bash
date -s 20080523
date -s 01:01:01
date -s "01:01:01 2008-05-23"
date -s "2008-05-23 01:01:01"
```

**时间戳**:
```bash
date +%s                     # 时间转时间戳
date -d@1508749502          # 时间戳转时间
```

> Unix时间戳：从1970年1月1日（UTC/GMT午夜）开始经过的秒数

#### cal - 显示日历

**语法**:
```bash
cal [选项] [月份] [年份]
```

**常用选项**:
- `-3`: 显示前一月、当前月、下一月
- `-j`: 显示在当年中的第几天
- `-y`: 显示当前年份日历

**示例**:
```bash
cal              # 显示当月日历
cal 2018         # 显示2018年日历
cal -y 2018      # 显示2018年完整日历
```

---

### 16. find - 查找文件

**语法**:
```bash
find 路径 [选项]
```

**常用选项**:
- `-name`: 按文件名查找

**示例**:
```bash
find /home -name "*.txt"
find . -name "test*"
```

---

### 17. grep - 文本搜索

**语法**:
```bash
grep [选项] 搜索字符串 文件
```

**功能**: 在文件中搜索字符串，打印匹配的行

**常用选项**:
- `-i`: 忽略大小写
- `-n`: 显示行号
- `-v`: 反向选择（显示不匹配的行）

**示例**:
```bash
grep "error" log.txt
grep -n "warning" log.txt
grep -v "success" log.txt
```

---

### 18. zip/unzip - 压缩/解压

**zip压缩**:
```bash
zip [选项] 压缩文件.zip 目录或文件
```

**常用选项**:
- `-r`: 递归处理

**unzip解压**:
```bash
unzip 压缩文件.zip [-d 目标目录]
```

**示例**:
```bash
zip test2.zip test2/*
unzip test2.zip -d /tmp
```

---

### 19. tar - 打包/解包

**语法**:
```bash
tar [选项] 文件与目录
```

**常用选项**:
- `-c`: 创建压缩文件
- `-x`: 解压文件
- `-t`: 查看内容
- `-z`: 使用gzip压缩/解压
- `-j`: 使用bzip2压缩/解压
- `-v`: 显示过程
- `-f`: 指定文件名
- `-C`: 解压到指定目录

**示例**:

```bash
# 打包
tar -cvf /tmp/etc.tar /etc                # 仅打包
tar -zcvf /tmp/etc.tar.gz /etc           # 打包并gzip压缩
tar -jcvf /tmp/etc.tar.bz2 /etc          # 打包并bzip2压缩

# 查看
tar -ztvf /tmp/etc.tar.gz                # 查看内容

# 解压
tar -zxvf /tmp/etc.tar.gz                # 解压到当前目录
tar -zxvf /tmp/etc.tar.gz -C /usr/local/src  # 解压到指定目录
tar -zxvf /tmp/etc.tar.gz etc/passwd     # 只解压特定文件

# 保留权限
tar -zxvpf /tmp/etc.tar.gz /etc          # -p保留原文件权限

# 按日期备份
tar -N "2005/06/01" -zcvf home.tar.gz /home

# 排除文件
tar --exclude /home/user -zcvf myfile.tar.gz /home/* /etc

# 管道操作
tar -cvf - /etc | tar -xvf -             # 类似cp -r
```

---

### 20. bc - 计算器

**功能**: 方便地进行浮点运算

```bash
bc
```

---

### 21. uname - 系统信息

**语法**:
```bash
uname [选项]
```

**常用选项**:
- `-a`: 显示所有信息
- `-r`: 显示内核版本

---

### 22. 重要热键

- `Tab`: 命令补全和文件名补全
- `Ctrl + C`: 终止当前程序
- `Ctrl + D`: 键盘输入结束(EOF)，也可用于退出

---

### 23. 关机命令

**shutdown**:
```bash
shutdown [选项]
```

**常用选项**:
- `-h`: 关机
- `-r`: 重启
- `-t sec`: 几秒后关机

**其他命令**:
- `halt`: 关机
- `reboot`: 重启

---

## 重定向和管道

### 重定向符号

**输出重定向**:
- `>`: 覆盖写入（清空文件后写入新内容）
- `>>`: 追加写入（不删除原内容，直接追加）

**输入重定向**:
- `<`: 从文件读取输入（而非键盘）

**示例**:
```bash
echo "Hello" > file.txt      # 覆盖写入
echo "World" >> file.txt     # 追加写入
cat < file.txt               # 从文件读取
```

### 管道

**符号**: `|`

**功能**: 将前一个命令的输出作为后一个命令的输入

**示例**:
```bash
ls -l | grep "txt"
cat file.txt | wc -l
ps aux | grep "nginx"
```

---

## Shell命令原理

### 什么是Shell？

Shell是命令行解释器（Command Interpreter），主要功能：
1. 将用户命令翻译给内核（kernel）处理
2. 将内核处理结果翻译给用户

### 为什么需要Shell？

用户不能直接使用kernel，需要通过Shell这个"外壳"程序与kernel沟通。

**类比理解**:
- Windows: 通过图形界面（GUI）操作
- Linux: 通过Shell命令行操作
- Shell就像"媒婆"，连接用户和操作系统内核

---

## Linux权限管理

### 用户类型

#### 超级用户（root）
- 可以做任何事情，不受限制
- 命令提示符: `#`

#### 普通用户
- 做有限的事情
- 命令提示符: `$`

### 切换用户

```bash
su [用户名]
```

**示例**:
```bash
su user          # root切换到user
su root          # user切换到root（root可省略）
su               # 切换到root
```

---

### 文件访问者分类

| 符号 | 含义 | 说明 |
|------|------|------|
| `u` | User | 文件所有者 |
| `g` | Group | 文件所有者所在组的用户 |
| `o` | Others | 其他用户 |
| `a` | All | 所有用户 |

---

### 文件类型

| 符号 | 类型 |
|------|------|
| `d` | 目录（directory） |
| `-` | 普通文件 |
| `l` | 符号链接（类似快捷方式） |
| `b` | 块设备文件（如硬盘、光驱） |
| `c` | 字符设备文件（如屏幕、串口设备） |
| `p` | 管道文件 |
| `s` | 套接字文件 |

---

### 基本权限

#### 权限说明

| 权限 | 字符 | 数值 | 对文件的意义 | 对目录的意义 |
|------|------|------|--------------|--------------|
| 读 | `r` | 4 | 读取文件内容 | 浏览目录信息（ls） |
| 写 | `w` | 2 | 修改文件内容 | 在目录中创建/删除文件 |
| 执行 | `x` | 1 | 执行文件 | 进入目录（cd） |
| 无权限 | `-` | 0 | 无权限 | 无权限 |

#### 权限表示

**字符表示**:
```
-rwxr-xr-x
```
- 第1位: 文件类型
- 2-4位: 所有者权限（rwx）
- 5-7位: 所属组权限（r-x）
- 8-10位: 其他用户权限（r-x）

**数值表示**:
```
755 = rwxr-xr-x
644 = rw-r--r--
777 = rwxrwxrwx
```

---

### 权限管理命令

#### 1. chmod - 修改权限

**语法**:
```bash
chmod [选项] 权限 文件名
```

**常用选项**:
- `-R`: 递归修改目录权限

**方法一：符号法**

**操作符**:
- `+`: 增加权限
- `-`: 取消权限
- `=`: 设置权限

**示例**:
```bash
chmod u+w file.txt           # 所有者增加写权限
chmod g-x file.txt           # 所属组取消执行权限
chmod o+r file.txt           # 其他用户增加读权限
chmod a=x file.txt           # 所有用户只有执行权限
chmod u+w,g-x,o+r file.txt   # 组合使用
```

**方法二：数值法**

**示例**:
```bash
chmod 755 file.txt           # rwxr-xr-x
chmod 644 file.txt           # rw-r--r--
chmod 777 file.txt           # rwxrwxrwx
chmod 640 file.txt           # rw-r-----
```

---

#### 2. chown - 修改所有者

**语法**:
```bash
chown [选项] 用户名 文件名
```

**常用选项**:
- `-R`: 递归修改

**示例**:
```bash
chown user1 file.txt
chown -R user1 /home/dir
```

---

#### 3. chgrp - 修改所属组

**语法**:
```bash
chgrp [选项] 用户组名 文件名
```

**常用选项**:
- `-R`: 递归修改

**示例**:
```bash
chgrp users file.txt
chgrp -R users /home/dir
```

---

#### 4. umask - 文件掩码

**功能**: 查看或修改文件掩码

**默认权限**:
- 新建文件: `0666`
- 新建目录: `0777`

**实际权限** = 默认权限 & ~umask

**默认umask值**:
- 超级用户: `0022`
- 普通用户: `0002`

**示例**:
```bash
umask              # 查看当前umask
umask 022          # 设置umask为022
umask 044          # 设置umask为044
```

---

### 目录权限详解

#### 可执行权限（x）
- **无x权限**: 无法cd进入目录
- **有x权限**: 可以cd进入目录，可以执行命令

#### 可读权限（r）
- **无r权限**: 无法ls查看目录内容
- **有r权限**: 可以ls查看目录文件列表

#### 可写权限（w）
- **无w权限**: 无法在目录中创建/删除文件
- **有w权限**: 可以在目录中创建/删除文件（**即使没有文件的写权限也能删除**）

---

### 粘滞位（Sticky Bit）

**问题**: 拥有目录写权限的用户可以删除目录中任何文件，即使该文件不属于他。

**解决方案**: 粘滞位

**设置粘滞位**:
```bash
chmod +t /目录名
```

**粘滞位效果**:
设置粘滞位后，目录中的文件只能被以下用户删除：
1. 超级管理员（root）
2. 目录所有者
3. 文件所有者

**示例**:
```bash
# 设置前
chmod 777 /home/
touch /home/root.txt
su - user
rm /home/root.txt        # 可以删除

# 设置粘滞位
chmod +t /home/
ls -ld /home/
# drwxrwxrwt  (最后的t表示粘滞位)

su - user
rm /home/root.txt        # 无法删除
```

---

### file命令 - 识别文件类型

**语法**:
```bash
file [选项] 文件或目录
```

**常用选项**:
- `-c`: 详细显示执行过程
- `-z`: 解读压缩文件内容

---

### sudo - 权限分配

#### 配置sudo

**编辑配置文件**:
```bash
chmod 740 /etc/sudoers
vi /etc/sudoers
```

**格式**:
```
用户名 登录主机=(执行命令的用户) 命令
```

**示例**:
```
user1 ALL=(root) /usr/sbin/useradd
```

#### 使用sudo

**语法**:
```bash
sudo -u 用户名 命令
```

**示例**:
```bash
sudo -u root /usr/sbin/useradd u2
sudo systemctl restart nginx
```

---

## 权限总结

### 关键要点

1. **目录可执行权限**: 决定能否进入目录，比读权限更基础
   - 无-x权限: 无法cd进入，即使有-r权限
   - 有-x但无-r: 可以cd进入，但无法ls查看

2. **目录写权限**: 可以删除目录中的文件，无论是否有文件的写权限

3. **粘滞位**: 解决目录写权限带来的安全问题

4. **权限检查顺序**: 所有者权限 → 所属组权限 → 其他用户权限

### 最佳实践

- **重要文件**: `chmod 600` (只有所有者可读写)
- **可执行文件**: `chmod 755` (所有者可读写执行，其他人可读执行)
- **共享目录**: `chmod 770` + 粘滞位
- **Web文件**: `chmod 644` (所有者可读写，其他人只读)

---

## 附录：常用命令分类

### 安装和登录
login, shutdown, halt, reboot, install, mount, umount, chsh, exit, last

### 文件处理
file, mkdir, grep, dd, find, mv, ls, diff, cat, ln

### 系统管理
df, top, free, quota, at, lp, adduser, groupadd, kill, crontab

### 网络操作
ifconfig, ip, ping, netstat, telnet, ftp, route, rlogin, rcp, finger, mail, nslookup

### 系统安全
passwd, su, umask, chgrp, chmod, chown, chattr, sudo, ps, who

### 其他
tar, unzip, gunzip, unarj, mtools, man, unendcode, uudecode

