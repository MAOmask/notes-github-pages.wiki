## 当前环境:

```
系统: Win10 22H2
Docker Desktop: 4.44.1
```

# 一、下载并安装容器

## 1. 环境配置

**安装/更新WSL**:

```
wsl --install
wsl --update
```

如果进度一直卡在0%，尝试使用代理并强制通过外网下载。(十有八九又是微软商店出问题了) **推荐**

```
wsl --update --web-download
```

或者重启微软商店

```
Get-AppxService *WindowsStore* | Restart-Service
```

## 2. 下载容器

在 https://www.docker.com/products/docker-desktop/ 中下载Docker Desktop

## 3. 安装


<img width="589" height="472" alt="image" src="https://github.com/user-attachments/assets/779d3b5a-da6a-45ac-a2c9-e947ae330aae" />


选择选项点击"OK"。

如果第一次装要重启

<img width="884" height="612" alt="image" src="https://github.com/user-attachments/assets/dc3f08d2-ab52-4416-9f4b-ee43c89cabec" />


安装完成

# 二、运行容器


<img width="1002" height="835" alt="image" src="https://github.com/user-attachments/assets/7dd352db-7336-4f5c-9688-82281f8e5627" />


ch出现这个表示运行成功，默认是linux容器

## 可能的问题:

### 1. 服务未启动
<img width="750" height="625" alt="image" src="https://github.com/user-attachments/assets/877d0a0e-239b-46a2-aa8c-8fb4291face0" />


选择"Star service"

### 2. 容器功能已禁用
<img width="750" height="625" alt="image" src="https://github.com/user-attachments/assets/2f59ffa1-ab1d-417c-98fb-a50c58d5a89f" />

在PowelShell命令行输入

```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V, Containers -All
```

完成后重启容器。

### 3. Docker Desktop 无法与 Windows ubuntu通讯


<img width="750" height="625" alt="image" src="https://github.com/user-attachments/assets/7806363b-0ff0-4e4f-8758-1c73679078b1" />


重启wsl服务

```
wsl --shutdown
wsl -d Ubuntu
```

验证是否开启

```
wsl -l -v --all
```

<img width="530" height="103" alt="image" src="https://github.com/user-attachments/assets/bb7d9d5a-1fe6-453e-82f2-b320ad72241e" />

重启Docker Desktop

# 三、配置容器(连接外网)


## 1. 解决防火墙问题

输入以下命令在Powershell中:

```
New-NetFirewallRule -DisplayName "Allow Docker to Proxy" -Direction Inbound -Protocol TCP -LocalPort 7897 -RemoteAddress 172.16.0.0/12 -Action Allow
```

## 2. 让部署的容器使用主机网络


<img width="983" height="844" alt="image" src="https://github.com/user-attachments/assets/439c9514-46d9-46fe-a627-2773f5d9361f" />


## 3. 使用代理拉取镜像:


<img width="1032" height="906" alt="image" src="https://github.com/user-attachments/assets/cf36acc9-3147-4239-99e2-0c961e2f5063" />


# 四、使用容器并将其作用在IDE工作区(以ubuntu22.04为例)


## 新建`Dockerfile`文件:

```
FROM ubuntu:22.04

# 避免在安装过程中出现交互提示
ENV DEBIAN_FRONTEND=noninteractive

# 设置国内镜像源（阿里云）
RUN sed -i 's|http://archive.ubuntu.com/ubuntu|http://mirrors.aliyun.com/ubuntu|g' /etc/apt/sources.list && \
    sed -i 's|http://security.ubuntu.com/ubuntu|http://mirrors.aliyun.com/ubuntu|g' /etc/apt/sources.list

# 显式设置代理（可选，若网络受限）
ENV http_proxy=http://host.docker.internal:7897
ENV https_proxy=http://host.docker.internal:7897

# 更新包索引并安装基础依赖
RUN apt-get update && apt-get install -y \
    wget \
    gnupg \
    software-properties-common \
    apt-transport-https \
    curl \
    openssh-server \
    build-essential \
    vim \
    git \
    && rm -rf /var/lib/apt/lists/*

# 配置SSH服务
RUN mkdir /var/run/sshd && \
    echo 'PermitRootLogin yes' >> /etc/ssh/sshd_config && \
    echo 'PasswordAuthentication yes' >> /etc/ssh/sshd_config && \
    ssh-keygen -A

# 设置root密码
RUN echo 'root:1212' | chpasswd

# 创建developer用户并设置密码
RUN useradd -m developer && echo 'developer:developer' | chpasswd

# 为developer用户添加sudo权限
RUN usermod -aG sudo developer

# 暴露SSH端口
EXPOSE 22

# 配置工作区
WORKDIR /app

# 启动SSH服务的命令
CMD ["/usr/sbin/sshd", "-D"]
```

打开IDE插件商店中下载这两个插件:

<img width="437" height="195" alt="image" src="https://github.com/user-attachments/assets/38670931-1a8a-4c83-a8df-0cb664923409" />

## 方法一、(兼容性最高，可以在TRAE/Cursor/VSCode中使用)

### 1. 在命令行中输入以下内容来构建镜像。

```
docker build -t trae-dev-env-test .
```

其中`trae-dev-env-test`是镜像名，可以任意设置。

### 2. 在命令行中输入以下内容来使用镜像运行容器

```
docker run -d -p 2222:22 --name trae-test-container -v c:\Users\MAO\Desktop\test:/app trae-dev-env-test
```

`2222:22`是端口号, 需要和Dockerfile里的对应上。
`trae-test-container`是容器名，可以随意设置。
`trae-dev-env-test`是使用的镜像名, 需要和前面对应上。

### 3. 使用ssh远程连接主机

<img width="337" height="318" alt="image" src="https://github.com/user-attachments/assets/075c0d47-5b4b-4ecf-b615-1851fc222429" />

<img width="749" height="122" alt="image" src="https://github.com/user-attachments/assets/8fcdc804-43e1-4694-b5b8-ba4b7565d3e7" />

点击确定后，可以选择在新窗口或当前窗口连接

<img width="272" height="153" alt="image" src="https://github.com/user-attachments/assets/054b712b-3c48-451b-a9b3-e31084c0077b" />

输入密码连接

<img width="518" height="87" alt="image" src="https://github.com/user-attachments/assets/4404b890-9eb3-4665-aaad-5808b31e7e07" />

成功了

<img width="1150" height="869" alt="image" src="https://github.com/user-attachments/assets/01e63c6d-b624-4765-9487-63e5ae13f8ec" />


## 方法二、(只能在VSCode中, 不能在cursor或TRAE中)

`ctrl+shift+p`输入并选择

```
Dev Containers: Rebuild and Reopen in Container
```


<img width="752" height="220" alt="image" src="https://github.com/user-attachments/assets/1d136d42-6a9b-49a3-9666-90d869305146" />

<img width="754" height="194" alt="image" src="https://github.com/user-attachments/assets/37f58fb2-d634-49fd-a289-34d28741dc69" />

<img width="745" height="220" alt="image" src="https://github.com/user-attachments/assets/1b7f1f1f-2a0e-4f87-943e-55cad8c55ae9" />

<img width="751" height="220" alt="image" src="https://github.com/user-attachments/assets/69684e66-3510-4b60-a59f-efa097c15599" />

<img width="752" height="111" alt="image" src="https://github.com/user-attachments/assets/50488b80-5a1d-486b-b67b-9697b6302d48" />


## 成功了，并且能够连接外网。


<img width="1919" height="1080" alt="image" src="https://github.com/user-attachments/assets/758404f1-4381-4491-8cd6-a039ad22754e" />



## **可能的问题** ：

### 1. build失败

<img width="919" height="413" alt="image" src="https://github.com/user-attachments/assets/47685227-7694-433b-a5a8-031f46511776" />

如果失败了，请重启wsl

```
wsl --shutdown
```

并且重装Dev Container插件

### 2. 在容器中apt无法访问外网

在容器中输入以下命令:

```
# 创建或编辑 apt 配置文件
sudo nano /etc/apt/apt.conf.d/proxy.conf

# 添加以下内容（根据你的代理地址修改）：
Acquire::http::Proxy "http://host.docker.internal:代理端口";
Acquire::https::Proxy "http://host.docker.internal:代理端口";

# 保存后执行：
sudo apt update
```


---

# 别尝试使用Windows容器连接外网，我已经试过无数办法了，会变得不幸。


# 六、卸载Docker

可参考官方文档 https://docs.docker.com/desktop/uninstall/

这里直接照搬了：

**从 GUI**

1. 从 Windows开始菜单中，选择设置>应用>应用和功能。
2. 从“应用和功能”列表中选择“Docker Desktop”，然后选择“卸载”。
3. 选择“卸载”以确认您的选择。

卸载 Docker Desktop 后，可能会残留一些文件，您可以手动删除它们。这些文件包括：

```
C:\ProgramData\Docker
C:\ProgramData\DockerDesktop
C:\Program Files\Docker
C:\Users\<your user name>\AppData\Local\Docker
C:\Users\<your user name>\AppData\Roaming\Docker
C:\Users\<your user name>\AppData\Roaming\Docker Desktop
C:\Users\<your user name>\.docker
```