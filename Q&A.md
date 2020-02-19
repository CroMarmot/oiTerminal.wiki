## 我是Windows用户，如何使用这个工具?

Windows 支持了 [WSL(Windows Subsystem Linux)](https://docs.microsoft.com/en-us/windows/wsl/install-win10) !

以及 [Announcing WSL 2](https://devblogs.microsoft.com/commandline/announcing-wsl-2/)

你可以在上面运行Ubuntu或其它版本linux

直接在windows上运行可能有写功能无法使用，例如编译和测试是通过系统命令实现的

## 我的编译工具不是`clang++`是`g++/gcc` 或者我是使用`pypy`而不是`python3`等编译器问题

首先本工具没有安装各种语言的编译器，这需要你自己安装。

对于编译器的调用，在`lang.py`文件中配置即可

## `--ignore-trailing-space` 不支持

测试输出目前采用的是调用`diff`命令，而macOS或者其它某些OS的diff命令可能参数不同，一个办法是安装一个gnu版本的diff，另一个办法是修改`test.py`顶部的两个`diff_cmd` 和 `show_diff_cmd`，改为你的比较工具，和展示差异的命令
