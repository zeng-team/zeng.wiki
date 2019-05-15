
在ubuntu上安装Git：
>sudo apt install git

在window上安装git：

>1.可以从Git官网直接[下载安装程序](https://git-scm.com/downloads)。
<br>2.安装完成后，在开始菜单里找到“Git”->“Git Bash”，蹦出一个类似命令行窗口的东西，就说明Git安装成功。
<br>3.安装完成后，还需要最后一步设置，在命令行输入：
```
$ git config --global user.name "Your Name"
$ git config --global user.email "email@example.com"
```
git config命令的--global参数，用了这个参数，表示你这台机器上所有的Git仓库都会使用这个配置。


生成ssh密钥
```
  ssh-keygen -t rsa -C "your_email@example.com"
```