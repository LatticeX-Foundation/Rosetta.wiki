This page is for some common users questions about Rosetta.

## Installation and compilation

### 1. clone and compile 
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

## Running Errors