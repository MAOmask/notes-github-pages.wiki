# 一.前置条件
## 1. 安装git
  命令行中输入
```
sudo apt install git -y
```
## 2. 创建规范插件目录
  命令行中输入
```
mkdir .vim
cd .vim/
mkdir plugged plugin syntax colors doc autoload
```
## 3. 下载vim-plug插件文件
原网址：https://github.com/junegunn/vim-plug

在命令行输入以下命令进行拷贝：
```
curl -fLo ~/.vim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

# 二. 配置vim配置文件.vimrc
  首先确定vim的配置文件路径，在命令行输入以下命令:
```
vim --version
```
![图片](https://github.com/user-attachments/assets/888d385e-371a-4604-8cf8-5eff2cea3a90)

  我的是在/etc/vim/vimrc，使用`sudo vim /etc/vim/vimrc`命令打开这个文件，在文件内容的最下方插入内容
  以下是基础配置
```
set number		# 显示行号
set cursorcolum		# 突出显示当前列
set showmatch		# 显示括号匹配
set tabstop		# 设置缩进：设置Tab长度为4空格
set ignorecase		# 搜索的时候忽略大小写

```

  以下是插件
```
 call plug#begin('/home/mao/.vim/plugged')
       Plug 'itchyny/lightline.vim'
       Plug 'preservim/nerdtree'
 call plug#end()
```

  使用`:wq!`强制保存后在命令行输入`vim`, 进入vim界面后输入`:PlugInstall`安装插件, `:PlugStatus`用来查看插件状态

![图片](https://github.com/user-attachments/assets/f7a97a24-f3a6-43d2-a6e4-42561b522dc6)
