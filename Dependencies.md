This page describes the dependencies of open-license-manager and the supported build environments.

Dependencies varies with the environment, if you're building the library for the first time we suggest you download or set up one of the supported environments to be sure not to incur in dependency/compiler errors (you can use virtual machines , docker or lxc/lxd technologies).

The library is composed by two modules: a license generator `lcc` executable, that also works as a project configuration tool, and the open-license-manager C++ library itself `licensecc` (the part you have to integrate in your application).
 
#open-license-manager licensecc dependencies
These are the dependencies of the library you have to link to your code. We try to keep them at a minimum. N.B. boost is always optional and it's never linked to your application.
The library compiles 
| Operating System               | Openssl    | Zlib                        | Boost<sup>2</sup>   |
|--------------------------------|:----------:|:---------------------------:|:-------------------:| 
| Ubuntu 18.04     | :heavy_check_mark: v1.1.1| :question: if req.by openssl| optional(test) 1.65 |
| Ubuntu 16.04     | :heavy_check_mark: v1.0.2| :question: if req.by openssl| optional(test)      |
| Centos 7         | :heavy_check_mark: v1.0.2| :question: if req.by openssl| otpional(test) 1.53 |
| Centos 8         | :heavy_check_mark: compile from source|                | otpional(test) 1.61 |
| Ubuntu 18.04-cross compile for Win|recommended<sup>1</sup>|               | optional(test) 1.71 |
| Windows MSVC 2017| optional<sup>1</sup>     |                             | optional(test) 1.71 |
| Windows MinGW    | optional<sup>1</sup>     |                             | optional(test) 1.71 |

Notes:
<sup>1</sup> If you plan to run the windows executable under Linux with wine it is necessary to use OpenSSL.
<sup>2</sup> Boost components required `unit_test_framework`,`system`,`filesystem`

#license generator dependencies
| Operating System               | Openssl      | Zlib                       | Boost<sup>3</sup>       |
|--------------------------------|:------------:|:--------------------------:|:-----------------------:| 
| Ubuntu 18.04        |:heavy_check_mark: v1.1.1|:question: if req.by openssl|:heavy_check_mark: 1.65  |
| Ubuntu 16.04        |:heavy_check_mark: v1.0.2|:question: if req.by openssl|:heavy_check_mark:       |
| Centos 7            |:heavy_check_mark: v1.0.2|:question: if req.by openssl| :heavy_check_mark: 1.53 |
| Centos 8            | :heavy_check_mark: compile from source|              | :heavy_check_mark: 1.61 |
| Ubuntu 18.04-cross compile for Win|:heavy_check_mark:|                     | :heavy_check_mark: 1.71 |
| Windows MSVC 2017/2019| otpional<sup>1</sup>|                              | :heavy_check_mark: 1.71 |
| Windows MinGW         | optional<sup>1</sup>|                              | :heavy_check_mark: 1.71 |
