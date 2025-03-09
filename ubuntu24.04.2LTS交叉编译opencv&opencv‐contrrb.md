环境配置

操作系统: ubuntu24.04.2LTS

交叉编译工具链: gcc-linaro-14.0.0-2023.06-x86_64_aarch64-linux-gnu

opencv: opencv_4.5.2, opencv_contrib_4.5.2

参考文档:

https://blog.csdn.net/zhiyuan2021/article/details/127197036?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522eba042841657114223b524e6fcb725ef%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=eba042841657114223b524e6fcb725ef&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-2-127197036-null-null.142^v102^pc_search_result_base7&utm_term=%E4%BA%A4%E5%8F%89%E7%BC%96%E8%AF%91opencv&spm=1018.2226.3001.4187

https://blog.csdn.net/u010571709/article/details/122103591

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

执行
```
cmake_gui ..
```

点击configure
出现编译选项
选择如下

点击next
再弹出窗口中如下设置

点击finish

打勾Advanced，点击`+Add Entry`
添加`ZLIB_INCLUDE_DIR`, 类型选择`PATH`, 
内容是opencv源码下的zlib文件夹`/home/mao/下载/opencv-4.5.2/3rdparty/zlib`

`Search`栏搜索`WITH_1394`并取消打勾

`Search`栏搜索`gst`,并取消`WITH_GSTREAMER``WITH_GSTREAMER_0_10`

`Search`栏搜索`gtk`,并取消`WITH_GTK``WITH_GTK_2_x`

解决
报错:undefined reference to `png_do_expand_palette_rgb8_neon‘

`Search`栏搜索`png`,打勾选上`BUILD_PNG``WITH_PNG` 并且
打开opencv源码目录，编辑文件 vim 3rdparty/libpng/pngpriv.h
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

`Search`栏搜索`INSTALL_PRIFIX`, 修改为你的安装路径

`Search`栏搜索`MODUL`， 添加opencv_contrib的模型，自行决定,我的是face


再次点击`configure`, 直到没有红框为止, 点击`Genarate`

关闭cmake_gui

## 3.开始编译
在`arm64_build`执行 make -j4

## 4.开始安装

执行make install

# 结束

你醒了^_^你已经变成ARM了^_^
![be3655a4-a02e-4038-a1bf-897bc9afb1c8](https://github.com/user-attachments/assets/cfed78e6-aab9-45d6-a331-d8e6bf198e0a)

