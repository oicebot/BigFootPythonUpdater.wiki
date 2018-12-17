# Linux 下的安装使用教程

Ubuntu 等发行版一般也没有默认带上 Python3，所以你需要先安装 Python3 本体：

`sudo apt-get install python3`

然后安装需要的第三方库：

`python3 -m pip install pathlib bs4 requests`

最后把 BFUpdate.py 放在 WOW 8.1 根目录（和 _retail_ 文件夹同个目录），运行一下，看看能否检测到你已经安装的大脚插件包。

如果可以，那一切OK。

期待你的反馈。 