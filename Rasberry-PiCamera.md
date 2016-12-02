#Python Picamera1.2库中文教程
链接：http://bbs.ickey.cn/community/forum.php?mod=viewthread&tid=45847

##该链接主要内容：
###1. Python 2.7+ Installation
    1.1.在Raspbian下安装
        如果你正在使用一个Raspbian发行版，安装Picamera最好的方法是使用系统包管理软件apt进行安装。这可以让picamera轻松升级到最新
        版。并且卸载也很简单。如果你想让使用raspbian系统的所有用户都使用picamera，就简单的用apt进行安装吧。
        $ sudo apt-get update
        $ sudo apt-get install python-picamera
        升级可以用以下方法：
        $ sudo apt-get update
        $ sudo apt-get upgrade
        如果想卸载，请运行：
        $ sudo apt-get remove python-picamera
    1.2.用户级别安转
    1.3.系统级别安装
    1.4.虚拟机环境安装
    1.5.开发者安装
###2.基于Python3.2+的安装
    2.1.Raspbian installation
    2.2.User installation
    2.3.系统级别安装
    2.4.虚拟环境安装
### 3.用Python控制代码驱动picamera

###4.基本用法
    4.1.捕获图像到一个文件
使用capture方法可以轻松将捕捉到的图像输出至指定文件。 
下面这个实例是捕捉一个分辨率为1024*768的图像，并将之输出到cui.jpg中：
import tim

import picamera

with picamera.PiCamera() as camera:

    camera.resolution = (1024, 768)

    camera.start_preview() #摄像头预热2秒

    time.sleep(2)

    camera.capture('cui.jpg')


    4.2.捕获到流

这个实例是通过capture()方法将捕捉的一个图像转成一个以jpeg解码的流（bytes流）:

import io

import time

import picamera

my_stream = io.BytesIO()# 创建一个流

with picamera.PiCamera() as camera:

    camera.start_preview() # 摄像头预热

    time.sleep(2)

    camera.capture(my_stream, 'jpeg')

需要注意的是，这不像输出到一个文件，该流捕捉以后会自动关闭脚本，因为在这个实例中没有对流进行其他操作

4.3.捕获图像转化PIL image图像
首先我们要捕捉一个图像流，然后通过流读取将图像的数据转换成PIL image对象。

import io

import time

import picamera

from PIL import Image

stream = io.BytesIO()# 创建一个流

with picamera.PiCamera() as camera:

    camera.start_preview()

    time.sleep(2)

    camera.capture(stream, format='jpeg')

stream.seek(0)# 将指针指向流的开始

image = Image.open(stream)

    4.4.捕获时序图像序列
    4.5.捕获到网络流
    4.6.录取视频到文件

    4.7.录取视频到一个流

    4.8.视频录取制为多个文件

    4.9.录取全分辨率视频

    4.10.录制到一个环形流

    4.11.录制到一个网络流

    4.12.控制摄像头的LED灯

###5.高级用法
    5.1.RGB格式原始图像捕获
    5.2.Rapid capture and processing
    5.3.快速捕获到网络流
    5.4.录制过程中捕捉图像
###6.摄像头硬件
    6.1.可视区域
    6.2.引挚之中的秘密
      6.2.1.静态图像端口
      6.2.2.视频端口
      6.2.3.预览端口
      6.2.4.编码Encoders

      