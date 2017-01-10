**安装搭配：cuda-7.5+cudnn5.0+tensorflow-0.7.0**

***

**问题描述：** 可以正常导入tensorflow，但是无法正常进行GPU运算。

![问题描述图片1](https://github.com/GNSS523/ai_car_embedded/blob/master/picture1.jpg)，

![问题描述图片2](https://github.com/GNSS523/ai_car_embedded/blob/master/picture2.jpg)，

![问题描述图片3](https://github.com/GNSS523/ai_car_embedded/blob/master/picture3.png)。

***

**解决方法：**更换tensorflow版本，目前尝试了多种版本tensorflow版本，也就是tensorflow-0.12.0，0.11.0，0.10.0，0.7.0，0.5.0，但是tensorflow-0.12.0，0.11.0需要cuda-8.0，tensorflow-0.5.0需要cuda-7.0，而tensorflow-0.7.0能与当前搭配cuda-7.5+cudnn5.0安装不出错，但是无法进行GPU运算，只有tensorflow-0.10.0，与当前安装搭配cuda-7.5+cudnn5.0合适，且能进行GPU运算。

**注：官方推荐安装搭配cuda-8.0+cudnn-5.1+tensorflow-0.12.0，但是目前的电脑配置（gtx980）无法安装cuda-8.0**


