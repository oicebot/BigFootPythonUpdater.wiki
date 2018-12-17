# MacOS X 下的安装使用教程

Mac 端稍微麻烦一点，因为默认的 MacOS 只有比较旧的 Python2 版本，这个 .py 脚本可能无法正常工作。

因此，你需要先装上 Python3 本体，再安装所需的第三方库，然后才能让 .py 脚本正常工作。

因为我**没有** Mac 电脑，我只能简单翻译一下这个 **[如何在 Mac 上安装 Python3 解释器](https://docs.python-guide.org/starting/install3/osx/)** 的教程


***

首先，你需要安装一个 GCC 编译器（如果你已经装过 XCode 编程工具则可以跳过这步）：
* Mac OS 10.8 以上版本：直接在终端里运行 `$ xcode-select --install` 即可安装官方自带的 GCC 编译器
* OS X 10.7 Lion或以下版本，请尝试 osx-gcc-installer： https://github.com/kennethreitz/osx-gcc-installer/

其次，安装 HomeBrew：

在终端里运行 `$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" `

第三，在 `~/.profile` 里添加路径信息：

* Mac OS 10.13 或以上版本请添加这样一行 `export PATH="/usr/local/opt/python/libexec/bin:$PATH"`
* Mac OS 10.12 Sierra 或更低版本请添加 `export PATH=/usr/local/bin:/usr/local/sbin:$PATH `

第四，安装 python3 本体：

`$ brew install python`

***

至此 Python3 安装完毕。但我的脚本里还用到了几个第三方库，所以你还需要用 pip 安装这几个依赖：

`pip install pathlib bs4 requests`

一切搞定之后，将 BFUpdate.py 放在 WOW 8.1 根目录（和 _retail_ 文件夹同个目录），运行一下，看看能否检测到你已经安装的大脚插件包。

如果可以，那一切OK。

期待你的反馈。

