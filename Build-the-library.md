
This page describes how to build the library. It's a good starting point if you want to start explore.

# Supported environments:

## Automated tests
The following environments are included in automated tests carried out every commit. 
 * [Ubuntu](#ubuntu)
   * 16.04
   * 18.04 (bionic) c++ 7.4.0, cmake 3.10.2, boost 1.65, openssl 1.1.1, zlib1g 1:1.2.11
 * [CentOS 7](#centos-7) in Docker container: _g++ 4.9.2_ (minimum devtoolset-7), cmake 2.8.12, boost 1.53, openssl 1.0.2, zlib 1.2.7
 * Windows server 1803: MSVC 2017 x64 cmake 3.15, boost 1.71
 * [Ubuntu 18.04 cross compile for Windows](#ubuntu-cross-compile-for-windows) (mingw 7.3.0, boost 1.71)
 
## Manual testing/support status unknown
Open License Manager is reported to work also in the following environments, although they are maintained manually.

 * Windows 7/10 MSVC 2015
 * [Windows 7/10 MSVC 16 2019](#windows)
 * Ubuntu 19.04 LXC (development environment)
 
# Linux

## Install prerequisites

Below the prerequisites for compiling open-license-manager. For developing it we use Eclipse. Recent CDT works smoothly with CMake. Remember to install the Ninja package as build system.
 
### Ubuntu
Supported Ubuntu distributions are 18.04 (Bionic Beaver) and 16.04 (Xenial)

Install prerequisites:

```console
sudo apt-get install cmake valgrind libssl-dev zlib1g-dev libboost-test-dev libboost-filesystem-dev \
     libboost-iostreams-dev libboost-program-options-dev libboost-system-dev libboost-thread-dev \
     libboost-date-time-dev build-essential
```

### CentOS 7

CentOS 7 ships with gcc 4.8 that isn't working for a bug on regular expression. It's necessary to update to gcc 4.9 or later.

**Update** CentOS 7.6 doesn't support devtoolset-3 anymore. The lowest supported is devtoolset-7. If you installed devtoolset-3 you can still use it. Otherwise you need to install devtoolset-7.

Install prerequisites:

```console
yum -y update && yum -y install cmake boost boost-devel boost-static openssl openssl-devel glibc-static centos-release-scl-rh
yum -y install devtoolset-7-toolchain devtoolset-7-gcc devtoolset-7-gcc-c++ devtoolset-7-valgrind-devel

scl enable devtoolset-7 bash
export CC=/opt/rh/devtoolset-7/root/usr/bin/gcc
export CXX=/opt/rh/devtoolset-7/root/usr/bin/g++
```

Some issue has been reported but the circumstances are not clear (see [issue #53](../issues/53)). If errors are still there please reopen the issue. 

### Other linux
Open License Manager should compile on any recent (2019) linux distribution. Being CentOS 7 the older distribution we keep compatibilty with. 

Minimum prerequisites
* gcc => 4.9 (this requirement is strict. gcc 4.8.x isn't working), cmake => 2.8.12
* zlib, openssl => 1.0.2 
* Boost => 1.53

Optional prerequisites:
* Dbus (if you want to enable dbus generated identifiers) 
* Doxygen

## Download and compile (Linux)

### Download:

```console
git clone https://github.com/open-license-manager/open-license-manager.git
```

### Configure:

```console
cd open-license-manager/
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=../install
```

### Compile and test:

```console
make
make install
```

```console
make test
ctest -T memcheck
```

## Ubuntu cross compile for Windows

Ubuntu version 18.04

### Prerequisites

```console
sudo apt-get install cmake valgrind binutils-mingw-w64 mingw-w64 mingw-w64-tools \ 
	mingw-w64-x86-64-dev libz-mingw-w64-dev wine-stable wine-binfmt
```

Download and compile boost:

```
wget -c https://dl.bintray.com/boostorg/release/1.71.0/source/boost_1_71_0.tar.bz2
tar xjf boost_1_71_0.tar.bz2
cd boost_1_71_0
sudo ln -s /usr/bin/x86_64-w64-mingw32-g++ /usr/local/bin/g++-mingw 
./bootstrap.sh
./b2 toolset=gcc-mingw target-os=windows address-model=64 --with-date_time --with-test --with-filesystem --with-program_options --with-regex --with-serialization --with-system runtime-link=static --prefix=./dist release install

```

Configure and compile
 
```
cmake -DCMAKE_TOOLCHAIN_FILE=../modules/toolchain-ubuntu-mingw64.cmake -DOPENSSL_ROOT_DIR=/home/devel/prj/misc/licman/openssl-OpenSSL_1_1_1d/dist -DCMAKE_FIND_DEBUG_MODE=ON -DOPENSSL_USE_STATIC_LIBS=ON -DBOOST_ROOT=/home/devel/prj/misc/licman/boost_1_71_0/dist  ..

```

# Windows
Under windows both MSVC compiler and MinGW are supported

## MSVC (2015~2019)
Pre-compiled [versions of boost](https://sourceforge.net/projects/boost/files/boost-binaries/) for windows are available at SourceForge. 

For MSVC 2019: recommended cmake => 3.15.2 (the version 3.14 embedded in visual studio is not working with boost 1.71), [boost 1.71 msvc-14.2](https://dl.bintray.com/boostorg/release/1.71.0/binaries/boost_1_71_0-msvc-14.2-64.exe)

~~Initialize command line tools:~~

```
~~ "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64 ~~
```

Configure the library:

```
cmake .. -G "Visual Studio 16 2019" -A x64 -DBOOST_ROOT="C:\local\boost"  //(or where boost was installed)
```

### Supported cmake definitions/options
Below a list of some useful cmake configurations 

|Definition name|Description|
|---------------|-----------|
|-DSTATIC_RUNTIME=1        |link statically to the standard and runtime support libraries (compiler flag /MT)|
|-DCMAKE_BUILD_TYPE=Release|link to the release version of the boost libraries|
|-DCMAKE_INSTALL_PREFIX=C:\.. | folder where to install libraries and headers |
|-DBOOST_ROOT=C:\.. | folder where boost is installed. If cmake is reporting boost not found consider updating cmake. |

Compile and test (command line)

```
cmake --build . --target install --config Release

ctest -C Release
```