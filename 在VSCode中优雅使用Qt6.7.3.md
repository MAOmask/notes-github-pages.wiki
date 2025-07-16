# 前言：

```
环境工具：
Qt 6.7.3
VSCode 1.98.1
VS 2019
Windows10
```

```
参考的大佬文档：
https://www.cnblogs.com/wm9-/p/17961966
```

# 一、下载Qt

## 1.下载链接：

[qt-online-installer-windows-x64-4.10.0.exe](https://d13lb3tujbc8s0.cloudfront.net/onlineinstallers/qt-online-installer-windows-x64-4.10.0.exe)

官网在线链接：https://www.qt.io/download-qt-installer-oss

## 2.个人组件配置：

**推荐勾选上msvc，如果有需要QtWebEngineWidget的需求的话**

<img width="831" height="743" alt="image" src="https://github.com/user-attachments/assets/4ded828b-e43a-4508-8a95-8a6ca7889f81" />

<img width="839" height="778" alt="image" src="https://github.com/user-attachments/assets/0bf88586-ca60-4192-9449-9278da479120" />


# 二、配置相关环境变量

## 1.Qt6主目录设置：

<img width="837" height="178" alt="image" src="https://github.com/user-attachments/assets/21759bd6-058c-4cc6-9137-e6e37a5ea80b" />

## 2.相关的环境变量配置：

<img width="479" height="143" alt="image" src="https://github.com/user-attachments/assets/d8dac377-9986-4712-bfe7-c7eeeb6c5740" />

## 3.验证命令：
```
where gdb
where cmake
where qmake
```

<img width="569" height="424" alt="image" src="https://github.com/user-attachments/assets/45c9740c-faa5-4946-918a-ec0a773b643d" />

# 三、VSCode插件准备

## 1.下载下述插件
<img width="680" height="540" alt="image" src="https://github.com/user-attachments/assets/9e1b5ed7-04f3-476d-94f7-9d59a04788f3" />

## 2.插件配置
### (1).QtConfigure

如果要使用msvc的Kit套件，则使用对应路径。

### **mingw_64:**

<img width="876" height="578" alt="image" src="https://github.com/user-attachments/assets/79dd63c9-c312-4cf6-ab13-2ddc944d24f0" />

### **msvc2019_64:**

<img width="802" height="433" alt="image" src="https://github.com/user-attachments/assets/2df8d7ed-e4ce-47cb-a481-9a3e79a26c9e" />

### (2).CMake Tools

<img width="910" height="571" alt="image" src="https://github.com/user-attachments/assets/44a19119-9abc-4874-97bb-178d09414eba" />

# 四、开始操作!

这里使用的是一个空的文件夹

## 1.生成默认Qt文件
`ctrl+shift+p`进入指令模式,输入以下代码
```
QtConfigure
```

<img width="722" height="175" alt="image" src="https://github.com/user-attachments/assets/759119e2-1b23-49ef-b6c0-c198a15648f5" />

点击`New Project`，输入项目名称

<img width="733" height="113" alt="image" src="https://github.com/user-attachments/assets/b28bfdda-62c9-4dde-8e33-452a9aa140e4" />

选择mingw_64或者你想用msvc2019_64, 那就选择对应的kit套件

<img width="747" height="133" alt="image" src="https://github.com/user-attachments/assets/ca7b81bd-8c1e-47d4-ae18-a379b1f81455" />

选择`CMake`

<img width="758" height="144" alt="image" src="https://github.com/user-attachments/assets/75e5992b-f74b-4837-8ca9-28d79564856b" />

选择`yes`

<img width="754" height="145" alt="image" src="https://github.com/user-attachments/assets/d9eaafa1-40aa-49a0-833e-2bc28c18f590" />

文件已经生成了

<img width="307" height="372" alt="image" src="https://github.com/user-attachments/assets/e83ed004-62c1-4fd5-9361-781ee8b2d154" />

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

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/af1c3532-8bb3-403a-9d7a-ecf8cc81e946" />

### (2).选择对应GCC

如果没找到，可以先扫描再选择：

### **mingw_64:**

<img width="1341" height="432" alt="image" src="https://github.com/user-attachments/assets/0352e1b1-9d9b-43f4-ac58-f77c2983b14c" />

### **msvc2019_64:**

<img width="1367" height="582" alt="image" src="https://github.com/user-attachments/assets/719ead3b-1962-4442-99ba-9e6bdbd231da" />

## 3. 错误处理

选择完就会自动生成build文件夹

<img width="567" height="111" alt="image" src="https://github.com/user-attachments/assets/b8a3deb3-a1cb-4924-9657-998fda9ef3a0" />

什么！居然出错了😭
唉！🤓☝，别急！查看出错信息！点击`调试`按钮


发现错误！不应该是Qt5，而是Qt6！

修改一下CMakeLists.txt

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/8e2d332c-557f-476b-9481-2d3539ad5395" />

再次进行**2.CMake Build**或者直接点击左下角QtBuild

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/dda45a3c-7076-4e7f-b067-23a14f403c38" />

没有QtBuild的点击这个运行也行

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/39adece7-daf6-46b9-ba17-7e43e732ae22" />

成功拉！！！可喜可贺！可喜可贺！🎉🎉🎉

<img width="1467" height="958" alt="image" src="https://github.com/user-attachments/assets/313fa049-05fb-45be-a456-07522430106e" />

# 五、扩展内容

安装VSCode插件：

<img width="332" height="89" alt="image" src="https://github.com/user-attachments/assets/1d309156-38b6-4cb3-8fad-4227d9480b04" />

配置Qt Core：

<img width="1475" height="701" alt="image" src="https://github.com/user-attachments/assets/012c1fc4-2d60-4c7a-9be0-cdf84cc6913d" />


现在你可以使用**ctrl+鼠标左键**点击Qt内的函数并直接导航进去查看了。

![示例](https://github.com/user-attachments/assets/59897db6-05b8-4e07-b01e-f5b5cb70ca65)

