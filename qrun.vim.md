qrun.vim是快速运行单个C/C++文件的的插件，后面还会加入其他语言支持

## Features
* 自动保存文件，通过检测可执行文件的生成时间来选择性的编译，更加快速、节约时间
* 支持将编译错误投递到QuickFix(Vim8.0+, Neovim0.2+)
* 支持MSVC、g++、clang住主流编译器，跨平台

## 提供的函数
* qrun#qfrun() 异步运行一条shell命令，并将标准输出投递到QuickFix
* qrun#exec() 执行一个程序(Windows下会在新窗口打开、Neovim里会在termianl窗口打开)
* qrun#cxx() 快速运行C/C++文件，可使用键盘映射调用此函数，比如`nmap <f5> :call qrun#cxx()<cr>`
