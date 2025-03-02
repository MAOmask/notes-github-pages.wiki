## 输入```ifconfig```获取自己的ip地址，子网掩码(没有这个命令的输入```sudo apt-get install net-tools```安装)
![a07496e8928e8492a0ae4cf4b341852e](https://github.com/user-attachments/assets/63327f5d-21f8-481f-b3a2-5f51d8fe7f2c)
红线一行分别为ip地址，子网掩码，广播地址,wlan0是这个网口的名字，记住他！

## 编辑netplan文件
输入

```cd /etc/netplan```

```ls```
返回

```50-cloud-init.yaml```

(每个人的.yaml文件名不一定一样)
使用```sudo vim 50-cloud-init.yaml```进入编辑
改为以下格式
# **特别注意！这个语法依赖缩进，与python类似，一个缩进两个空格**
![64aa597372cc91abcd91f918f1328918](https://github.com/user-attachments/assets/5f1fba60-9555-419b-ac4b-f4808e0b19fb)

wlan0: 网口名 ，改成你刚刚记的

dhcp4: 动态分配ipv4地址, bool类型，false关闭

access-points: 

  "wifi名字":
    password: "wifi密码"

addresses:
  - 静态ip地址

nameservers: dns地址 如ipv4=192.168.0.3, 则dns为192.168.0.1, 与子网掩码的位数有关

routes: 网关

编辑完后```:wq```保存并退出

## ```sudo netplan apply```应用设置
