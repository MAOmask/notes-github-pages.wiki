# 本教程请在不违反当地法律条款的前提下阅读

## 感谢部分

感谢油管的`InfiCheesy`大佬视频教学，视频教学更详细，感兴趣的可以点击链接观看

https://www.youtube.com/watch?v=NnyG3DyZbN8&t=13s

## 编写目的

仅为了日后备忘方便快速阅览所撰写，若能帮助需要的人，那更好

---

# 开始教学

**本教学只使用联通成功率较高的、节点较稳定的教学方案，其它方案不赘述**

## 一、获取自己的域名

在任意网站获取自己的域名，随便一个，我推荐.xyz后缀因为它最便宜，我是在阿里云获取的，这里以阿里云为例

进入网站https://wanwang.aliyun.com/

<img width="1524" height="292" alt="image" src="https://github.com/user-attachments/assets/121d84a9-0e97-4ecc-9462-6adf40ea1f89" />

输入6位数字，选择.xyz后缀，点击查询

<img width="1376" height="419" alt="image" src="https://github.com/user-attachments/assets/e4223bec-4671-48eb-bb87-fc15444d7e28" />

点击注册

<img width="1325" height="396" alt="image" src="https://github.com/user-attachments/assets/cb33ea26-fdf2-4474-a82b-d8bad44fd351" />

可以看到，无论是首年还是续费，费用都是7元，非常的划算。
点击立即购买后等待审核即可。

<img width="680" height="172" alt="image" src="https://github.com/user-attachments/assets/de4c9a5b-649b-4c28-a09a-8107530e9562" />


## 二、cloudflare托管域名

进入官网https://dash.cloudflare.com/

<img width="688" height="808" alt="image" src="https://github.com/user-attachments/assets/93e98d4d-f91d-4404-a035-d49ca44601cb" />

在账户主页输入更改申请的域名
点击继续

<img width="1494" height="766" alt="image" src="https://github.com/user-attachments/assets/b00d6bda-16fa-4c1a-b666-26e0a8aa7448" />

选择免费计划

<img width="918" height="1026" alt="image" src="https://github.com/user-attachments/assets/54855a79-d1b9-45d1-a069-41e50b094376" />

选择继续前往激活

<img width="798" height="239" alt="image" src="https://github.com/user-attachments/assets/7de656d6-f6dd-41b1-bdc7-2267d8954106" />

点击确认

<img width="942" height="825" alt="image" src="https://github.com/user-attachments/assets/587fb4a7-e8da-4e29-b04a-2fcd88005159" />

在此页面中复制DNS服务器名称，然后在阿里云的DNS设置中修为cloudflare的DNS服务器

进入阿里云控制台( https://dc.console.aliyun.com/ )后选择更改购买的域名，点击`管理`按钮

<img width="1823" height="576" alt="image" src="https://github.com/user-attachments/assets/2b8164f2-9214-46ff-861c-53129e0b080b" />

修改DNS服务器

<img width="819" height="512" alt="image" src="https://github.com/user-attachments/assets/fc7cedaa-773c-40b9-ba36-b53e37b12c11" />

输入更改在clouflare复制的两个DNS服务器

<img width="675" height="332" alt="image" src="https://github.com/user-attachments/assets/98da916f-0abd-4716-93eb-cf0c05718b4e" />

点击确定，可能会收取手机验证码验证，验证完后即可成功修改
保险起见点击同步（虽然我也不知道这是什么）

<img width="461" height="415" alt="image" src="https://github.com/user-attachments/assets/6b3891cb-5334-47a3-a7d6-ac64e85de73a" />

接下来回到cloudflare，点击`我已更新域名`

<img width="1083" height="741" alt="image" src="https://github.com/user-attachments/assets/a63c8758-9182-487e-b8ba-359c7d029f57" />

点击`立即检查服务器`

<img width="923" height="739" alt="image" src="https://github.com/user-attachments/assets/0ef47e96-496a-4be2-8eea-c92abc5e8b9a" />

可能需要1-2个小时或者一天，却决于域名提供商，阿里云还是挺快的

出现这个则证明cloudflare成功托管，以后就在cloudflare进行设定即可

<img width="924" height="608" alt="image" src="https://github.com/user-attachments/assets/e2ece89e-21c5-4b49-9c5e-79e7deb722a1" />

## 三、获取海外vps

随便一个vps，可靠好用即可，这里以土耳其节点的lightnode为例

进入官网https://www.lightnode.com/zh-CN/home

注册后进入控制台

地区和CPU配置这些更具需求选择，但是镜像最好选择ubuntu

<img width="1163" height="413" alt="image" src="https://github.com/user-attachments/assets/e9b20278-9055-4829-824a-8cad2aa00eb5" />

修改主机名，并且使用密码(方便后续ssh登录)

<img width="712" height="652" alt="image" src="https://github.com/user-attachments/assets/dbaf9b4d-11ee-4e52-88c6-546d46e7f859" />

安全组随便添加一个，名字任意都行，这个是用来配置主机防火墙的
点击提交，然后部署

等待其部署完成后记住他给的公网IP

进入cloudflare，进入账户主页->域->配置DNS

<img width="1920" height="891" alt="image" src="https://github.com/user-attachments/assets/41509c86-b20e-4d99-9d92-fdf43eaad186" />

点击添加记录:

类型: A

名称: 随便

IPv4地址: vps的公网IP

代理状态: 打开

点击**保存**

<img width="1137" height="451" alt="image" src="https://github.com/user-attachments/assets/80d1958b-0f84-490a-b7f8-e5cef12233a2" />


## 四、ssh连接vps并配置x-ui面板

这里使用finalshell( https://www.hostbuf.com/t/988.html )进行ssh连接

点击文件夹图标

<img width="1016" height="697" alt="image" src="https://github.com/user-attachments/assets/8ea679a2-c6a9-47d5-8c3b-8f0a43df7bc4" />

依次选择ssh连接

<img width="833" height="361" alt="image" src="https://github.com/user-attachments/assets/632f49c1-036d-47a2-be9c-0ae1b9a11da6" />

填写:
```
名称: 随意
主机: vps公网IP
端口: 默认22
用户名&密码: 刚刚在vps设置的
```

<img width="743" height="666" alt="image" src="https://github.com/user-attachments/assets/e44cf592-ecec-4a16-abcc-2536eae0505b" />

点击确定后双击即可连接

显示是否保存密钥，选择**接受并保存**

<img width="544" height="255" alt="image" src="https://github.com/user-attachments/assets/cc1d82d6-22d9-439f-8ab1-15f5b6c04be8" />

连接成功

<img width="1016" height="697" alt="image" src="https://github.com/user-attachments/assets/89a6148e-0e8a-4008-a883-afa3c997adf5" />

> 若安装失败，则右键刚刚设定的ssh连接，配置代理

> <img width="731" height="403" alt="image" src="https://github.com/user-attachments/assets/8b501fee-205b-4c55-8448-df0715cdcbc9" />

在命令行输入以下命令:

```更新软件源并安装依赖
apt update -y && apt upgrade -y && apt install sudo curl -y && apt install cron socat -y
```

```安装X-UI面板
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

安装面板时可能会问你要不要自定义端口号，我建议自定义

<img width="656" height="412" alt="image" src="https://github.com/user-attachments/assets/7ffe724a-191a-4796-9631-87379b3483f4" />

claudflare的https使用的是443系端口:

```
443
2053
2083
2087
2096
8443
```

而http使用的是80系端口:

```
80
8080
8880
2052
2082
2086
2095
```

我想要配置TSL，更加稳定且安全所以选择HTTPS，这里我选择的是**2053**作为面板端口，输入**y**进行配置

```安装SSL证书
Would you like to customize the Panel Port settings? (If not, a random port will be applied) [y/n]: y
Please set up the panel port: 2053
Your Panel Port is: 2053
Port set successfully: 2053
Username and password updated successfully
Base URI path set successfully

═══════════════════════════════════════════
     SSL Certificate Setup (MANDATORY)     
═══════════════════════════════════════════
For security, SSL certificate is required for all panels.
Let's Encrypt now supports both domains and IP addresses!

Choose SSL certificate setup method:
1. Let's Encrypt for Domain (90-day validity, auto-renews)
2. Let's Encrypt for IP Address (6-day validity, auto-renews)
3. Custom SSL Certificate (Path to existing files)
Note: Options 1 & 2 require port 80 open. Option 3 requires manual paths.
Choose an option (default 2 for IP): 
```

选择1，90天证书并自动续期

```设定域名
[Tue Feb 17 00:22:55 CST 2026] OK
[Tue Feb 17 00:22:55 CST 2026] Install success!
acme.sh installed successfully
Please enter your domain name: 
```

上面那个是设定域名，域名是刚刚在cloudflare设置的名称+主域名的组合，比如我的主域名是test.xyz，名称是tr，所以就填入: **tr.test.xyz**

```使用默认的80端口, 直接回车
Your domain is: tr.test.xyz, checking it...
Your domain is ready for issuing certificates now...
Please choose which port to use (default is 80): 
```

ACME可填可不填，我选择**n**

```
Issuing certificate succeeded, installing certificates...
Default --reloadcmd for ACME is: systemctl restart x-ui || rc-service x-ui restart
This command will run on every certificate issue and renew.
Would you like to modify --reloadcmd for ACME? (y/n): n
```

返回这个绿色的就证明成功了

<img width="821" height="505" alt="image" src="https://github.com/user-attachments/assets/69f65bc5-f748-4aa9-969b-ad92a41e4eb8" />

推荐记事本保存起来，命令行输入**x-ui**进入面板选项

若要修改默认的用户名与密码，在面板命令行中输入6，并在以下问题时选择**y**

```
Do you want to disable currently configured two-factor authentication? (y/n): y
Restart the panel, Attention: Restarting the panel will also restart xray [Default y]: y
```

面板服务自动重启后在面板命令行中输入**23**开启**BBR**，这样的好处是网速更快

```
Please enter your selection [0-25]: 23
        1. Enable BBR
        2. Disable BBR
        0. Back to Main Menu
Choose an option: 1
```

开放防火墙端口：
进入lightnode，依次点击**总览->实例->...->服务器详情->安全组->...->详情->添加规则**
活动: 运行
协议: TCP
端口范围: 2053（x-ui面板端口）
授权对象: 0.0.0.0/0
描述: 任意

保存

<img width="1527" height="186" alt="image" src="https://github.com/user-attachments/assets/261dbb9e-329d-4905-bc58-1e81bf9ace28" />


回到vps的ssh端口命令行
给面板配置证书
在x-ui命令行中配置:
依次输入: 
x-ui
18
5
面板域名

```
╔────────────────────────────────────────────────╗
│   3X-UI Panel Management Script                │
│   0. Exit Script                               │
│────────────────────────────────────────────────│
│   1. Install                                   │
│   2. Update                                    │
│   3. Update Menu                               │
│   4. Legacy Version                            │
│   5. Uninstall                                 │
│────────────────────────────────────────────────│
│   6. Reset Username & Password                 │
│   7. Reset Web Base Path                       │
│   8. Reset Settings                            │
│   9. Change Port                               │
│  10. View Current Settings                     │
│────────────────────────────────────────────────│
│  11. Start                                     │
│  12. Stop                                      │
│  13. Restart                                   │
│  14. Check Status                              │
│  15. Logs Management                           │
│────────────────────────────────────────────────│
│  16. Enable Autostart                          │
│  17. Disable Autostart                         │
│────────────────────────────────────────────────│
│  18. SSL Certificate Management                │
│  19. Cloudflare SSL Certificate                │
│  20. IP Limit Management                       │
│  21. Firewall Management                       │
│  22. SSH Port Forwarding Management            │
│────────────────────────────────────────────────│
│  23. Enable BBR                                │
│  24. Update Geo Files                          │
│  25. Speedtest by Ookla                        │
╚────────────────────────────────────────────────╝

Panel state: Running
Start automatically: Yes
xray state: Running

Please enter your selection [0-25]: 18
        1. Get SSL (Domain)
        2. Revoke
        3. Force Renew
        4. Show Existing Domains
        5. Set Cert paths for the panel
        6. Get SSL for IP Address (6-day cert, auto-renews)
        0. Back to Main Menu
Choose an option: 5
Available domains:
tr.test.xyz
Please choose a domain to set the panel paths: tr.test.xyz
set certificate public key success
set certificate private key success
set certificate for subscription public key success
set certificate for subscription private key success
Panel paths set for domain: tr.test.xyz
  - Certificate File: /root/cert/tr.test.xyz/fullchain.pem
  - Private Key File: /root/cert/tr.test.xyz/privkey.pem
[INF] x-ui and xray Restarted successfully 

Press enter to return to the main menu: 
```

重启面板后刷新页面即可

## 五、x-ui机场面板配置

在浏览器输入刚刚x-ui给的web地址
输入刚刚系统给的或者自己后续设定的用户名&密码

<img width="686" height="664" alt="image" src="https://github.com/user-attachments/assets/f54970c5-8d26-43c1-bda6-0f2240d09991" />

依次点击**入站列表->添加入站**

<img width="869" height="598" alt="image" src="https://github.com/user-attachments/assets/4e861e58-b5a8-485b-a792-3d27a1bde045" />

我使用的是vmess+WS+TLS

```
备注: 导入后显示在clash的名字
端口: http选择80系端口，https选择443系端口
传输: WebSocket
主机: 域名
路径: 随便填写
安全: TLS
SNI: 域名
公钥&私钥: 直接点击“从面板设置证书”按钮自动填写
```

点击**创建**

<img width="644" height="2192" alt="550559356-383390f3-2470-4ee3-964c-72fdf523821d" src="https://github.com/user-attachments/assets/9647c58f-1aef-47c2-b007-7f41015a34ae" />

点击**+**号，点击二维码，扫码即可

<img width="766" height="332" alt="image" src="https://github.com/user-attachments/assets/f259e0f0-75a3-4491-925b-799b4df990f7" />

**注意！！！**

使用的客户端需要是支持那个加密协议的，最好使用以下推荐：

<img width="1107" height="364" alt="image" src="https://github.com/user-attachments/assets/046d9110-1eae-4800-9a7e-881bdd1c0c90" />

## 结尾

现在你的烦恼从**稳定的VPN**到**干净且便宜**的vps了