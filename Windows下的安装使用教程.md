# Windows下的安装使用教程

目前 Windows10 64位系统可以使用已经打包好的绿色版：

[绿色版下载地址](https://github.com/oicebot/BigFootPythonUpdater/releases)


***


非上述版本的 Windows 系统，也可尝试一下，如果不能正常运行，则需要手动安装 Python3，并安装第三方依赖库：

1. 从 Python 官网下载本体安装包 [32位安装包](https://www.python.org/ftp/python/3.7.1/python-3.7.1.exe) [64位安装包](https://www.python.org/ftp/python/3.7.1/python-3.7.1-amd64.exe)
2. 双击安装，记得在点 Install Now 之前，要勾起下方的 Add Python 3.7 to PATH 的小勾。
3. 安装完毕之后，打开命令提示符，输入 `python -m pip install pathlib bs4 requests` 安装依赖。

一切搞定之后，将 BFUpdate.py 放在 WOW 8.1 根目录（和 retail 文件夹同个目录），运行一下，看看能否检测到你已经安装的大脚插件包。

如果可以，那一切OK。

期待你的反馈。