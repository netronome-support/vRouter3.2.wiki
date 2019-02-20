The following instructions can be used to accelerate a vanilla vRouter 3.2 compute node once it has been added to an un-accelerated cluster. It is assumed that all the Contrail installation packages have already been supplied by Juniper Networks and are present on the compute nodes which are to be accelerated. This installation process is designed for systems running Ubuntu 16.04 with Kernel 4.14.67, compatible with Contrail R3.2.4.0.
## Install depends
```
# apt-get install -y build-essential dkms libjansson4 libftdi1 python
```
## Install SmartNIC drivers
During the orchestration process, manually install Netronome's NFP SmartNIC host drivers and ensure the firmware flashed to the NFP is the correct version. First, ensure SR-IOV is supported and enabled in the kernel:
```
# cat /proc/cmdline
>> BOOT_IMAGE= ... intel_iommu=on iommu=pt intremap=on ...
#  vi /etc/default/grub
>> GRUB_CMDLINE_LINUX="intel_iommu=on iommu=pt intremap=on default_hugepagesz=2M hugepagesz=2M hugepages=8196"

# update-grub; update-grub2
# reboot
```
_Note that SRIOV must also be enabled in the system bios. See your motherboard manufacturer's user guide for more details..._

Next, extract and install the basic Netronome Agilio CoreNIC drivers onto the compute node.
_All netronome vRouter software packages are distributed in the ns-agilio-vrouter-release_3.2.4.0-***.tgz_
```
# tar -xvf ns-agilio-vrouter-release_3.2.4.0-***.tgz
# cd ./ns-agilio-vrouter-release_3.2.4.0-***/

First, install the Board-Support-Package tools
# dpkg -i nfp-bsp-6000-b0*

Then install the Out-Of-Tree Driver
# dpkg -i agilio-nfp-driver-dkms*

Finally install basic NIC firmware and apply naming rules
# dpkg -i agilio-nic-firmware*
# ./udev-rules.sh
# ldconfig
```

Once the drivers are loaded the NFP network device interfaces for each port should be present in the linux operating system
```
# ip a | grep -i "nfp"
>> nfp_p0:
>> nfp_p1:
```
If NFP network interfaces are not visible, ensure the NFP network driver module is loaded; ``lsmod | grep nfp``.
## Setup and configure the SmartNIC

Flash the card with the appropriate board-support-package (BSP). The tools to perform this step would have been installed in the previous step(s)
```
# rmmod nfp
# modprobe nfp nfp_pf_netdev=0 nfp_dev_cpp=1
# /opt/netronome/bin/nfp-flash -w /opt/netronome/flash/flash-nic.bin
# /opt/netronome/bin/nfp-one
# reboot
```

Make sure that all of the above steps are completed, both the nfp-flash and nfp-one commands MUST be executed, thereafter the node must be power cycled for the flashing procedure to be completed.

**_The following media settings are only applicable to 2x25G Agilio SmartNICs_**

For connectivity to be established, media settings may need to be configured on the NFP network interface; see [Agilio Basic Firmware Guide for more information](https://help.netronome.com/support/solutions/articles/36000049975-basic-firmware-user-guide). Media/autonegotiation and FEC settings for an NFP interface can be changed as follows:
```
# rmmod nfp
# modprobe nfp nfp_pf_netdev=0 nfp_dev_cpp=1
# nfp-media --set-aneg=phy0=S --set-fec=phy0=A
# nfp-media --set-aneg=phy1=S --set-fec=phy1=A
# reboot
```
_Changing any media setting requires a power cycle._
## Configure and test network connectivity

At this stage a static IP can be applied to the network device interface to test connectivity to the cloud's underlay network.
```
# vi /etc/network/interfaces
>>
auto nfp_p0
iface nfp_p0 inet static
     address <underlay_ip>
```
Where ``<underlay_ip>`` is the underlay subnet's static IP intended for the interface. Otherwise a DHCP server can be used if one is present on the underlay network. 
Then bring the network interface up and test connectivity with a simple ping test
```
# ifup nfp_p0
# ping <underlay_ip2>
```

## Build and patch vRouter
Once the compute nodes have underlay connectivity they can be provisioned in the usual way such that an unaccelerated vrouter agent is installed on the node. The Netronome's SmartNIC is therefore providing access to the cloud's underlay network. Next, proceed with the outlined conversion procedure.
### Convert Node
Assuming that the vRouter module installed on the node has been supplied and built by DKMS (``# dkms status`` includes relevant vRouter modules) apply the following patch provided by Netronome's support site:
```
# patch --merge -p1 -d /usr/src/vrouter-3.2.4.0 < /root/R3.2-offload-enablement.patch
```

Remove and rebuild the DKMS vrouter module
```
# dkms remove vrouter/3.2.4.0 --all
# dkms build vrouter/3.2.4.0
# dkms install vrouter/3.2.4.0
# depmod -a
```

Then reload contrail vrouter services
```
# service contrail-vrouter-agent stop
# rmmod vrouter
# modprobe vrouter
# ifup vhost0
# service contrail-vrouter-agent start
```

Then install the agilio vrouter kernel module, the package is provided through Netronome's support website.
```
# dpkg -i /ns-agilio-vrouter-release_3.2.4.0-500/ns-agilio-vrouter*
```

Finally, patch the startup script ```/opt/netronome/bin/ns-vrouter-ctl``` which controls and manages the accelerated vRouter data path:
```
diff --git a/ns-vrouter-ctl b/ns-vrouter-ctl
index 8c95d27..e958919 100755
--- a/ns-vrouter-ctl
+++ b/ns-vrouter-ctl
@@ -1006,7 +1006,7 @@ if [ "$NS_VROUTER_INSMOD_FORCE" == "false" ]; then
 fi
 
 if [ "$NS_CONTRAIL_VROUTER_INSMOD_FORCE" == "false" ]; then
-	contrail_vrouter_kmod=/lib/modules/$(uname -r)/extra/net/vrouter/vrouter.ko
+	contrail_vrouter_kmod=/lib/modules/$(uname -r)/updates/dkms/vrouter.ko
 fi
```

 ### Check that all required files are present.

Update configs for contrail-vrouter-agent:
```
# vi /etc/contrail/contrail-vrouter-agent.conf
...
# Physical interface name to which virtual host interface maps to
physical_interface=nfp_p0
```

And point the vrouter-agent to the correct associated MAC address:
```
# /opt/netronome/bin/ns-vrouter-ctl check mac nfp_p0
>> 00:15:4d:13:7a:1a

# vi /etc/contrail/contrail-vrouter-agent.conf
...
>> #MAC address of device used by dpdk
physical_interface_mac=00:15:4d:13:7a:1a
```

Update the contrail agent's parameters to include the NFP network device:
```
# sed 's/dev=.*/dev=nfp_p0/g' /etc/contrail/agent_param > /tmp/agent_param.netro
# mv /tmp/agent_param.netro /etc/contrail/agent_param
```

Then edit the network interfaces file such that bringing up the NFP network device triggers starting the nfp vrouter control module. Note that all vhost0 configurations should already be present from an existing provisioning process:
```
# vi /etc/network/interfaces
...
iface nfp_p0 inet manual
	pre-up /opt/netronome/bin/ns-vrouter-ctl start
	pre-down /opt/netronome/bin/ns-vrouter-ctl stop

auto vhost0
iface vhost0 inet static
	pre-up ip link show dev nfp_fallback up 2>/dev/null | grep -q .
	pre-up /opt/contrail/bin/if-vhost0
```
### Install Virtio-Forwarder
Virtio-forwarder is a DPDK user-space app and as such, requires DPDK to be installed on the respective compute nodes. Installing virtio-forwarder using the package manager will result in DPDK being installed as well. Add the Netronome repository to your package manager and install virtio-forwarder to create and provide agnostic express-virtio network interfaces for created VMs:
```
# add-apt-repository ppa:netronome/virtio-forwarder
# apt-get update
# apt-get install virtio-forwarder
```
Note that virtio-Forwarder requires configuration of 2M hugepages with a minimum of 1375 hugepages. For more instructions on the operation of the virtio-forwarder user-space app, see the [official user guide](https://help.netronome.com/support/solutions/articles/36000049975-basic-firmware-user-guide#using-virtio-forwarder).

Configurations for virtio-forwarder can be set in ``/etc/default/virtio-forwarder``, more details on such configurations and CPU pinnings can be found on the (virtio-forwarder documentation page)[https://virtio-forwarder.readthedocs.io/en/latest/README.html#daemon-configuration].
## Starting VMs with Virtio-Forwarder
### Bind VFs to VFIO-PCI driver
All SRIOV virtual-function interfaces to be used by the virtio-forwarder must first be bound to the ``vfio-pci`` driver. First load the driver:
```
# modprobe vfio-pci
```
Then unbind the target SRIOV interface from ``nfp_netvf`` driver and bind it to ``vfio-pci``:
```
Unbind
# echo ${INTERFACE_PCI} > /sys/bus/pci/devices/${INTERFACE_PCI}/driver/unbind  
  
Rebind  
# echo vfio-pci > /sys/bus/pci/devices/${INTERFACE_PCI}/driver_override  
# echo vfio-pci > /sys/bus/pci/drivers/vfio-pci/bind
```
### Start Virtio-Forwarder in Client Mode
Virtio-forwarder should be run in client mode in the context of Contrail vRouter. This lets created VMs make requests to control sockets from the virtio-forwarder application. Ensure virtio-forwarder is configured to run in cleint mode which allows the app to dynamically create host-sockets for the VMs to connect to:
```
# vi /etc/default/virtioforwarder
...
>>> # Non-blank enables vhostuser client mode (default: server mode)
VIRTIOFWD_VHOST_CLIENT=client
```
The virtio-forwarder application service can be configured to start during boot time:
```
# systemctl enable virtio-forwarder
```
To manually start the service after installation, run:
```
# systemctl start virtio-forwarder
```
### Plugging SRIOV VFs into Virtio-Forwarder
First modify socket permissions to give qemu-kvm access to the virtio-forwarder sockets:
```
# chown -R libvirt-qemu:kvm /tmp/virtio-forwarder/
```
Then, dynamically map the PCI address of each VF to virtio-forwarder as follows:
```
# /usr/lib/virtio-forwarder/virtioforwarder_port_control.py add --virtio-id <relay_no> --pci-addr <vf_pci_addr>
>> status: OK
```
Where ``<vf_pci_addr>`` is the PCI address for the SRIOV VF to be added to the virtio-forwarder relay. The ``<relay_no>`` is the relay which the VF is to be plugged into, if the relay does not exist then virtio-forwarder will dynamically create one and a corresponding socket for that relay which a VM will interface with.  Each SRIOV VF added to virtio-forwarder will require it's own unique relay number.

_Note: the above commands hook into the patched vrouter_port_control script._

Check the interface has been correctly added to virtio-forwarder by running:
```
# /usr/lib/virtio-forwarder/virtioforwarder_stats.py --include-inactive | grep DPDK_ADDED
>> relay_<relay_no>.vf_to_vm.internal_state=DPDK_ADDED
```
And lastly, remove an unwanted VF from a relay with the following command:
```
# /usr/lib/virtio-forwarder/virtioforwarder_port_control.py remove --virtio-id <relay_no> --pci-addr <vf_pci_addr>
>> status: OK
```
When using virtio-forwarder in client mode you may need to manually create a socket using the following command:
```
virtioforwarder_port_control.py add_sock \
--vhost-path=</path/to/vhostuser.sock> --pci-addr=<PCI_ADDR> 
```
The same socket path should be specified when creating a new VM.
### Configuring a VM with XVIO Interfaces
To create a VM with express-virtio interfaces (XVIO), make sure the VM has backing memory enabled, 2M is sufficient:
```
<memoryBacking>
<hugepages>
    <page size='2048' unit='KiB' nodeset='0'/>
</hugepages>
</memoryBacking>
```
Then attach a vhost-user network interface to the VM with the specified ``mode=client`` and a source specifying the appropriate socket for the intended relay:
```
<interface type='vhostuser'>
  <mac address='52:54:00:bf:e3:ae'/>
  <source type='unix' path='/tmp/virtio-forwarder<relay_no>.sock' mode='client'/>
  <model type='virtio'/>
  <driver queues='<queues>'/>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x0'/>
</interface>
```
Where ```<queues>``` is the number of specified queues the network interface can have. This must be less than or equal to the number of vCPUs allocated to that VM.

Log outputs for virtio-forwarder are sent to ``/var/log/syslog`` for debugging. The official (virtio-forwarder documentation)[https://virtio-forwarder.readthedocs.io/en/latest/] provides thorough details on the topic.