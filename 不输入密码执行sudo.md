# 不输入密码执行sudo命令的方法

## 1.使用``` sudo vim /etc/sudoers ```打开sudoers文件
![image](https://github.com/user-attachments/assets/0f5c8f0e-bcb6-4f17-9321-4274214eeaeb)

## 2.输入``` /ALL= ```寻找这一段并回车确认
![image](https://github.com/user-attachments/assets/59837942-7714-430b-8cf2-1437a2a130cd)

## 3.按‵‵`i```键进入插入模式, 修改为以下形式
添加```用户名 ALL=(ALL:ALL) NOPASSWD:ALL```
注释```admin ALL=(ALL) ALL
注释```sudo ALL=(ALL:ALL) ALL
![image](https://github.com/user-attachments/assets/9114a88d-ffe4-402b-9e4b-3397b30335b5)

## 4.按 ```ESC```键退出插入模式，进入命令模式，输入```:wq!```强制保存并退出("!"表示强制)