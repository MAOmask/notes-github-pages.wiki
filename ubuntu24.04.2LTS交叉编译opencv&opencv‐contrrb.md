环境配置

操作系统: ubuntu24.04.2LTS

交叉编译工具链: gcc-linaro-14.0.0-2023.06-x86_64_aarch64-linux-gnu

opencv: opencv_4.10.0, opencv-contrib_4.10.0

libpng: libpng1.6.47

***

# 一、下载相关工具

## 下载opencv源码
[点击下载opencv4.10.0源码](https://github.com/opencv/opencv/archive/refs/tags/4.10.0.tar.gz)

源网址: https://github.com/opencv/opencv/releases

选择.tar.gz的（linux都选这个）

![ebb0410a-3744-4bd9-beb9-c45d438d7d81](https://github.com/user-attachments/assets/93563d8b-0bf3-464f-9eeb-18410706e2db)

[点击下载opencv_contrib_4.10.0](https://github.com/opencv/opencv_contrib/archive/refs/tags/4.10.0.tar.gz)

源网址：https://github.com/opencv/opencv_contrib/releases/tag/4.10.0

![07f6944f-4af1-4f48-96ad-efb945f904c5](https://github.com/user-attachments/assets/219ac61d-f79e-4795-bcdd-614e50b78a21)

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

## 下载libpng源码 (可选) 我缺少这个

[点击下载libpng_1.6.47](https://jaist.dl.sourceforge.net/project/libpng/libpng16/1.6.47/libpng-1.6.47.tar.gz)

源网址: https://jaist.dl.sourceforge.net/project/libpng/libpng16/1.6.47/

![342abe98-442e-49db-97e2-58de92ef8c61](https://github.com/user-attachments/assets/8e8b6209-2033-4dc7-8fd5-5dfca729800a)

# 二、编译

# 1.交叉编译libpng(可选)
解压后进入libpng源码目录
![8b42f005-a5c4-4ff7-8753-3e34a27098fa](https://github.com/user-attachments/assets/5d918192-ea16-43f2-921e-f86396b424b0)

创建build目录用于存放编译文件
```mkdir build && cd build```

使用cmake编译
```cmake-gui ..```

![9f60fe7b-8cb2-4446-b960-d51b0704b789](https://github.com/user-attachments/assets/ee93eb67-cea6-452c-a50d-fcd5acd86717)

点击configure
![75e8d258-79cd-4f4c-be41-748219e7ab15](https://github.com/user-attachments/assets/ab72b656-9c69-43fd-a915-cb80d36092bf)

选择交叉编译模式
![48e2fdf4-9547-416e-9e66-14235743fb15](https://github.com/user-attachments/assets/c08aafd5-4904-499a-a62b-f2c507b3c85b)

operating System写Linux
C和C++分别选择刚刚解压的交叉编译器的`aarch64-linux-gnu-gcc``aarch64-linux-gnu-g++`文件
Target Root选择交叉编译器的bin目录
![f7b1d933-06db-409f-a3e5-217e0c39a5ff](https://github.com/user-attachments/assets/c2c31a6b-2645-4e86-b5fc-f97fcad17354)

