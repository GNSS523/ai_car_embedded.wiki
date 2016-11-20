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

1）从官网装下载[驱动包Tegra124_Linux_R21.3.0_armhf.tbz2](http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra124_Linux_R21.3.0_armhf.tbz2)以及[根文件系统包Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2](http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2)，将上面下载的两个文件包放到一个文件夹中，并且拷贝到准备好的电脑中。

2）首先解压Tegra124_Linux_R21.3.0_armhf.tbz2，要在终端进入存放该包的文件夹，使用指令：`sudo tar --numeric-owner -jxpf Tegra124_Linux_R21.3.0_armhf.tbz2`

3)解压完成后会出现名字为linux_for_tegrae的文件夹，`cd linux_for_tegrae`进入该文件夹，`ls`查看到rootfs文件夹，`cd rootfs`进入该文件夹，然后把Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2这个包解压缩在rootfs文件夹中，方法是运行代码：
`sudo tar --numeric-owner -jxpf ../../Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2`然后输入`cd ..`返回上一级文件夹。

4)在这个文件夹里执行下列代码，会执行安装脚本，生成真正的system image。`sudo ./apply_binaries.sh`

5)开始刷机，在tk1开发板上有三个物理按钮，可以看到force recoverry按钮，板子上面标有该字样，紧邻的是reset键，最里边的是softpower键，然后按住force recoverry键别松手，再按一下reset键，指示灯会闪一下，板子就进入了recovery mode，然后在ubuntu主机上输入：
`sudo ./flash.sh -S 8GiB jetson-tk1 mmcblk0p1`，然后会弹出一个设备，这个就是tk1了，接着就是等待，直到出现successfully，系统安装成功。

6)注意：在我安装系统的过程中没有出现问题，如果你安装出现问题，可以参考上述提供的三个博客。但是可能是安装的源文件有问题，这里就导致后面安装cuda时，在终端下载数据包会一直丢包，所以现在推荐使用官方APP**Jetpack**来安装系统，这个方法后面会介绍。




**2.安装CUDA**

**工具：**一块jetson tk1开发板，一根HDMI转VGA线缆一根。

进行安装cuda之前，要确定已经安装好了Ubuntu系统，不论你使用的是那种方法安装。

1)下载[cuda-repo-l4t-r21.2-6-5-prod_6.5-34_armhf.deb](http://developer.download.nvidia.com/compute/cuda/6_5/rel/installers/cuda-repo-l4t-r21.2-6-5-prod_6.5-34_armhf.deb)

2)cd 进入存放cuda数据包的文件夹，并解压，在终端使用指令：
`sudo dpkg -i cuda-repo-l4t-r21.2-6-5-prod_6.5-34_armhf.deb`

3)执行更新：`sudo apt-get install update`

4)安装cuda-toolkit-6-5：`sudo apt-get install cuda-toolkit-6-5`这会下载超过1G的数据，所以要保证开发板的存储足够。

5)配置环境变量:在终端中执行命令: `gredit ~/.bashrc`打开文件，在文件尾部添加如下
`# Add CUDA bin & library paths:`
`export PATH=/usr/local/cuda/bin:$PATH`
`exportLD_LIBRARY_PATH=/usr/local/cuda/lib:$LD_LIBRARY_PATH`保存文件退出。

6)在终端执行命令：`source ~/.bashrc`

7)验证CUDA是否安装成功：`nvcc -V`(注意：V是大写)




##问题 

**CUDA无法安装**

`问题描述:在我安装上述的步骤1给jetson tk1 安装Ubuntu系统后，按照步骤2继续安装cuda，当执行sudo apt-get install update后终端会提示大量的数据包下载失败，以至于最后安装失败`

解决方案：

`解决方案的描述：利用jetpack安装系统，再安装步骤2安装cuda，就不存在上述问题，可能是步骤1下载的源文件出现问题了。`


## Reference 参考
[NVIDIA官方提供的安装指南](http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_QuickStartGuide.pdf#nameddest=)
[博客1](http://blog.csdn.net/pyen/article/details/27563819)
[博客2](http://www.cnblogs.com/frombeijingwithlove/p/4421690.html)
[博客3](http://m.blog.csdn.net/article/details?id=49805573)


_完成人：xxx_
_更新时间：xxx_