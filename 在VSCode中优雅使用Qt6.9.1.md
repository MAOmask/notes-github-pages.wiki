# 前言：

```
环境工具：
Qt 6.9.1
VSCode 1.98.1
```

```
参考的大佬文档：
https://www.cnblogs.com/wm9-/p/17961966
```

# 一、下载Qt6.9.1

## 1.下载链接：
[qt-online-installer-windows-x64-4.10.0.exe](https://d13lb3tujbc8s0.cloudfront.net/onlineinstallers/qt-online-installer-windows-x64-4.10.0.exe)

## 2.个人组件配置：

<img width="1650" height="1080" alt="image" src="https://github.com/user-attachments/assets/08ae6c89-8597-4c66-b7f0-b58348386c0f" />

<img width="1650" height="967" alt="image" src="https://github.com/user-attachments/assets/eb8ba6be-d34b-4ba7-a053-b3f74a6f83aa" />

<img width="1650" height="1080" alt="image" src="https://github.com/user-attachments/assets/c460b640-225b-472a-b3e2-50f771a81a48" />


# 二、配置相关环境变量

## 1.Qt6主目录设置：
<img width="837" height="178" alt="image" src="https://github.com/user-attachments/assets/997e3878-085c-4a1b-8c20-88fc4c7c3334" />

## 2.相关的环境变量配置：
<img width="354" height="96" alt="image" src="https://github.com/user-attachments/assets/95c162e2-b7c1-413e-8a22-c10d6a2ed5a8" />

## 3.验证命令：
```
where gdb
where cmake
where qmake
```

<img width="566" height="422" alt="image" src="https://github.com/user-attachments/assets/13debc1b-0f81-44ca-878d-d29a9dcbb14e" />

# 三、VSCode插件准备

## 1.下载下述插件
<img width="680" height="540" alt="image" src="https://github.com/user-attachments/assets/9e1b5ed7-04f3-476d-94f7-9d59a04788f3" />

## 2.插件配置
### (1).QtConfigure
<img width="1132" height="432" alt="image" src="https://github.com/user-attachments/assets/dc0151f3-a7a1-4281-858e-5d9debe38049" />

### (2).CMake Tools
<img width="547" height="117" alt="image" src="https://github.com/user-attachments/assets/6f7e7d7a-21a0-4ff7-9b23-0f0d80fc2503" />

# 四、开始操作!

这里使用的是一个空的文件夹

## 1.生成默认Qt文件
`ctrl+shift+p`进入指令模式,输入以下代码
```
QtConfigure
```

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/f7799d72-97d6-4d04-857e-1a9139d771b9" />

点击`New Project`，输入项目名称

<img width="755" height="112" alt="image" src="https://github.com/user-attachments/assets/cc2ae56f-070a-4d1f-95c0-8cd24298da0d" />

选择mingw_64

<img width="750" height="172" alt="image" src="https://github.com/user-attachments/assets/cb5d92b4-f3e2-4d70-b2ba-6c994eac3448" />

选择`CMake`

<img width="758" height="144" alt="image" src="https://github.com/user-attachments/assets/75e5992b-f74b-4837-8ca9-28d79564856b" />

选择`yes`

<img width="754" height="145" alt="image" src="https://github.com/user-attachments/assets/d9eaafa1-40aa-49a0-833e-2bc28c18f590" />

文件已经生成了

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/0a2c85ce-cce2-412d-995e-82344f4e679e" />

## 2.CMake build

### (1).进入CMake的“选择工具包”界面

**方法一、**
接下来再次调出指令窗口`ctrl+shift+p`，输入
```
CMake:Configure
```

<img width="753" height="439" alt="image" src="https://github.com/user-attachments/assets/89b149d8-4dc8-49df-b72e-6a65b1c282ad" />

**方法二、**
或者输入CMake后选择查看，并按照如下步骤：

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/af1c3532-8bb3-403a-9d7a-ecf8cc81e946" />

### (2).选择对应GCC

如果没找到，可以先扫描再选择：

<img width="891" height="474" alt="image" src="https://github.com/user-attachments/assets/cc02cb55-4e7d-4d52-b45f-7423e37eb664" />

## 3. 错误处理

选择完就会自动生成build文件夹

<img width="567" height="111" alt="image" src="https://github.com/user-attachments/assets/b8a3deb3-a1cb-4924-9657-998fda9ef3a0" />

什么！居然出错了😭
唉！🤓☝，别急！查看出错信息！点击`调试`按钮


发现错误！不应该是Qt5，而是Qt6！

修改一下CMakeLists.txt

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/8e2d332c-557f-476b-9481-2d3539ad5395" />

再次进行**2.CMake Build**或者直接点击左下角QtBuild

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/dda45a3c-7076-4e7f-b067-23a14f403c38" />

成功拉！！！可喜可贺！可喜可贺！🎉🎉🎉

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ddfa3e13-2af1-4105-92ef-f5cc9089134a" />
