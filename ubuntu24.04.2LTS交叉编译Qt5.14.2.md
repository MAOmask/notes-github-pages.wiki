环境配置：

    操作系统: ubuntu24.04.2LTS

    交叉编译工具链: gcc-linaro-14.0.0-2023.06-x86_64_aarch64-linux-gnu

    Qt版本: 5.14.2
***
目的:

    交叉编译qt源码, 获取arm版的qmake
***
参考文档/视频:

    https://blog.csdn.net/jin787730090/article/details/124624798

    https://www.bilibili.com/video/BV1ha41117Wu/?spm_id_from=333.1007.top_right_bar_window_history.content.click
***
贴一个已经编译好的:
    
链接: 
    https://pan.baidu.com/s/1HnYijhHYBEtHfOvcrCrR1w?pwd=came 
提取码: 
```came``` 
***
## **$\color{red}{编译arm版的qmake一定要下载.tar.gz后缀的，否则会出现windows换行符问题!!}$**

# 一、环境准备
命令行输入:
```
sudo apt update
sudo apt install build-essential libgl1-mesa-dev gperf libclang-dev flex bison llvm -y
sudo apt install python -y
sudo apt install python-dev -y
sudo apt install python-pip -y
 
#注意，一些较新的系统可能没有这几个包，需要修改为：
sudo apt install python2 -y
sudo apt install python2-dev -y
sudo apt install python2-pip -y
或
sudo apt install python3 -y
sudo apt install python3-dev -y
sudo apt install python3-pip -y
```
# 二、下载相关工具

## 下载qt源码
[点击下载qt源码(需梯子)](https://download.qt.io/archive/qt/5.14/5.14.2/single/)

源网址: https://download.qt.io/archive/qt/5.14/5.14.2/single/

![image](https://github.com/user-attachments/assets/42d13fb9-6e0a-406c-97d3-db259d0c3e49)
选择.tar.gz的（linux都选这个）
![image](https://github.com/user-attachments/assets/660013df-1daa-4f52-869e-c1b3146f35c8)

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

# 三、配置qt源码文件
## 更改linux-arm-gcc的qmake.conf
在目录```/home/mao/cache/qt-everywhere-src-5.14.2/qtbase/mkspecs/```下

新建目录 ```cp -rf linux-arm-gnueabi-g++/ linux-arm-gnu-g++/```

编辑qmake.conf```/home/mao/cache/qt-everywhere-src-5.14.2/qtbase/mkspecs/linux-arm-gnu-g++/qmake.conf```
![c1edbee5-fb04-4aeb-b560-81a4cbb37a6a](https://github.com/user-attachments/assets/9d2758a9-f0d6-4bfd-99b8-55a85f70f75f)

### 红框内的路径改为你交叉编译器的路径以及 $\color{red}{相应文件}$

![2812d855-7290-4b7b-b76d-568aeb768a52](https://github.com/user-attachments/assets/5bdc402c-7829-4d25-9d38-270f6f3084a5)

```:wq```保存文件

## 编写脚本文件
在源码文件夹内创建**build**目录用来存储编译的文件
如```/home/mao/cache/qt-everywhere-src-5.14.2/```

```
mkdir build
```
在build目录内创建编译脚本文件
```
cd build
touch configure.sh
chmod +x configure.sh
```
编写脚本```sudo vim configure.sh```

按```i```填写以下内容
```
#! /bin/bash

../configure -v \
-prefix /home/mao/cache/qt-everywhere-src-5.14.2/build/opt/Qt/5.14.2/ \
-opensource \
-confirm-license \
-release \
-xplatform linux-arm-gnu-g++ \
-make libs \
-nomake examples \
-nomake tools \
-nomake tests \
-no-openssl \
-no-opengl \
-skip qt3d \
-skip qtandroidextras \
-skip qtcharts \
-skip qtdatavis3d \
-skip qtdoc \
-skip qtgamepad \
-skip qtlocation \
-skip qtlottie \
-skip qtmacextras \
-skip qtpurchasing \
-skip qtquick3d \
-skip qtquicktimeline \
-skip qtspeech \
-skip qtsvg \
```

```! /bin/bash```声明这是一个shell脚本

```../configure \```回到上级目录执行configure程序, "\"转义回车换行符

```-prefix```预定安装目录

```-xplatform linux-arm-gnu-g++ \``` 是刚刚编写qmake.conf的文件夹

```-skip *** \```跳过某个安装
其余的不会的放ai问

按```esc```键退出编辑模式, 输入```:wq```保存并退出

# 四、编译qt源码
## 运行脚本文件
```./configure.sh```

$\color{red}{问题1}$
我运行时出现多个这种问题
```
/home/mao/cache/qt-everywhere-src-5.14.2/qtbase/include/QtCore/../../src/corelib/global/qfloat16.h:295:7: error: ‘numeric_limits’ is not a class template
  295 | class numeric_limits<QT_PREPEND_NAMESPACE(qfloat16)> : public numeric_limits<float>
      |       ^~~~~~~~~~~~~~
```
解决办法:
到对应文件下添加头文件
```#include <limits>```

## 编译文件
  在build目录下执行`make`命令

  $\color{red}{问题2}$：在编译时如果系统内的python为python2或python3时，qt可能识别不到，如图所示。所以需要创建软连接。

![图片](https://github.com/user-attachments/assets/15701d88-109d-4a32-b630-1d004bb1e370)

  在命令行输入以下命令即可解决：

python3:
```
sudo ln -s /usr/bin/python3 /usr/bin/python
```
python2:
```
sudo ln -s /usr/bin/python2 /usr/bin/python
```
  验证:  `python --version`

![图片](https://github.com/user-attachments/assets/ec24c03a-be82-4ba8-aefe-dfa590bed18e)

  $\color{red}{问题3}$: 在编译时可能会出现语法问题如下图：

![图片](https://github.com/user-attachments/assets/fd42ec57-660b-4a5a-a6ba-5fb666a0b857)

这是由于在编译qtwebengine模块时，qt使用的是python2.7版本，但是系统使用的python3,我是直接跳过这个模块了，不知道怎么解决。

## 安装文件
在build目录下执行`make install`命令

$\color{red}{在编译和安装时可能会多次出现问题1}$

# 结束

使用qmake命令编译项目后，使用make命令可能会出现这个报错：
Parse error at "std" 

![图片](https://github.com/user-attachments/assets/8dd9aa40-9f41-4f6c-a172-60d4d9eaa237)

临时解决办法：在qmake后，删除.qmake.stash文件再执行make命令，具体原因不知道