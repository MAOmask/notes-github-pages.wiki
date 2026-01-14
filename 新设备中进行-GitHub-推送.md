# 一、配置git用户信息

```
git config user.name "你的用户名"
git config user.email "你的邮箱@example.com"
```

# 二、解决 GPG 签名问题(如果有)

```
# 禁用各种签名功能
git config --global commit.gpgsign false
git config --global tag.gpgsign false
git config --global push.gpgsign false

# 在 VSCode 中禁用 Git 签名功能
# 在设置中搜索 "git gpg" 并取消勾选 "Git: Enable Commit Signing"
```

<img width="378" height="89" alt="image" src="https://github.com/user-attachments/assets/d8bceebe-0ca1-4d1a-8093-e723fdc648af" />

# 三、设置 SSH 密钥认证

> 生成 SSH 密钥

```
ssh-keygen -t ed25519 -C "你的邮箱@example.com"
```

> 设置 ssh-agent 开机自启 并添加密钥

```
Start-Service ssh-agent
gsudo Set-Service -Name ssh-agent -StartupType Automatic
ssh-add $HOME\.ssh\id_ed25519
```

> 使用命令验证

运行状态:

```
Get-Service ssh-agent | Format-List Name,Status,StartType
```

应为:
```
Name      : ssh-agent
Status    : Running  
StartType : Automatic
```

> 若无法连接使用以下神秘代码(使用其他端口)

```
$ErrorActionPreference = 'Stop'
$sshDir = Join-Path $env:USERPROFILE ".ssh"
if (!(Test-Path $sshDir)) { New-Item -ItemType Directory -Path $sshDir | Out-Null }
$cfg = Join-Path $sshDir "config"
$block = @"
Host github.com
  HostName ssh.github.com
  User git
  Port 443
  IdentityFile $env:USERPROFILE\.ssh\id_ed25519
  IdentitiesOnly yes
"@
if (Test-Path $cfg) {
  $ts = Get-Date -Format "yyyyMMdd-HHmmss"
  Copy-Item $cfg "$cfg.bak-$ts"
  $existing = Get-Content $cfg -Raw
  Set-Content -Path $cfg -Value ($block + "`r`n" + $existing)
} else {
  Set-Content -Path $cfg -Value $block
}
Write-Host "SSH config updated at: $cfg"
Get-Content $cfg -First 20 
```

> 复制公钥并添加到 GitHub

```
cat ~/.ssh/id_ed25519.pub
```

> 进入 https://github.com/settings/keys 设置界面添加ssh秘钥

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/6e1f7501-2fd0-4942-8414-84ab100106af" />


<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/33525ee0-d7fd-4521-b8fe-cd142aa4ecfa" />

> 测试 SSH 连接

```
ssh -T git@github.com
```

# 四、更改远程仓库 URL 为 SSH 方式

## 方法一、

> 查看当前远程仓库

```
git remote -v
```

<img width="606" height="71" alt="image" src="https://github.com/user-attachments/assets/9862110e-86e9-40b8-b4b2-9df8eb878a30" />

> 将 HTTPS URL 改为 SSH URL

```
git remote set-url origin git@github.com:用户名/仓库名.git
```

> 例子

```
git remote set-url origin git@github.com:MAOmask/Demo.git
```

## 方法二、

直接在VSCode中点击这个按钮

<img width="371" height="342" alt="image" src="https://github.com/user-attachments/assets/9b5c34ff-dc8b-453c-9a6b-bc72ba4e9567" />



# 五、拓展

在VSCode中设置使用ssh克隆github项目

<img width="973" height="670" alt="image" src="https://github.com/user-attachments/assets/91027215-1f11-4c38-8e1c-69c9fdc39d5e" />
