## 安装 iTerm 2

**Mac**内置的**Terminal**存在的意义就跟**IE**存在的意义一样，是为了用来安装**iterm2**替换**Mac**的**Terminal**。

```
brew cask install iterm2
```

在**iTerm 2**中按 `command + ,`,将背景颜色改成白色

![image](https://baijunyao.com/uploads/article/20190107/5c32ba8c8d59b.png)

## 安装`wget`

很多时候我们需要使用命令行下载文件，这时候就需要使用**wget**。

```bash
brew install wget
```

## 安装`oh my zsh`

```bash
-- 使用curl下载
sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

-- 使用wget下载
sh -c "$(wget https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh -O -)"
```

![image](https://baijunyao.com/uploads/article/20181108/5be3f4556a8cc.jpg)

## zsh安装完成之后，修改`brew`的镜像设置

```bash
echo 'export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.ustc.edu.cn/homebrew-bottles' >> ~/.zshrc

-- 重新加载配置
source ~/.zshrc
```

## 把`ZSH_THEME`改为`gallois`主题

![image](https://baijunyao.com/uploads/article/20181108/5be3f4680bce0.jpg)

重新加载`.zshrc`配置文件

```bash
source ~/.zshrc
```

效果图：

![image](https://baijunyao.com/uploads/article/20181108/5be3f47477d03.jpg)

#### 安装插件

1、**incr**

可以快速的提示并补全目录。

![image](https://baijunyao.com/uploads/article/20181227/5c23d98924404.gif)

实现代码：

```bash
mkdir ~/.oh-my-zsh/plugins/incr
wget http://mimosa-pudica.net/src/incr-0.2.zsh -O ~/.oh-my-zsh/plugins/incr/incr.plugin.zsh
```

2、**zsh-autosuggestions**

自动补全以前输入过的命令

![image](https://baijunyao.com/uploads/article/20181227/5c23d998e62a4.gif)

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

brew install zsh-autosuggestions

source /usr/local/share/zsh-autosuggestions/zsh-autosuggestions.zsh
```

3、**autojump**

快速跳到常用的目录，按`j`快速跳转

![image](https://baijunyao.com/uploads/article/20181227/5c23d9a798b54.gif)

```bash
brew install autojump
```

修改配置项

```bash
vim ~/.zshrc
```

修改成如下内容

```
plugins=(
  git incr zsh-autosuggestions autojump
)
```

增加**iTerm2**复制命令的速度

修改**.zshrc**配置文件

```Bash
vim ~/.zshrc
```

增加

```
pasteinit() {
  OLD_SELF_INSERT=${${(s.:.)widgets[self-insert]}[2,3]}
  zle -N self-insert url-quote-magic # I wonder if you'd need `.url-quote-magic`?
}

pastefinish() {
  zle -N self-insert $OLD_SELF_INSERT
}
zstyle :bracketed-paste-magic paste-init pasteinit
zstyle :bracketed-paste-magic paste-finish pastefinish
```

重新加载配置文件

```Bash
source ~/.zshrc
```

## SSH 远程连接

ssh 是 Mac/Linux 下一个远程连接主机的命令行工具，两台机器建立一个 ssh 连接之后可以进行一系列的加密指令和数据传输。ssh 十分重要，每个爱编程自由的人都应该掌握。

在开始学习 ssh 之前，我们需要有一台 Linux 的主机（或者另外一台 Mac 电脑）用来作为远程被访问的机器。由于国内的 阿里云、腾讯云 价格略高，建议可以买一个国外的 VPS（虚拟独立服务器），Linode / Vultr 加州机房在国内的访问速度不错，Vultr 最便宜的主机 30RMB/月，不过网速最快的还属 Google Compute Engine 。使用 Google 的云服务需要解决这样一个悖论：一方面你需要能打开 Google 的网站才能购买他的 VPS 服务，另外一方面你需要有了他的 VPS 主机才能通过 SSH 打开他的网站。（这是老大哥留给我们这代人的难题）。

假设你已经有了另外一台 Linux 主机，IP地址 为 1.2.3.4，用户名为 root ，使用以下命令可发起建立 ssh 连接：

```
ssh root@1.2.3.4
```

此时会要求输入 root 用户的密码，输入完成后即可登录至远程机器。如果不想每次都输入密码，则可以使用 ssh 密钥文件鉴权。在使用 git/scp/rsync 等命令时，配置 ssh 密钥文件能省去每次输入密码的麻烦，其配置方法只需三步：

1. 安装 ssh-copy-id 命令行工具 brew install ssh-copy-id
2. 生成本机密钥/公钥文件 ssh-keygen -t rsa
3. 将本机公钥上传到远程服务器上 ssh-copy-id root@1.2.3.4


## 资料整理：

[Mac从入门到痴迷系列之安装配置iterm2和oh my zsh](https://baijunyao.com/article/180)

[一个Java程序员眼中的Mac OS（系列六：终端方案iTerm2 + Zsh）](http://www.youmeek.com/mac-iterm2/)

[全新 Mac 安装指南（编程篇）（环境变量、Shell 终端、SSH 远程连接）](https://www.cnblogs.com/kaiye/p/5004364.html)