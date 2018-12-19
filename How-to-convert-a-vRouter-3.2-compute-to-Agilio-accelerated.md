The following instructions can be used to accelerate a vanilla vRouter 3.2 compute node once it has been added to an un-accelerated cluster. It is assumed that all the Contrail installation packages have already been supplied by Juniper Networks and are present on the compute nodes which are to be accelerated.

## Install SmartNIC drivers
During the orchestration process, manually install Netronome's NFP SmartNIC host drivers and ensure the firmware flashed to the NFP is the correct version. First, ensure SR-IOV is supported and enabled in the kernel:
```
#  vi /etc/default/grub
>> GRUB_CMDLINE_LINUX="intel_iommu=on iommu=pt intremap=on default_hugepagesz=2M hugepagesz=2M hugepages=8196"

# update-grub; update-grub2
# reboot
```
_Note that SRIOV must also be enabled in the system bios._

Next, extract and install the basic Netronome Agilio CoreNIC drivers onto the compute node:
```
All netronome vRouter software packages are distributed in the following archive:
# tar -xvf ns-agilio-vrouter-release_3.1.0.0-***.tgz
# cd ./ns-agilio-vrouter-release_3.1.0.0-***/

# dpkg -i nfp-bsp-6000-b0-2017.02*
# apt-get install -f 
# dpkg -i ns-agilio-core-nic_0.5-204_all.deb
# ldconfig
```

Once the drivers are loaded the NFP network device interfaces for each port should be present to the linux operating system
```
# ip a | grep -i "nfp"
>> nfp_p0:
>> nfp_p1:
```
_If NFP network interfaces are not visible, ensure the NFP network driver module is loaded; ``lsmod | grep nfp``.
## Setup and configure the SmartNIC

Flash the card with the appropriate board-support-package or BSP. The tools to perform this step would have been installed in the previous step(s)
```
# /opt/netronome/bin/nfp-flash -w /opt/netronome/flash/flash-nic.bin
# /opt/netronome/bin/nfp-one
# reboot
```

Make sure that all of the above steps are completed, both the nfp-flash and nfp-one commands MUST be executed, thereafter the node must be power cycled for the flashing procedure to be completed.

For connectivity to be established, media settings may need to be configured on the NFP network interface; see [Agilio Basic Firmware Guide for more information](https://help.netronome.com/support/solutions/articles/36000049975-basic-firmware-user-guide). Media/autonegotiation and FEC settings for an NFP interface can be changed as follows:
```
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
```

Then reload contrail vrouter services
```
# service contrail-vrouter-agent stop
# rmmod vrouter
# depmod -a
# modprobe vrouter
# ifup vhost0
# service contrail-vrouter-agent start
```

Then install the agilio vrouter kernel module, the package is provided through Netronome's support website.
```
# dpkg -i /<path>/ns-agilio-vrouter_3.1.0.0-500_amd64.deb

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
Virtio-forwarder is a DPDK user-space app and as such, requires DPDK to be installed on the respective compute nodes:
```
First install pre-reqs:
# apt-get -y install gcc libnuma-dev make

Download and extract DPDK resources:
# cd /usr/src/
# wget http://fast.dpdk.org/rel/dpdk-17.11.tar.xz
# tar xf dpdk-17.11.tar.xz
# export DPDK_DIR=/usr/src/dpdk-17.11
# cd $DPDK_DIR
```
Then configure and install DPDK, here DPDK-17.11 is used:
```
# export DPDK_TARGET=x86_64-native-linuxapp-gcc
# export DPDK_BUILD=$DPDK_DIR/$DPDK_TARGET
# make install T=$DPDK_TARGET DESTDIR=install
```
Finally, install virtio-forwarder to create and provide agnostic express-virtio network interfaces for created VMs:
```
# add-apt-repository ppa:netronome/virtio-forwarder
# apt-get update
# apt-get install virtio-forwarder
```
Note that virtio-Forwarder requires configuration of either 1G or 2M hugepages. For more instructions on the operation of the virtio-forwarder user-space app, see the [official user guide](https://help.netronome.com/support/solutions/articles/36000049975-basic-firmware-user-guide#using-virtio-forwarder).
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
### Start Virtio-Forwarder in Server Mode
Virtio-forwarder should be run in server mode in the context of Contrail vRouter. Ensure virtio-forwarder is configured to run in server mode which allows the app to dynamically create host-sockets for the VMs to connect to:
```
# vi /etc/default/virtioforwarder
...
>>> # Non-blank enables vhostuser client mode (default: server mode)
VIRTIOFWD_VHOST_CLIENT=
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

Check the interface has been correctly added to virtio-forwarder by running:
```
# /usr/lib/virtio-forwarder/virtioforwarder_stats.py --include-inactive | grep DPDK_ADDED
>> relay_1.vf_to_vm.internal_state=DPDK_ADDED
```
And lastly, remove an unwanted VF from a relay with the following command:
```
# /usr/lib/virtio-forwarder/virtioforwarder_port_control.py remove --virtio-id 1 --pci-addr 02:08.0
>> status: OK
```
### Configuring a VM with XVIO Interfaces
To create a VM with express-virtio interfaces (XVIO), make sure the VM has backing memory enabled, 1G or 2M is sufficient:
```
<memoryBacking>
<hugepages>
    <page size='1048576' unit='KiB' nodeset='0'/>
</hugepages>
</memoryBacking>
```
Then attach a vhost-user network interface to the VM with a source specifying the appropriate socket from the intended relay:
```
<devices>
<interface type='vhostuser'>
    <mac address='1e:a3:32:f8:3e:83'/>
    <source type='unix' path='/tmp/virtio-forwarder/virtio-forwarder<relay_no>.sock' mode='client'/>
    <model type='virtio'/>
    <alias name='net1'/>
    <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x0'/>
</interface>
</devices>
```
Log outputs for virtio-forwarder are sent to ``/var/log/syslog`` for debugging. The official (virtio-forwarder documentation)[https://virtio-forwarder.readthedocs.io/en/latest/] provides thorough details on the topic.