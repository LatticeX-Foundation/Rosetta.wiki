This page is for some common and frequently asked questions about Rosetta.

## Installation and compilation

### 1. clone and compile 
01. **Cmake error with emp-toolkit**

> to install emp-tool...
>
> CMake Error: The source directory "/home/ubuser/Rosetta/cc/third_party/emp-toolkit/emp-tool" does not appear to contain CMakeLists.txt.
>
> Specify --help for usage, or press the help button on the CMake GUI.
>
> make: *** 没有指明目标并且找不到 makefile。 停止。

After you download our project source code, and if you encounter the above error message during runing `rosetta.sh compile...`, it means that the local source code is **NOT** complete. There are two ways you can try:

* just re-clone our source code, `git clone --recurse https://github.com/LatticeX-Foundation/Rosetta.git`, and try again. Especially, pay attention to the **--recurse** option.
* In the root directory, run `git submodule init` and `git submodule update` and try again.

02. **Internal compiler error**
> c++: internal compiler error: 已杀死 (program cc1plus)
>
> Please submit a full bug report,
>
> with preprocessed source if appropriate.
>
> See <file:///usr/share/doc/gcc-7/README.Bugs> for instructions.
>
> CMakeFiles/emp-tool.dir/build.make:398: recipe for target 'CMakeFiles/emp-tool.dir/emp-tool/circuits/float32_ln.cpp.o' failed
>
> make[2]: *** [CMakeFiles/emp-tool.dir/emp-tool/circuits/float32_ln.cpp.o] Error 4
>
> make[2]: *** 正在等待未完成的任务....

If you encounter the error, you can try to give more RAM memory for you virtual machine, or docker container, and then try again after cleaning the temp spot by `clean_directory.sh`. It's recommended that the running environment has more than 8G RAM. 

## Running Errors