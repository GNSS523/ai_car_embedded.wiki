1、该链接是NVIDIA官方提供的安装指南：http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_QuickStartGuide.pdf#nameddest=

Introduction

1）、系统安装可以参考以下博客：http://blog.csdn.net/pyen/article/details/27563819 和http://www.cnblogs.com/frombeijingwithlove/p/4421690.html 以及 http://m.blog.csdn.net/article/details?id=49805573





***
## Objective （目标）

**目的：**安装NK1
安装Linux ubuntu在 Jetson TK1上面

**关键词：**_NK1_ , _Tegra_

**NK1**

> Jetson TK1是NVIDIA基于Tegra K1开发的一块低成本开发板，板载一块Tegra K1 32-bit（Logan）芯片，开发板上还有一个HDMI输出，一个以太网口，一个USB 3.0，一个micro USB口，SATA，mini PCIe，SD卡插槽，调试口有串口DB9和JTAG，以及众多的IO接口引出。可以说是麻雀虽小，五脏俱全。

**Tegra**

> xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

## Procedure （步骤）

**1.下载并烧写L4T系统**

目前发布的最新版本是21.3.0

**所需工具：**jetson tk1 开发板一块， 电源线， USB数据线， 一台装有ubuntu系统的电脑。

1）从官网装下载[驱动包Tegra124_Linux_R19.2.0_armhf.tbz2](http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra124_Linux_R21.3.0_armhf.tbz2)以及[根文件系统包Tegra_Linux_Sample-Root-Filesystem_R19.2.0_armhf.tbz2](http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2)，将上面下载的两个文件包放到一个文件夹中，并且拷贝到准备好的电脑中。

2）首先解压Tegra124_Linux_R19.2.0_armhf.tbz2，要在终端进入存放该包的文件夹，使用指令：`sudo tar --numeric-owner -jxpf Tegra124_Linux_R19.2.0_armhf.tbz2`

3)解压完成后会出现名字为linux_for_tegrae的文件夹，`cd linux_for_tegrae`进入该文件夹，`ls`查看到rootfs文件夹，进入该文件夹，然后把Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2这个包解压缩在这里面，方法是这个文件夹里运行代码：
`sudo tar --numeric-owner -jxpf ../../Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2`然后输入`cd ..`返回上一级文件夹。

4)在这个文件夹里执行下列代码，会执行安装脚本，生成真正的system image。`sudo ./apply_binaries.sh`

5)开始刷机，在tk1开发板上有三个物理按钮，可以看到force recoverry按钮，板子上面标有该字样，紧邻的是reset键，最里边的是softpower键，然后按住最右边的force recoverry键别松手，再按一下reset键，板子就重启进入了recovery mode，然后在ubuntu主机上输入：
`sudo ./flash.sh -S 8GiB jetson-tk1 mmcblk0p1`，然后会弹出一个设备，这个就是tk1了，接着就是等待，直到出现successfully，系统安装成功。

6)注意：在我安装系统的过程中没有出现问题，如果你安装出现问题，可以参考上述提供的三个博客。



**2.安装CUDA**

`cd Linux_for_Tegra/rootfs`
`sudo tar --numeric-owner -jxpf ../../Tegra_Linux_Sample-Root-Filesystem_R19.2.0_armhf.tbz2`

##问题 

**CUDA无法安装**

`问题描述  xxxxxxxxxxx`

解决方案：

`解决方案的描述  xxxxxxxxxxxxx`

参考：   [CUDA: nvcc without CUDA toolkit](http://stackoverflow.com/questions/19973177/cuda-nvcc-without-cuda-toolkit)


## Reference 参考
[NVIDIA官方提供的安装指南](http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_QuickStartGuide.pdf#nameddest=)
[博客1](http://blog.csdn.net/pyen/article/details/27563819)
[博客2](http://www.cnblogs.com/frombeijingwithlove/p/4421690.html)
[博客3](http://m.blog.csdn.net/article/details?id=49805573)


_完成人：xxx_
_更新时间：xxx_