ZFSBootMenu, being kexec-based, can sometimes leave hardware in an unusable state after a `kexec`. Edit this page and copy the template from the comments to note any specific problem hardware and the solution.
<!--
### Hardware
#### Symptoms
describe how to detect the problem
#### Solution
describe how to resolve the issue
-->
### HP Omen 16 2022
#### Symptoms
Non-functional touchpad, this log entry:
```
kernel: i2c_designware AMDI0010:03: Unknown Synopsys component type: 0xffffffff
```
#### Solution
For compiled-in driver:<br>
Append `initcall_blacklist=dw_i2c_init_driver,dw_i2c_driver_init` to the ZFSBootMenu kernel command line. <br>
For the driver as module: <br>
Blacklist the module in ZFSBootMenu via `i2c_designware_pci.blacklist=yes`