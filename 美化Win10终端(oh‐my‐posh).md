# 一、确定环境配置(这很重要)

打开powershell终端，输入以下代码:

```
$host
```

若版本小于7，则更新(oh-my-posh需要V7版本的pwsh)

<img width="1057" height="273" alt="image" src="https://github.com/user-attachments/assets/f2cd5305-c851-4566-a30e-1df989cee1d0" />

## 下载powershell7

### 方法一、通过winget

使用`winget search Microsoft.PowerShell`可查看PowerShell最新版本

> 没有winget的可以使用

> 方法一、`Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe`此命令安装

> 方法二、去github发布页( https://github.com/microsoft/winget-cli/releases )下载'.msixbundle'文件双击安装

<img width="765" height="130" alt="image" src="https://github.com/user-attachments/assets/caae6efb-6fb7-44d8-bc78-d9420735699f" />

使用 id 参数安装 PowerShell 或 PowerShell 预览版

```
winget install --id Microsoft.PowerShell --source winget
```

```
winget install --id Microsoft.PowerShell.Preview --source winget
```

> tips: 网速过慢
> 临时更改当前网络端口为VPN端口，命令:

> ```
> $ENV:HTTP_PROXY="127.0.0.1:端口号"
> $ENV:HTTPS_PROXY="127.0.0.1:端口号"
> ```

<img width="832" height="218" alt="image" src="https://github.com/user-attachments/assets/6b01580f-328c-4644-bd7d-16651c471331" />

### 方法二、使用命令行直接安装

在powershell中运行:

```
iex "& { $(irm https://aka.ms/install-powershell.ps1) } -UseMSI -Quiet"
```

<img width="849" height="124" alt="image" src="https://github.com/user-attachments/assets/edb80d04-d171-44bb-8ec4-342a28ccaa25" />


## 2. 推荐下载Window Terminal

<img width="574" height="352" alt="image" src="https://github.com/user-attachments/assets/12af9cc2-f0b4-4de3-8393-90d0fc5eb600" />

## 3. 更改配置

Windows搜索框输入`wt`进入wt

<img width="445" height="696" alt="image" src="https://github.com/user-attachments/assets/f21fc1da-2c3d-4d12-af00-0b15cbc0d111" />

<img width="819" height="553" alt="image" src="https://github.com/user-attachments/assets/59d8f433-a608-47b7-817c-d8a8e6cf0329" />

<img width="1055" height="793" alt="image" src="https://github.com/user-attachments/assets/c60537f8-89c6-4225-8f02-eb28288e2914" />

这样就可以使用cmd打开wt了

# 二、下载oh-my-posh

## 1. 使用下述命令下载, 一路输入Y:

```
winget install JanDeDobbeleer.OhMyPosh
```

## 或者使用pwsh模块下载

```
Install-Module oh-my-posh -Scope CurrentUser
```

PowerShell 默认有一个“安全策略”，它会将 PSGallery（官方的 PowerShell 模块库）标记为“不受信任”的仓库，以防你无意中安装到恶意脚本。这是一个正常的安全提示。
这里选择**yes**

<img width="960" height="480" alt="image" src="https://github.com/user-attachments/assets/32ffb536-bfa2-494d-bab7-e0684d74d9da" />

# 三、配置oh-my-posh
## 1. 设置字体

https://www.nerdfonts.com/font-downloads

选择想要的字体(都可以)
下载后解压并双击每一个.ttf，然后安装

<img width="750" height="598" alt="image" src="https://github.com/user-attachments/assets/58d947eb-9fef-4562-ae4f-e94f455184e5" />

依旧是wt里点开配置文件

<img width="716" height="786" alt="image" src="https://github.com/user-attachments/assets/279217fb-0866-46f8-89d5-ece46e5034d4" />

在此处添加字体

<img width="417" height="219" alt="image" src="https://github.com/user-attachments/assets/f02ea236-06dc-4ba5-960b-5c8ce34ee9e4" />

## 2. 设置主题

输入如下命令配置脚本

```
notepad $Profile
```

若提示没有找到则直接创建对应文件

```
new-item -type file -path $profile -force
```

<img width="750" height="181" alt="image" src="https://github.com/user-attachments/assets/1e4dd153-80c8-4cd3-8c60-66db94010c7a" />

在https://ohmyposh.dev/docs/themes 选择想要的主题, 然后在$Profile里配置, 详细配置如下(**记得保存**):

```

# 主题("$env:POSH_THEMES_PATH/主题名.omp.json")
oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH/space.omp.json" | Invoke-Expression

# profile 文件中添加
 
#  自动建议 并设置预测文本来自历史记录
# Import-Module PSReadLine 默认已包含
 
# Set-PSReadLineOption -ShowToolTips 默认开启
 
# Tab 当按Tab键时，显示所有选项的导航菜单
Set-PSReadlineKeyHandler -Key Tab -Function MenuComplete
 
# 设置列表视图模式 默认InlineView
Set-PSReadLineOption -PredictionViewStyle ListView
 
# 设置预测文本来源为历史记录 默认设置 HistoryAndPlugin 7.2 之前 History
#Set-PSReadLineOption -PredictionSource History
 
# 每次回溯输入历史，光标定位于输入内容末尾
Set-PSReadLineOption -HistorySearchCursorMovesToEnd
 
# 提示文本颜色
Set-PSReadLineOption -Colors @{ InlinePrediction = '#8A0303'}
 
# Set-PSReadLineOption -Colors @{ InlinePrediction = '#2F7004'}
# Set-PSReadLineOption -Colors @{ InlinePrediction = "$([char]0x1b)[36;7;238m"}
# Set-PSReadLineOption -Colors @{ InlinePrediction = "$([char]0x1b)[38;5;238m"} 恢复默认
 
# 方向键自动补全 
# Set-PSReadlineKeyHandler -Key UpArrow -Function HistorySearchBackward
# Set-PSReadlineKeyHandler -Key DownArrow -Function HistorySearchForward
 
# 下一条自动补全 History记录 line模式中相反
Set-PSReadlineKeyHandler -Key Ctrl+n -Function HistorySearchForward
# 上一条自动补全 History记录
Set-PSReadlineKeyHandler -Key Ctrl+p -Function HistorySearchBackward
 
 
####-----相关命令
# 获取所有键映射
# Get-PSReadLineKeyHandler
 
# 获取 PSReadLineOption配置
# Get-PSReadLineOption
```

重启PowerShell, 成功了

<img width="908" height="536" alt="image" src="https://github.com/user-attachments/assets/18005405-0a9e-4760-bb14-598cd4878de2" />

# 四、扩展

## 1. 给VSCode添加对应字体防止乱码

复制字体名称

<img width="928" height="645" alt="image" src="https://github.com/user-attachments/assets/5e1d122b-5c28-435a-9a15-659f70a8c9ad" />

快捷键`ctrl+,`打开设置, 输入`Font Family`, 将字体名称复制进去

<img width="896" height="700" alt="image" src="https://github.com/user-attachments/assets/c1893875-a63e-46de-a1a5-f31241c8c508" />

这样VSCode终端就不会出现字体乱码

## 2. 安装gsudo

使用gsudo即可直接在任意终端使用管理员权限

```
winget install gsudo 
```