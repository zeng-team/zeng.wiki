
一，远程链接ubuntu
确保在服务器上安装好了openssh-server程序，在本地主机上安装好了openssh-client程序。
```
sudo apt install openssh-client #本地主机运行此条，实际上通常是默认安装client端程序的
sudo apt install openssh-server #服务器运行此条命令安装
```
二，启动ssh服务<br>
一般服务器上安装ssh完成后，会自动启动ssh服务，并且默认随系统启动，如果没有，请手动启动：
```
sudo /etc/init.d/ssh start #服务器启动ssh-server服务，
```
其他命令：
```
sudo /etc/init.d/ssh stop #server停止ssh服务
sudo /etc/init.d/ssh restart #server重启ssh服务
```
三，查询ip地址
```
ifconfig #查询ip地址，在返回信息中找到自己的ip地址
```
四，在本地主机端ssh远程登录
```
ssh 远程主机名称@远程主机ip地址 
#或
ssh -l 远程主机名称 远程主机ip地址
```
远程没有开启端口
```
ssh -p 端口号 远程主机名称@远程主机ip地址 
#或
ssh -l 远程主机名称 -p 端口号 远程主机ip地址
```

进阶：利用公钥省去口令输入<br>
每次登录远程主机都需要输入密码是很不便捷的，如果要加速这一步骤，可以利用密钥对进行连接，主要思路是：生成一对公钥私钥，私钥在local主机上，公钥在远程服务器上，每次建立ssh连接自动检查密钥对是否匹配。
1. 生成密钥对, 执行以后会在$HOME目录下生成一个.ssh文件夹,其中包含私钥文件id_rsa和公钥文件id_rsa.pub。
```
ssh-keygen -t rsa #-t表示选择类型,类型为rsa
```
2. 复制公钥至远程
```
# 登录远程服务器
ssh yucicheung@10.170.11.147 

# 在服务器上创建.ssh文件夹,如果已经存在就跳过此步
mkdir .ssh 

# 为了保证.ssh文件夹的安全，应取消其他用户对文件夹的所有权限
chmod 700 .ssh

# 退出登录
exit

# 本地主机的公钥复制到远程服务器,作为已认证密钥
scp /home/用户名/.ssh/id_rsa.pub 远程主机名@ip地址:/home/用户名/.ssh/authorized_keys
```

---