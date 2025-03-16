编译环境:

    操作系统: Win10;
    CMake-gui: 3.30.7;
    Qt: 5.14.2;
    Mingw: 730_64;
    SeetaFace6;

参考文档:

    https://blog.csdn.net/weixin_43777852/article/details/118733293
***

# 一、下载相关文件

## 1.CMake-gui: https://github.com/Kitware/CMake/releases
## 2.Qt: https://download.qt.io/archive/qt/5.14/5.14.2/
  
![image](https://github.com/user-attachments/assets/f965abf1-0ce3-4db1-a0bf-7af088ab804a)

## 3.SeetaFace6: https://github.com/SeetaFace6Open/index
   
![image](https://github.com/user-attachments/assets/f66320f8-ebb6-453b-9450-96d5037ffd58)

值得注意的是，文件夹后面带 "@" 的要点进去下载，不然只能下载一个空文件夹
我这里放上全文件的毒盘连接: 
https://pan.baidu.com/s/1Y6SPSck9LSLDJsvspEEDFg?pwd=jk7y 提取码: jk7y 

# 二、开始编译Seetaface6前置文件
(各个软件的安装这里就不赘述了)

**$\color{red}{注意编译顺序!!!}$**

## 1.编译顺序
    (1). Openrolezoo
    (2). SeetaAuthorize
    (3). TenniS

## 2. 创建编译和安装目录

![image](https://github.com/user-attachments/assets/ee3131e8-6ec5-44d3-b2e6-e6469b287e72)

## 3. 编译OpenroleZoo

打开 cmake-gui

![image](https://github.com/user-attachments/assets/ecf4f5a2-2ad5-439d-ab4b-5e504742ddc8)

![image](https://github.com/user-attachments/assets/0902e97e-a344-4a06-b6e2-60e515a44786)

![image](https://github.com/user-attachments/assets/d81b8d0e-d460-48be-a8c5-079f847c15e3)

使用Qt内的Mingw，C用gcc，C++用g++

![image](https://github.com/user-attachments/assets/6e30c47a-8ab6-42d5-a622-6ba50d69c68f)

![image](https://github.com/user-attachments/assets/45f501e5-4f7e-43c3-b089-cb3c444dafd4)

点击finish

如果出现如下报错:

$\color{red}{报错2.3.1}$

```
CMake Deprecation Warning at CMakeLists.txt:1 (cmake_minimum_required):
  Compatibility with CMake < 3.5 will be removed from a future version of
  CMake.

  Update the VERSION argument <min> value or use a ...<max> suffix to tell
  CMake that the project does not need compatibility with older versions.
```

则更改源码目录下的CMakeList文件内红框的值为3.5

![image](https://github.com/user-attachments/assets/87d86870-0838-43e0-afbc-02275122f251)

$\color{red}{报错2.3.2}$

```
CMake Error: CMake was unable to find a build program corresponding to "MinGW Makefiles".  CMAKE_MAKE_PROGRAM is not set.  You probably need to select a different build tool.
```

点击Advanced, 在Search栏里搜索CMAKE_MAKE_PROGRAM, 选择Tools路径下的mingw32-make.exe, 若没有显示此栏则点击Add Entry添加, 

![image](https://github.com/user-attachments/assets/d4752d56-0ba7-4e84-a7c5-3fa295033f47)

(如果没有)

![image](https://github.com/user-attachments/assets/11ef0ede-767d-4ec7-9bc3-c96eef1c92da)

在搜索栏中搜索并改写以下值

    PLATFORM=x64 (如果是32为平台就写x86)
    CMAKE_BUILD_TYPE=Release
    CMAKE_INSTALL_PREFIX=C:/baidunetdiskdownload/seetaface6/install (你自己的安装目录)
    ORZ_WITH_OPENSSL=OFF

依次点击, Configure, Generate

![image](https://github.com/user-attachments/assets/454a8e05-abb6-4115-849c-67ba0e45a64e)

![image](https://github.com/user-attachments/assets/0844258a-909f-42e6-9a7f-ef2af989491d)

关闭gui

使用cmd进入到刚刚的build目录下

![image](https://github.com/user-attachments/assets/06070162-6bbe-4416-a7be-a2e808dde392)

使用mingw32-make命令, 若没有这个命令添加环境变量

![image](https://github.com/user-attachments/assets/e1728db6-3dae-4d5c-b0d0-fc58a634b321)
![image](https://github.com/user-attachments/assets/a43b7694-7a9e-4acc-81a4-9a635346bb4b)

$\color{red}{报错2.3.3}$: error: 'function' in namespace 'std' does not name a template type 
"using allocator = std::function<std::shared_ptr<void>(size_t)>;"

![image](https://github.com/user-attachments/assets/8a900c00-2b8d-4f75-be31-1c084c8f8559)

在`seetaface6/OpenRoleZoo/include/orz/mem/pot.h`中添加`#include <functional>`头文件

![image](https://github.com/user-attachments/assets/662215ff-5fc0-4473-953a-5250aefe60a7)

重新继续mingw32-make

编译成功，安装`mingw32-make install`

![image](https://github.com/user-attachments/assets/a8d6e416-94c8-413c-9dba-56f5c7ee714c)

## 4. 开始编译**SeetaAuthorize**

和刚刚一样，这里不赘述了, 注意我的build换成了对应的文件夹

![image](https://github.com/user-attachments/assets/11bf7d87-40c4-4353-a91a-42f0a5f16be3)

    PLATFORM=x64
    CMAKE_BUILD_TYPE=Release
    CMAKE_INSTALL_PREFIX=C:/baidunetdiskdownload/seetaface6/install
    ORZ_WITH_OPENSSL=OFF
    ORZ_ROOT_DIR=C:/baidunetdiskdownload/seetaface6/install (编译Zoo时的安装目录, 注意是 "/" 不是 "\")
    LIB_ROOT_DIR=C:/baidunetdiskdownload/seetaface6/install/lib/x64/libORZ_static.a (没有的话点击Add Entry添加)

![image](https://github.com/user-attachments/assets/d9cc070e-bcad-4b2b-a7d7-a6bc18463a75)

还是一样到对应的build目录下执行:mingw32-make, mingw32-make install

## 5. 开始编译**TenniS**
    PLATFORM=x64
    CMAKE_BUILD_TYPE=Release
    CMAKE_INSTALL_PREFIX=C:/baidunetdiskdownload/seetaface6/install
    ORZ_WITH_OPENSSL=OFF
    ORZ_ROOT_DIR=C:/baidunetdiskdownload/seetaface6/install
    CONFIGURATION=Release
    TS_USE_OPENMP=ON 
    TS_USE_SIMD=ON 
    TS_ON_HASWELL=ON 
    TS_DYNAMIC_INSTRUCTION=ON

`mingw32-make`

$\color{red}{报错2.5.1:}$ 
C:\baidunetdiskdownload\seetaface6\TenniS\src\runtime\importor.cpp:30:31: error: invalid conversion from 'FARPROC {aka long long int (*)()}' to 'void*' [-fpermissive]                                                                                                                                             return GET_FUC_ADDRESS(m_handle, fuc_name.c_str());

![image](https://github.com/user-attachments/assets/2cb585db-f2ff-4e85-afe3-c9fe5c51fa64)

在
```
    void* Importor::get_fuc_address(const std::string& fuc_name){
        if(m_handle == nullptr){
            TS_LOG_ERROR << "handle is nullptr,please call load() first." << eject;
        }
        return GET_FUC_ADDRESS(m_handle, fuc_name.c_str());
    }
```
`GET_FUC_ADDRESS(m_handle, fuc_name.c_str());`前添加`(void*)`

```
    void* Importor::get_fuc_address(const std::string& fuc_name){
        if(m_handle == nullptr){
            TS_LOG_ERROR << "handle is nullptr,please call load() first." << eject;
        }
        return (void*)GET_FUC_ADDRESS(m_handle, fuc_name.c_str());
    }
```

重新编译

安装

`mingw32-make install`

# 三、编译**Seetaface6** 所有模块

## 1. 编译**SeetaEyeStateDetector**

编辑CMakeList文件
![image](https://github.com/user-attachments/assets/4efd445e-1d24-494e-b147-49d829415aa2)

cmake

    PLATFORM=x64
    CMAKE_BUILD_TYPE=Release
    CMAKE_INSTALL_PREFIX=C:/baidunetdiskdownload/seetaface6/install
    ORZ_WITH_OPENSSL=OFF
    ORZ_ROOT_DIR=C:/baidunetdiskdownload/seetaface6/install
    CONFIGURATION=Release
    SEETA_AUTHORIZE=OFF
    SEETA_MODEL_ENCRYPT=ON
​​​​​​​    SeetaAuthorize_dir=C:/baidunetdiskdownload/seetaface6/install
    CMAKE_MODULE_PATH=C:/baidunetdiskdownload/seetaface6/install/cmake

点击configure

![image](https://github.com/user-attachments/assets/8cd0db0e-10e8-404b-9a7a-e1fa325ff2f8)

![image](https://github.com/user-attachments/assets/2e262e57-42ed-4876-8f5f-752bbc8431da)

编译、安装
$\color{red}{后续所有模块都按照这个方式编译}$

    删除CMakeList的Force
    填写CMake-gui信息
    configure后指定bin下的文件
    mingw32-make && mingw32-make install

![image](https://github.com/user-attachments/assets/7631beda-af9e-4a30-b16e-f067dc8e53a4)

## 2. 编译**FaceAntiSpoofingX6**

...