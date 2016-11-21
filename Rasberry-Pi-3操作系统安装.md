1、系统安装
1.1、下载Ubuntu-mate镜像：https://ubuntu-mate.org/raspberry-pi/
     下载SDFormatterv4：https://www.sdcard.org/downloads/formatter_4/
     下载Win32DiskImager：https://sourceforge.net/projects/win32diskimager/
1.2、准备一张大于8GB的TF卡，使用SDFormatterv4格式化TF
1.3、用Win32DiskImager将ubuntu-mate镜像（ubuntu-mate-16.04-desktop-armhf-raspberry-pi.img）写入TF中****************************************
2、系统配置
 2.1、修改文件系统大小
      输入sudo fdisk /dev/mmcblk0
      输入d 回车
      输入2 回车
      输入n 回车
      输入p 回车
      输入2 回车
      输入 回车 回车 w 回车
      然后重启系统后输入sudo resize2fs /dev/mmcblk0p2再重启系统
________________
 2.2、设置网络文件共享
     2.2.1、安装Samba
            sudo apt-get install samba
            sudo apt-get install smbclient
     2.2.2、配置Samba
            sudo nano /etc/samba/smb.conf
            在文件尾添加：
            [share]
            comment=this is Linux share directory
            path=/home/
            public=yes
            writable=yes
            保存Ctrl+o退出Ctrl+x
**********________________**********
 2.3、安装输入法
     2.3.1、安装ibus
            sudo apt-get install ibus
            sudo apt-get install ibus-pinyin
    2.3.2、设置ibus输入法：系统设置->语言支持->键盘输入方式系统 改为 IBus