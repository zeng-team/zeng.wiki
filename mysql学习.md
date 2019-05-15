ubuntu下安装mysql

1. sudo apt-get install mysql-server
>会有说设置数据库密码
2. sudo apt-get install mysql-client
3. sudo apt-get install libmysqlclient-dev


如下命令来检查是否安装成功：
```
sudo netstat -tap | grep mysql
```
通过上述命令检查之后，如果看到有mysql 的socket处于 listen 状态则表示安装成功。

登录数据库

```
mysql -u root -p
```