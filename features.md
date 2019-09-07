# General features:

|                       | Windows BareToMetal | Linux BareToMetal | Linux container (lxc/docker) |Virtual Machine |
|---------------------- |:-------:|:-------:|:-------:|:-------:|
| License issue         | \alpha  |  \alpha | ?       | \alpha  |
| Mutiple product versions | \alpha  |  \alpha | ?    | \alpha  |
| product features      | \alpha  |  \alpha | ?       | \alpha  |
| Manage licenses       | Planned | Planned | Planned | Planned |
| Customizable limits   | Planned | Planned | Planned | Planned |
| Java bindings         | Planned | Planned | Planned | Planned |
| Floating licenses     | Planned | Planned | Planned | Planned |


# Execution limits
Limit execution of licensed software based on:

| | Windows BareToMetal | Linux BareToMetal | Linux container (lxc/docker) |Virtual Machine |
|----------------|:------------------:|:------------------:|:------------------:|:------------------:|
| date           | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| disk label     | :heavy_check_mark: | :heavy_check_mark: | :x:<sup>1</sup>    | :heavy_check_mark: |
| disk id        | :heavy_check_mark: | :heavy_check_mark: | :x:<sup>1</sup>    | :heavy_check_mark: |
| ip address     | :heavy_check_mark: | :heavy_check_mark: | :interrobang:      | :heavy_check_mark: |
| mac address    | :heavy_check_mark: | :heavy_check_mark: | :interrobang:      | :heavy_check_mark: |
| cpu number     | Planned            | Planned            | Planned            | Planned            |
| process memory | Planned            | Planned            | Planned            | Planned            |
| machine memory | Planned | Planned | Planned | Planned |
| virtualization type | Planned | Planned | Planned | Planned |
| concurrent execution | Planned | Planned | Planned | Planned |

## Date
This is the most common limit set on a license, allow the software to expire after the defined date.

## Disk label/Disk id
This kind of limitation doesn't make sense in linux containerized environments.

## Cpu Number/Machine memory
Allow to restrict the execution only to a machine with the specified amount of cpu or memory.

## Virtualization type
Allow the execution of the licensed software only on some type of hardware or virtualized environment eg. only bare to metal, only in virtual machine, only in docker.
