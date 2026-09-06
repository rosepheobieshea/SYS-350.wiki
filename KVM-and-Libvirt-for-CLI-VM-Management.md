# KVM and Libvirt Installation
## Update package index and install KVM packages: 
```
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager cockpit cockpit-machines
```

## Add user to the libvirt and KVM group:
```
sudo usermod -aG libvirt <username>
sudo usermod -aG kvm <username>
```
 
## Verify Installation: 
* Check that kernel modules loaded: \
`virsh list --all`
`lsmod | grep kvm` 
* Check processor virtualization support: \
`grep -E 'vmx|svm' /proc/cpuinfo | head -5` 
* Check for hardware acceleration support: \
`kvm-ok` -> This should return: `INFO: /dev/kvm exists \ KVM acceleration can be used`
* Hardware validation check: \
`sudo virt-host-validate`

## Enable Nested Virtualization
For setups where the VM is running within another hypervisor, e.g. an Ubuntu Server VM running on a cloud hosted server.
* Check current status of nested virtualization: \
`cat /sys/module/kvm_intel/parameters/nested` -> *N = Disabled and Y = Enabled*
* Enable nested virtualization temporarily:
```
sudo modprobe -r kvm_intel
sudo modprobe kvm_intel nested=1
```
* Make it stick: \
`echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/kvm-intel.conf`

# virsh Commands
Virsh is the CLI frontend to talk to libvirt and allows you to create, manage, and workwith VMs.
## Basic Commands
* List all VMs, running and stopeed: \
`virsh list --all`
* Start a VM \
`virsh start ubuntu-server`
* ACPI Shutdown: \
`virsh shutdown ubuntu-server`
* Force Stop: \
`virsh destroy ubuntu-server`
* Pause VM, save active state to memory: \
`virsh suspend ubuntu-server`
* Resume VM \
`virsh resume ubuntu-server`

## New VM Installation Commands
* Necessary virt-install flags:
```
virt-install 
--name vm-name 
--ram 2048 
--vcpus 2 
--disk path=/var/lib/libvirt/images/vm-name.qcow2,size=20 
--cdrom /path/to/install.iso
--os-variant <os> 
--network bridge=virbr0 
--graphics vnc,listen=0.0.0.0 
--boot uefi
```
**Note:** After install commands is run, a graphical console for the guest operating system may be reached at the host's ip address on port 9090