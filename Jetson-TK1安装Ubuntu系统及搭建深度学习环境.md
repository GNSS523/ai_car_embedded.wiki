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

6)注意：在我安装系统的过程中没有出现问题。




**2.安装CUDA**

**工具：**一块jetson tk1开发板，一根HDMI转VGA线缆一根。

进行安装cuda之前，要确定已经安装好了Ubuntu系统，不论你使用的是那种方法安装。

1)下载[cuda-repo-l4t-r21.2-6-5-prod_6.5-34_armhf.deb](http://developer.download.nvidia.com/compute/cuda/6_5/rel/installers/cuda-repo-l4t-r21.2-6-5-prod_6.5-34_armhf.deb)

2)cd 进入存放cuda数据包的文件夹，并解压，在终端使用指令：
`sudo dpkg -i cuda-repo-l4t-r21.2-6-5-prod_6.5-34_armhf.deb`

3)执行更新：`sudo apt-get install update`

4)安装cuda-toolkit-6-5：`sudo apt-get install cuda-toolkit-6-5`这会下载超过1G的数据，所以要保证开发板的存储足够。

5)配置环境变量:在终端中执行命令: `gedit ~/.bashrc`打开文件，在文件尾部添加如下
`# Add CUDA bin & library paths:`
`export PATH=/usr/local/cuda/bin:$PATH`
`exportLD_LIBRARY_PATH=/usr/local/cuda/lib:$LD_LIBRARY_PATH`保存文件退出。

6)在终端执行命令：`source ~/.bashrc`

7)验证CUDA是否安装成功：`nvcc -V`(注意：V是大写)

**3.安装cuDNN v2**

1)下载[cuDNN v2 Library for L4T (ARM) 21.1](https://developer.nvidia.com/rdp/assets/cudnn-65-l4t-v2-asset)。

2)把下载好的cuDNN v2 Library for L4T (ARM) 21.1放到jetson tk1中，cd 进入存放文件的文件夹。

3)在终端输入`tar zxvf cudnn-6.5-linux-ARM-v2.tgz`解压cuDNN v2 Library for L4T (ARM) 21.1。

4)ls看到cudnn-6.5-linux-ARM-v2 然后输入`cd cudnn-6.5-linux-ARM-v2`进入该文件夹。

5)输入`cp cudnn.h /usr/local/cuda-6.5/include/`把cudnn.h拷贝到include中。

6)输入指令`cp libcudnn* /usr/local/cuda-6.5/lib/`把libcudnn*拷贝到lib中。

**4.安装opencv**

注:因为opencv需要一来cuda的一些库,所以在确定要安装opencv之前系统要安装好CUDA Toolkit.

1)安装opencv之前要首先安装[OpenCV4Tegra](http://pan.baidu.com/s/1eRQ28JS),`密码：berc`,安装opencv所依赖的一些库,在终端中输入指令:`sudo apt-add-repository universe` 

`sudo apt-get update`,安装OpenCV4Tegra,输入:`sudo dpkg -i libopencv4tegra-repo_2.4.13_armhf_l4t-r21.deb`(根据版本不

同适当修改) `sudo apt-get update` `sudo apt-get install libopencv4tegra libopencv4tegra-dev` ,如果系统的版本Under

L4T 19.x.安装opencv4Tegra只需要两条指令：`sudo dpkg -i libopencv4tegra_2.4.10.1_armhf.deb`，`sudo dpkg -i libopencv4tegra-dev_2.4.10.1_armhf.deb`

2)接下我们安装一些支持库:

`sudo apt-get -y install build-essential make cmake cmake-curses-gui g++`

`sudo apt-get -y install libavformat-dev libavutil-dev libswscale-dev`

`sudo apt-get -y install libv4l-dev`

`sudo apt-get -y install libeigen3-dev`

`sudo apt-get -y install libglew1.6-dev`

`sudo apt-get -y install libgtk2.0-dev`

3)下载[opencv-2.4.9.zip](http://pan.baidu.com/s/1eSqlhku),`密码：ufvs`,cd 进去存放opencv-2.4.9.zip的文件夹,解压压缩包`sudo unzip opencv-2.4.9.zip`,移动解压包

`mv opencv-2.4.9 ~`.

4)Configure OpenCV using CMake:

`cd ~/opencv-2.4.9`

`mkdir build`

`cd build`

`cmake -DWITH_CUDA=ON -DCUDA_ARCH_BIN="3.2" -DCUDA_ARCH_PTX="" -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF ..`

5)编译opencv:`sudo make -j4 install`

6)cd 进入/usr/local/lib:

`echo "# Use OpenCV and other custom-built libraries." >> ~/.bashrc`

`echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib/" >> ~/.bashrc`

`source ~/.bashrc`

**5.安装caffe**

1)安装相关的支持库:

`sudo apt-get install git`

`sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev protobuf-compiler`

`sudo apt-get install --no-install-recommends libboost-all-dev`

`sudo apt-get install libatlas-base-dev`

`sudo apt-get install python-dev`

`sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev`

2)下载caffe源码

`git clone http://github.com/bvlc/caffe.git`

`cd caffe`

`mv Makefile.config.example Makefile.config`

3)编译caffe

`make -j 8 all`等待编译成功(在编译的时候会出现错误,解决见下面).

##问题 

**1. CUDA无法安装**

`问题描述:在我安装上述的步骤1给jetson tk1 安装Ubuntu系统后，按照步骤2继续安装cuda，当执行sudo apt-get install update后终端会提示大量的来自Ubuntu官网的数据包下载失败，以至于最后安装失败`

解决方案：

`解决方案的描述：经过多次的重复验证，出现问题的原因主要来自两个方面:第一，安装的系统有问题，建议重新安装，因为在安装系统解压文件是很有可能出现问题。第二，当执行sudo apt-get update 指令时，由于网络原因产生无法与Ubuntu服务器连接，这是可以重复多次使用该指令，或者等到网络状况好的情况再安装。在安装opencv时也会遇到这个情况。`

**2. 安装caffe遇到的问题**

`在输入make -j 8 all 后会进入编译状态,但是当编译到85%的时候会报错,这里不记得完整的报错提示了,大致是安装的g++的版本与当前caffe库不能匹配,并且编译caffe的进程会中断,我尝试了很多次编译,并且每次都是进程达到85%时报错,之后认为可能时在更新相关库的时候因为丢包问题而产生的,所以更新多次相关包还是报错.`

解决方案:

`看到了caffe的作者的一片关于jetson平台安装caffe的文章(后面找到这篇文章会贴上来),说当前版本caffe不支持4.8版本g++,应该把自己系统的4.8版的更换成g++-4.7,在tk1的系统根目录下搜g++,找到g++-4.8,查看其属性找到它所在的文件夹,在终端cd 进入存放g++-4.8的文件夹,输入指令sudo apt-get install g++-4.7,安装4.7版,再重新编译就OK了.`



## Reference 参考
* [NVIDIA官方提供的安装指南](http://developer.download.nvidia.com/embedded/jetson/TK1/docs/2_GetStart/Jeston_TK1_QuickStartGuide.pdf#nameddest=)

* [Ubuntu安装参考1](http://blog.csdn.net/pyen/article/details/27563819)

* [Ubuntu安装参考2](http://www.cnblogs.com/frombeijingwithlove/p/4421690.html)

* [Ubuntu安装参考3](http://m.blog.csdn.net/article/details?id=49805573)

* [cuda和opencv安装参考](http://blog.csdn.net/hysteric314/article/details/49819409)

* [cuda,opencv,cudnn,tensorflow参考](https://github.com/Lisandro79/JetsonCaffe/wiki/Install-Tensorflow-on-TK1)

* [安装opencv的参考教程](http://elinux.org/Jetson/Installing_OpenCV)


_完成人：司凤洋_

_更新时间：2016年11月28日_