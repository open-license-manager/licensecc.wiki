
This page describes how to build the library. It's a good starting point if you want to start explore.

# Supported environments:

## Automated tests
The following environments are included in automated tests carried out every commit. 
 * [Ubuntu](#ubuntu)
   * 16.04
   * 18.04 (bionic) c++ 7.4.0, cmake 3.10.2, boost 1.65, openssl 1.1.1, zlib1g 1:1.2.11
 * [CentOS 7](centos7) in Docker container: c++ 4.8.5, cmake 2.8.12, boost 1.53, openssl 1.0.2, zlib 1.2.7
    
## Manual testing/support status unknown
Open License Manager is reported to work also in the following environments, although they are maintained manually.

 * Windows 7/10 MSVC 2015
 * Ubuntu 19.04 (used for developments)
 * Windows mingw xxx?
 
# Install prerequisites

## Ubuntu
Supported Ubuntu distributions are 18.04 (Bionic Beaver) and 16.04 (Xenial)

Install prerequisites:
```console
sudo apt-get install cmake valgrind libssl-dev zlib1g-dev libboost-test-dev libboost-filesystem-dev \
     libboost-iostreams-dev libboost-program-options-dev libboost-system-dev libboost-thread-dev \
     libboost-date-time-dev build-essential
```

## CentOS7

Install prerequisites:

```console
yum -y update && yum -y install cmake boost boost-devel boost-static openssl openssl-devel gcc-c++ valgrind valgrind-devel glibc-static
```
## Prerequisites - Other linux
Open License Manager should compile on any recent (2019) linux distribution. Centos 7 is the one oldest we keep compatibilty with. 

Minimum prerequisites
* gcc => 4.8, cmake => 2.8.12
* zlib, openssl => 1.0.2 
* Boost => 1.53

Optional prerequisites:
* Dbus (if you want to enable dbus generated identifiers) 
* Doxygen


# Download and compile (Linux)
Download:
```console
git clone https://github.com/open-license-manager/open-license-manager.git
```
Configure:
```console
cd open-license-manager/
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=../install
```
Compile:
```console
make
make install
```
