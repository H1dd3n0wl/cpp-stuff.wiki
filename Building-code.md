# First step

Before you will build the code you need to have all needed stuff for it:
* C++ Compiler
* CMake
* Google Tests libs
* Python interpreter

#### Compiler

I use Clang 11+ or GNU GCC 9.4+ compiler for C++.

#### CMake

 For CMake please use 3.26+ version (because I had troubles on 3.22 with building for some reasons). Check your version with the command below:
```sh
cmake --version
```
If you use Ubuntu and your cmake is about 3.22 version it's possibly mean that you've installed it via apt package manager. Remove it and install cmake from snap packages:
```sh
sudo apt remove cmake
sudo snap install cmake
sudo apt update
cmake --version
```
On Windows you can simply reinstall the newest version from the [link](https://cmake.org/download/).

#### Google Tests

On Ubuntu you can simply run the script below to get all necessary files and build them for use:
```sh
sudo apt-get install libgtest-dev
cd /usr/src/gtest
sudo cmake CMakeLists.txt
sudo make
sudo cp *.a /usr/lib
``` 

Installation steps for windows:
1. This [Github repo](https://github.com/google/googletest/tree/release-1.10.0) contains libraries for google test.
2. Download [libgtest.a](https://drive.google.com/file/d/1N6hmXb2Ix6fvMJa3-2O6oXuaDyDnkBu6/view?usp=sharing) and [libgtest_main.a](https://drive.google.com/file/d/1wEpDVtbNIeSl22TKAJIqRLenjd2q6uM3/view?usp=sharing) libraries.
3. Copy both these files into lib of your compiler path (Ex : C:\Program Files\mingw-w64\x86_64–8.1.0-win32-seh-rt_v6-rev0\mingw64\lib)
4. Go to Google test downloaded repo, extract it and navigate to: googletest -> include -> gtest [ex C:\Users\Downloads\googletest-release-1.10.0\googletest-release-1.10.0\googletest\include\gtest]. Copy that whole gtest file and copy to the folder MingW\lib\gcc\x86_64-w64-mingw32\8.1.0\include.

#### Python

Can be any, I use 3.10

And now let's move to building

# VSCode

First of all I recommend to install these extensions:
* C/C++ Extension Pack
* CMake Tools
* CMake
* Python

Open the fetched repository in vscode and configure CMake: 
1. press ctrl+shift+p and write CMake:

![Screenshot_20230918_185029](https://github.com/H1dd3n0wl/cpp-stuff/assets/68597149/c237fc45-a68a-4dbd-9faa-7d4bee006aee)

2. After that select a kit for it from your list.

3. After that you can simply click the "build" button. 

# Every other IDE

for building the code run the following script in terminal:
```sh
mkdir build && cd /build
cmake ..
cmake --buld . -j6 --
```