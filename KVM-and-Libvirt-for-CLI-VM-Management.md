# KVM and Libvirt Installation
1. Update package index and install KVM packages: 
```
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager cockpit cockpit-machines
```

2. Add user to the libvirt and KVM group:
```
sudo usermod -aG libvirt <username>
sudo usermod -aG kvm <username>
```
 
3. Verify Installation: \
`virsh list --all`

4. Verify installation succeeded: 
* Check that kernel modules loaded: \
`lsmod | grep kvm` 
* Check processor virtualization support: \
`grep -E 'vmx|svm' /proc/cpuinfo | head -5` 
* Check for hardware acceleration support: \
`kvm-ok` -> This should return: `INFO: /dev/kvm exists \ KVM acceleration can be used`
* Hardware validation check: \
`sudo virt-host-validate`

5. Enable nested virtualization for setups where the VM is running within another hypervisor, e.g. an Ubuntu Server VM running on a cloud hosted server.
* Check current status of nested virtualization: \
`cat /sys/module/kvm_intel/parameters/nested` -> *N = Disabled and Y = Enabled*
* Enable nested virtualization temporarily:
```
sudo modprobe -r kvm_intel
sudo modprobe kvm_intel nested=1
```
* Make it stick: \
`echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/kvm-intel.conf`

