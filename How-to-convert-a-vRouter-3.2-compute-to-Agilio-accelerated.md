The following instructions can be used to accelerate a vanilla vRouter 3.2 compute node. It is assumed that the contrail installation packages have already been supplied by Juniper Networks and are present on the compute nodes which are to be accelerated.

## Install SmartNIC drivers
During the orchestration process, manually install Netronome's NFP SmartNIC host drivers and ensure the firmware flashed to the NFP is the correct version. First, ensure SR-IOV is supported and enabled in the kernel:
```
$  vi /etc/default/grub
>> GRUB_CMDLINE_LINUX="intel_iommu=on iommu=pt intremap=on default_hugepagesz=2M hugepagesz=2M hugepages=8196"

$ update-grub; update-grub2
$ reboot
```

Next, extract and install the basic Netronome Agilio CoreNIC drivers onto the compute node
```
$ tar -xvf ns-agilio-vrouter-release_3.1.0.0-***.tgz
$ cd ./ns-agilio-vrouter-release_3.1.0.0-***/

$ dpkg -i nfp-bsp-6000-b0-2017.02*
$ apt-get install -f 
$ dpkg -i ns-agilio-core-nic_0.5-204_all.deb
$ ldconfig
```

Once the drivers are loaded the NFP network device interfaces for each port should be present to the linux operating system
```
$ ip a | grep -i "nfp"
>> nfp_p0 :
>> nfp_p1:
```

## Setup and configure the SmartNIC

Flash the card with the appropriate board-support-package or BSP. The tools to perform this step would have been installed in the previous step(s)
```
$ /opt/netronome/bin/nfp-flash -w /opt/netronome/flash/flash-nic.bin
$ /opt/netronome/bin/nfp-one
$ reboot
```

Make sure that all of the above steps are completed, both the nfp-flash and nfp-one commands MUST be executed, thereafter the node must be power cycled for the flashing procedure to be completed.

For connectivity to be established, media settings may need to be configured on the NFP network interface, see Agilio Basic Firmware Guide for more information. Media/autonegotiation/FEC settings can be changed as follows:
```
$ nfp-media --set-aneg=phy0=S --set-fec=phy0=A
$ nfp-media --set-aneg=phy1=S --set-fec=phy1=A
$ reboot
```

## Configure and test network connectivity

At this stage a static IP can be applied to the network device interface to test connectivity to the cloud's underlay network.
```
$ vi /etc/network/interfaces
>>
auto nfp_p0
iface nfp_p0 inet static
     address <underlay_ip>
```

Then configure the interface and test connectivity with a simple ping test
```
$ ifup nfp_p0
$ ping <underlay_ip2>
```

## Build and patch vRouter

Provision the node as per usual such than an unaccelerated vrouter agent is installed on the node and Netronome's SmartNIC is providing access to the underlay, then proceed with the conversion procedure.
Convert Node
Assuming that the vRouter module installed on the node has been supplied and built by DKMS ($ dkms status includes vRouter modules), apply the following patch which was provided by Netronome's support site:
```
$ patch --merge -p1 -d /usr/src/vrouter-3.2.4.0 < /root/R3.2-offload-enablement.patch
```

Remove and rebuild the DKMS vrouter module
```
$ dkms remove vrouter/3.2.4.0 --all
$ dkms build vrouter/3.2.4.0
$ dkms install vrouter/3.2.4.0
```

Then reload contrail vrouter services
```
$ service contrail-vrouter-agent stop
$ rmmod vrouter
$ depmod -a
$ modprobe vrouter
$ ifup vhost0
$ service contrail-vrouter-agent start
```

Then install the agilio vrouter kernel module, the package is provided through Netronome's support website.
```
$ dpkg -i /<path>/ns-agilio-vrouter_3.1.0.0-500_amd64.deb

```

Finally, patch the startup script ns-vrouter-ctl which controls and manages the accelerated vRouter data path:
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
$ vi /etc/contrail/contrail-vrouter-agent.conf
...
# Physical interface name to which virtual host interface maps to
physical_interface=nfp_p0
```

And point the vrouter-agent to the correct associated MAC address:
```
$ /opt/netronome/bin/ns-vrouter-ctl check mac nfp_p0
>> 00:15:4d:13:7a:1a

vi /etc/contrail/contrail-vrouter-agent.conf
...
# MAC address of device used by dpdk
physical_interface_mac=00:15:4d:13:7a:1a
```

Update the contrail agent's parameters to include the NFP network device:
```
$ sed 's/dev=.*/dev=nfp_p0/g' /etc/contrail/agent_param > /tmp/agent_param.netro
$ mv /tmp/agent_param.netro /etc/contrail/agent_param
```

Then edit the network interfaces file such that bringing up the NFP network device triggers starting the nfp vrouter control module. Note that all vhost0 configurations should already be present from an existing provisioning process:
```
$ vi /etc/network/interfaces
...
iface nfp_p0 inet manual
	pre-up /opt/netronome/bin/ns-vrouter-ctl start
	pre-down /opt/netronome/bin/ns-vrouter-ctl stop

auto vhost0
iface vhost0 inet static
	pre-up ip link show dev nfp_fallback up 2>/dev/null | grep -q .
	pre-up /opt/contrail/bin/if-vhost0
```

Finally, install virtio forwarder to create and provide agnostic virtio network interfaces to created VMs.
```
$ dpkg -i virtio-forwarder_1.1.99.32-1_trusty_amd64.deb
```
For more instructions on the operation of the virtio-forwarder DPDK app, see the official user guide.
