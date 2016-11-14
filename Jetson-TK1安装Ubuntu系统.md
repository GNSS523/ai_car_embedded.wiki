1、该链接是NVIDIA官方提供的安装指南：http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_QuickStartGuide.pdf#nameddest=

Introduction

1）、系统安装可以参考以下博客：http://blog.csdn.net/pyen/article/details/27563819 和http://www.cnblogs.com/frombeijingwithlove/p/4421690.html 以及 http://m.blog.csdn.net/article/details?id=49805573
2、我的具体安装过程（待续...）





***
## 1. Objective （目标）

**目的：**安装NK1
安装Linux ubuntu在 Jetson TK1上面

**关键词：**_NK1_ , _Tegra_

**NK1**

> Jetson TK1是NVIDIA基于Tegra K1开发的一块低成本开发板，板载一块Tegra K1 32-bit（Logan）芯片，开发板上还有一个HDMI输出，一个以太网口，一个USB 3.0，一个micro USB口，SATA，mini PCIe，SD卡插槽，调试口有串口DB9和JTAG，以及众多的IO接口引出。可以说是麻雀虽小，五脏俱全。

**Tegra**

> xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

## 2. Procedure （步骤）

**下载并烧写L4T系统**

目前发布的最新版本是19.2，本步骤所有操作在Linux机器上完成。

`sudo tar --numeric-owner -jxpf Tegra124_Linux_R19.2.0_armhf.tbz2`

**安装CUDA**

`cd Linux_for_Tegra/rootfs`
`sudo tar --numeric-owner -jxpf ../../Tegra_Linux_Sample-Root-Filesystem_R19.2.0_armhf.tbz2`

## 3. 问题 (知识点)

* CUDA无法安装
描述： 

`xxxxxxxxxxx`

解决方案：

`xxxxxxxxxxxxx`

参考：   [CUDA: nvcc without CUDA toolkit](http://stackoverflow.com/questions/19973177/cuda-nvcc-without-cuda-toolkit)

* 安装Tegra报错

解决方案：xxxxxxxxxxxxx

## 4. Reference 参考
[NVIDIA官方提供的安装指南](http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_QuickStartGuide.pdf#nameddest=)
[博客1](http://blog.csdn.net/pyen/article/details/27563819)
[博客2](http://www.cnblogs.com/frombeijingwithlove/p/4421690.html)
[博客3](http://m.blog.csdn.net/article/details?id=49805573)