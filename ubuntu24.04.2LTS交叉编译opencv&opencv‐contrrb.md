    环境配置

    操作系统: ubuntu24.04.2LTS

    交叉编译工具链: gcc-linaro-14.0.0-2023.06-x86_64_aarch64-linux-gnu

    opencv: opencv_4.5.2, opencv_contrib_4.5.2

***

    参考文档:

    https://blog.csdn.net/zhiyuan2021/article/details/127197036?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522eba042841657114223b524e6fcb725ef%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=eba042841657114223b524e6fcb725ef&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-2-127197036-null-null.142^v102^pc_search_result_base7&utm_term=%E4%BA%A4%E5%8F%89%E7%BC%96%E8%AF%91opencv&spm=1018.2226.3001.4187

    https://blog.csdn.net/u010571709/article/details/122103591
***
贴一个已经编译好的:

    链接: https://pan.baidu.com/s/1DKwbfoUaelWNC8N8NsKbVg?pwd=jsp8 提取码: jsp8 
--来自百度网盘超级会员v6的分享

***

# 一、下载相关工具

## 下载opencv源码
[点击下载opencv4.5.2源码](https://github.com/opencv/opencv/archive/refs/tags/4.5.2.tar.gz)

源网址: https://github.com/opencv/opencv/releases

选择.tar.gz的（linux都选这个）

![e7e1488c-a089-4a5e-911e-cdaf40528a41](https://github.com/user-attachments/assets/f33888ba-5a82-418b-bf54-008d9cea760a)

[点击下载opencv_contrib_4.5.2](https://github.com/opencv/opencv_contrib/archive/refs/tags/4.5.2.tar.gz)

源网址：https://github.com/opencv/opencv_contrib/tags

![b838de18-fd72-4a97-bf50-b3f1c581266f](https://github.com/user-attachments/assets/2a314c31-1065-4448-9d53-4b999a487927)


## 下载交叉编译工具
[点击下载交叉编译工具链](https://snapshots.linaro.org/gnu-toolchain/14.0-2023.06-1/aarch64-linux-gnu/)

源地址：https://snapshots.linaro.org/gnu-toolchain/14.0-2023.06-1/aarch64-linux-gnu/

选择[gcc-linaro-14.0.0-2023.06-x86_64_aarch64-linux-gnu.tar.xz]
![9014d60b-e3a1-461d-9e50-33c641e145cb](https://github.com/user-attachments/assets/a6e75188-ca72-45e3-a830-805b787b5b9d)

下载后解压到你记得的目录，然后添加到环境变量

解压命令格式
```
tar -xzvf 文件.tar.gz -C /目标/路径
```
编辑环境变量
```
sudo vim ~/.bashrc
```
在最后一行添加
```
export PATH="/xxx/gcc-linaro-11.2.1-2022.02-x86_64_aarch64-linux-gnu/bin:$PATH"
```

# 二、编译

## 1.创建编译目录和安装目录
我的opencv存放路径为`/home/mao/下载/opencv-4.5.2`, 根据你自己的路径作修改
传送到opencv-4.5.2源码目录
```
cd /home/mao/下载/opencv-4.5.2
```
创建目录并转移到build目录
```
mkdir arm64_build opencv452arm64 && cd arm64_build
```

## 2.配置编译选项

在当前目录下执行
```
cmake_gui ..
```

![7e53fb58-fc55-46c9-adb4-330b79682c6e](https://github.com/user-attachments/assets/d79a5808-fff8-4d52-aeef-be14686e2ba6)

点击configure
出现编译选项
选择如下

![499928d8-3b83-4ed9-939f-cf878d12fdd2](https://github.com/user-attachments/assets/d22ef2db-2d76-4c62-a343-92321ddd4b8c)


点击next
再弹出窗口中如下设置

![a85ba907-7141-4631-af49-255ad3682cc4](https://github.com/user-attachments/assets/ba0ad79f-2061-44f1-8ba6-edf0b797d08d)

C/C++：选择交叉编译器内gcc/g++文件, 我的是在`/home/mao/gcc-linaro-1400-202306-x86_64_aarch64-linux-gnu/bin`

点击finish

打勾Advanced，点击`+Add Entry`
添加`ZLIB_INCLUDE_DIR`, 类型选择`PATH`, 

![df639894-bbcb-4c78-8b4e-842eb9d2ff87](https://github.com/user-attachments/assets/c516d360-d075-4fa6-98af-8640a1b646b4)


内容是opencv源码下的zlib文件夹`/home/mao/下载/opencv-4.5.2/3rdparty/zlib`

![1921d735-f414-49a7-8d79-da8b3d44a79a](https://github.com/user-attachments/assets/b18577ab-1f1b-40cd-bd6a-4886b5eb74b7)


`Search`栏搜索`WITH_1394`并**取消**打勾

![ec39335c-4f20-41ab-9748-28f665747b48](https://github.com/user-attachments/assets/4f29153b-4279-4b62-819f-f4eb031d6207)


`Search`栏搜索`gst`,并**取消**`WITH_GSTREAMER``WITH_GSTREAMER_0_10`

![e8cf3084-89ec-4f78-b19a-3a2eb7ad4ce7](https://github.com/user-attachments/assets/96272b64-b69b-47d8-b898-d14f9c692de1)


`Search`栏搜索`gtk`,并**取消**`WITH_GTK``WITH_GTK_2_x`

![7ac82ddb-3c8f-4d67-b72e-c12fefeeb850](https://github.com/user-attachments/assets/f85b21ed-0b36-4218-9785-edef59f049f1)


解决
报错:undefined reference to `png_do_expand_palette_rgb8_neon‘

`Search`栏搜索`png`,打勾**选上**`BUILD_PNG``WITH_PNG` 

![5845ab64-b9ea-4bf8-b593-82fb6ce071af](https://github.com/user-attachments/assets/19d33adc-bf00-4c61-a7bf-e52412132623)

并且
$\color{red}{打开opencv源码目录，编辑文件 vim 3rdparty/libpng/pngpriv.h}$

在对应行注释`#  if (defined(__ARM_NEON__) || defined(__ARM_NEON)) && \`

并添加`# if defined(PNG_ARM_NEON) && (defined(__ARM_NEON__) || defined(__ARM_NEON)) && \`
```
 130 /* #  if (defined(__ARM_NEON__) || defined(__ARM_NEON)) && \ */
 131 # if defined(PNG_ARM_NEON) && (defined(__ARM_NEON__) || defined(__ARM_NEON)) && \
 132    defined(PNG_ALIGNED_MEMORY_SUPPORTED)
 133 #     define PNG_ARM_NEON_OPT 2
 134 #  else
 135 #     define PNG_ARM_NEON_OPT 0
 136 #  endif
 137 #endif
```

`Search`栏搜索`INSTALL_PREFIX`, 修改为你的安装路径

![f5d62406-6d21-490a-a9d8-020d89dd1465](https://github.com/user-attachments/assets/52095e30-eb32-4845-b593-d9e42bda02d2)


`Search`栏搜索`MODUL`， 添加opencv_contrib的模型，自行决定,我的是face

![b1ed9afb-4718-41ca-9673-62753739c5f0](https://github.com/user-attachments/assets/5b475e7e-26b8-40aa-a454-5d8438005db6)


![efcb9ecc-2d70-4db0-9b13-7be8f16611b6](https://github.com/user-attachments/assets/3adff9bc-c490-4045-acf2-47ce276fe5a3)


再次点击`configure`, 直到没有红框为止, 点击`Genarate`

关闭cmake_gui

## 3.开始编译
在`arm64_build`执行 make -j4

## 4.开始安装

执行make install

# 结束

你醒了^\_^你已经变成ARM了^_^

![be3655a4-a02e-4038-a1bf-897bc9afb1c8](https://github.com/user-attachments/assets/cfed78e6-aab9-45d6-a331-d8e6bf198e0a)

