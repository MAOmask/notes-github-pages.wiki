## 本文环境配置
```
系统: Win10 22H2
Docker Desktop: 4.44.2
容器镜像: Ubuntu22.04
VcXsrv: 1.20.14.0
```
---

# 一、下载VcXsrv

## 下载地址: [VcXsrv 官网](https://sourceforge.net/projects/vcxsrv/) (https://sourceforge.net/projects/vcxsrv/)
## 安装:

全选: 

<img width="527" height="362" alt="image" src="https://github.com/user-attachments/assets/8cafca44-194b-4c90-a1eb-b84a1299a737" />

选择安装地址

<img width="527" height="362" alt="image" src="https://github.com/user-attachments/assets/02018e5a-0071-4363-84df-50fef51bc36b" />

等待安装结束

# 二、配置VcXsrv启动参数

在开始菜单中搜索`XLaunch`并启动

<img width="637" height="517" alt="image" src="https://github.com/user-attachments/assets/87472688-cfe3-4e4b-b0b9-a0d95782bd84" />

<img width="637" height="517" alt="image" src="https://github.com/user-attachments/assets/1a93edca-8cbf-4c61-bccb-22c085c2f704" />

<img width="637" height="517" alt="image" src="https://github.com/user-attachments/assets/d13e53ad-6372-418b-be57-17ffb1305b32" />

<img width="637" height="517" alt="image" src="https://github.com/user-attachments/assets/09c849fc-794b-46ac-9cf6-9bca266e572d" />

任务栏出现黑色 "X" 图标即运行正常（不要关闭，最小化即可）。

# 三、在容器中配置

## 1. 安装依赖

在**容器**命令行中输入:

```
apt update && apt install -y x11-apps fonts-wqy-microhei
```

`x11-apps`是X11 基础依赖（GUI 必备）;

`fonts-wqy-microhei`是安装中文字体（解决乱码）;

## 2. 配置环境

在**容器**命令行中设置临时变量:

```
export DISPLAY=host.docker.internal:0.0
```

验证:

```
echo $DISPLAY
```

应当出现`host.docker.internal:0.0`

# 四、结束

就这么简单，直接启动你的GUI应用吧~

启动示例:

<img width="908" height="968" alt="image" src="https://github.com/user-attachments/assets/36878756-9548-4f9e-a8ae-4677cc0ad634" />
