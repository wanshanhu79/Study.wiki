xcrun 是Xcode基本的命令行工具。

1. `xcrun clang -c Boy.m` ：编译文件，输出为.o
2.  ```xcrun clang SayHi.o Boy.o -Wl,`xcrun --show-sdk-path`/System/Library/Frameworks/Foundation.framework/Foundation ``` ：编译后的文件链接起来，默认生成 a.out
3. `xcrun nm -nm xx.o`：nm工具查看 Mach-O 文件
4. `xcrun otool -L a.out`：otool工具找到符号表所需库在哪儿
5. `(export DYLD_PRINT_LIBRARIES=; ./a.out )` ：打印什么库被加载了