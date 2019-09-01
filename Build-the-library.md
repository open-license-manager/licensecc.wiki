# Build and Install

This page describes how to build the library. It's a good starting point if you want to start explore and see if it fits your needs.

## Supported environments:

### Automated tests
The following environments are included in automated tests carried out every commit. 
 * [Ubuntu](#Ubuntu)
   * 16.04
   * 18.04 (bionic) c++ 7.4.0, cmake 3.10.2, boost 1.65, openssl 1.1.1, zlib1g 1:1.2.11

### Manual testing/support status unknown
Open License Manager is reported to work also in the following environments, although they are maintained manually.
 * CentOS 7
 * Windows 7/10 MSVC 2015

## Ubuntu
Supported Ubuntu distributions are 18.04 (Bionic Beaver) and 16.04 (Xenial)

Install prerequisites:
```console
sudo apt-get install cmake valgrind libssl-dev zlib1g-dev libboost-test-dev libboost-filesystem-dev \
     libboost-iostreams-dev libboost-program-options-dev libboost-system-dev libboost-thread-dev \
     libboost-date-time-dev build-essential
```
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

## Other linux
* gcc => 4.8, cmake => 2.7.11
* zlib, openssl => 1.0.1 installed.
* Boost > 1.55

Optional prerequisites:
* Dbus (if you want to enable dbus generated identifiers) 
* Doxygen
