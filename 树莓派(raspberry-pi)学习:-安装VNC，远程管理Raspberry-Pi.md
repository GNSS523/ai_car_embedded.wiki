VNC 是一款优秀的远程控制软件，开源的。

在树莓派上安装VNC，就可以远程控制了。

一、首先，在树莓派上安装Tight VNC 包

sudo apt-get install tightvncserver

二、启动VNC服务器，命令如下

vncserver :1

当提示输入密码时，创建一个密码 (这个密码是远程用户访问时用的）

三、在远程计算机上访问

下载 VNC Viewer，地址：http://www.tightvnc.com/download.php

下载Window版的 VNC-Viewer ，无需安装，解压即可。 比如，解压出：VNC-Viewer-5.0.3-Windows-32bit.exe

运行 VNC-Viewer

在 VNC Server栏中，输入树莓派的IP地址，后面加上 :1 字样

按 connect 连接

当提示输入密码时，输入之前定义的密码

连接OK后，出现树莓派的窗口系统了，你就可以远程控制它了。

比如：　树莓派放在厅里，连着电视机。你在书房的PC上远程操作它。

参考：

http://elinux.org/RPi_VNC_Server

http://blog.csdn.net/c80486/article/details/8545492