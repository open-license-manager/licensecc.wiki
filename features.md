# General features:

|                       | Windows BareToMetal | Linux BareToMetal | Linux container (lxc/docker) |Virtual Machine |
|---------------------- |:-------:|:-------:|:-------:|:-------:|
| License issue<sup>[1]</sup> | _&alpha;_  |  _&alpha;_ | ?       | _&alpha;_  |
| Licensed sw versions  | Planned  |  Planned | Planned | Planned |
| Licensed sw features      | _Planned_  |  _Planned_ | _Planned_       | _Planned_  |
| Manage licenses       | Planned | Planned | Planned | Planned |
| Easy Customizable limits   | Planned | Planned | Planned | Planned |
| Java bindings         | Planned | Planned | Planned | Planned |
| Floating licenses     | Planned | Planned | Planned | Planned |


## License issue
Issue a license for a given licensed software.  

<sup>1</sup>: Currently is a bit cumbersome activity and it's easy to loose the private key associated to a client. 
A large rearrangement of the project is planned. This will the licensing issue [#42](https://github.com/open-license-manager/open-license-manager/issues/42)

## License spans multiple software versions
A licensed software may declare a version (eg 1.0.0). A license may span multiple releases of the software e.g. allow version 1.1.1 but not 2.0.0.

## Licensed software features
A licensed software may be composed by many features (functions) each one activable independently. Licensing system tells the licensed software which features are enabled, and which features are disabled.
 
## License Management
It is necessary to keep track of the licenses that have been issued, of the clients, and their pc identifier. 
A web application is planned that will provide integration with payment systems to allow licensed software customers to buy licenses.

## Customizable execution limits
It should be easy to add and implement your own "execution limit": that is require/forbid some feature in the application execution environment.

## Java bindings
The application should support bindings to java language. This is especially challenging on the api side.
Since the api is public, and the library is packaged as a separate dll/so everybody can compile a version of it 
always returning LICENSE_OK. 

## Floating licenses
Limit the execution of the licensed software to a certain number of instances per license. 
This can be done in multiple ways:
	* without a central server, using broadcast or scanning the local network to find peers.
	* with a central server installed in the client's network. 
	* with a central server on internet.

Status of this implementation is tracked in [issue #4](https://github.com/open-license-manager/open-license-manager/issues/4)

# Implemented/Planned execution limits
Open License Manager can limit execution of licensed software based on some criteria, called "execution limits".
Depending on the execution environment some criteria may not be applicable:

| | Windows BareToMetal | Linux BareToMetal | Linux container (lxc/docker) |Virtual Machine |
|----------------|:------------------:|:------------------:|:------------------:|:------------------:|
| date           | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| disk label     | :heavy_check_mark: | :heavy_check_mark: | :x:<sup>1</sup>    | :heavy_check_mark: |
| disk id        | :heavy_check_mark: | :heavy_check_mark: | :x:<sup>1</sup>    | :heavy_check_mark: |
| ip address     | :heavy_check_mark: | :heavy_check_mark: | :interrobang:      | :heavy_check_mark: |
| mac address    | :heavy_check_mark: | :heavy_check_mark: | :interrobang:      | :heavy_check_mark: |
| cpu number     | Planned            | Planned            | Planned            | Planned            |
| process memory | Planned            | Planned            | Planned            | Planned            |
| machine memory | Planned            | Planned            | Planned            | Planned            |
| virtualization type | Planned | Planned | Planned | Planned |
| concurrent execution | Planned | Planned | Planned | Planned |

## Date
This is the most common limit set on a license, allow the software to expire after the defined date.

## Disk label/Disk id
It is possible to limit the execution to a computer that has a certain disk connected.
This kind of limitation doesn't make sense in linux containerized environments.

## Cpu Number/Machine memory
Allow to restrict the execution only to a machine with the specified amount of cpu or memory or less. This is useful in virtualized environments, to create a licensed software demo version with limited performaces or with limited scalability.

Status of this implementation is tracked in [issue #4](https://github.com/open-license-manager/open-license-manager/issues/4)

## Virtualization type
Allow the execution of the licensed software only on some type of hardware or virtualized environment eg. only bare to metal, only in virtual machine, only in docker.
