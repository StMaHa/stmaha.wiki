# Network

## Normalize interface name (eth0, eth1, etc.)
Edit /etc/default/grub  
Add 'net.ifnames=0 biosdevname=0' to 'GRUB_CMDLINE_LINUX_DEFAULT'
```
GRUB_CMDLINE_LINUX_DEFAULT="net.ifnames=0 biosdevname=0"
```

# KVM

## Install needed tools
```
apt install virt-manager bridge-utils virt-viewer qemu-kvm libvirt-clients libvirt-daemon-system virtinst libvirt-daemon
apt install lm-sensors lshw smartmontools hdparm
apt install sudo htop rsync
```

## Setup host bridge
Create file: host-bridge.xml
```host-bridge.xml
<network>
  <name>host-bridge</name>
  <forward mode="bridge"/>
  <bridge name="br0"/>
</network>
```
```
virsh net-define host-bridge.xml
virsh net-start host-bridge
virsh net-autostart host-bridge
```

## Configure network interface
Edit /etc/network/interfaces
```
auto eth0
iface eth0 inet manual

auto br0
iface br0 inet manual
        bridge-ports eth0
        bridge-stp off
        bridge-fd 0
        network 192.168.178.0
        bridge_maxwait 0
```

## Set CPU quota and weight
* machine.slice -> virtual machines
* system.slice -> host system
```
sudo systemctl set-property machine.slice CPUQuota=90%
sudo systemctl set-property system.slice CPUWeight=1000
sudo systemctl daemon-reload
sudo systemctl restart machine.slice
sudo systemctl status machine.slice

```
Verify
```
systemctl show machine.slice -p CPUQuotaPerSecUSec
systemctl status machine.slice
cat qqmachine.slice.d/50-CPUQuota.conf

systemctl status system.slice
cat /etc/systemd/system.control/system.slice.d/50-CPUWeight.conf
```

## Restore virtual machines
```
virsh define home-web.xml
virsh define home-server.xml
virsh start home-web.xml
virsh start home-server.xml

virsh define home-cloud.xml
virsh define home-nas3.xml
virsh start home-cloud.xml
virsh start home-nas3.xml

virsh list
# or
virsh list --all

# shutdown virtual machine
virsh shutdown home-web
```
## Upgrade Debian
### Upgrade Bookworm to Trixie
Bookworm must be actual
```
apt update && apt dist-upgrade
apt clean
apt autoremove
```

Upgrade to Trixie
```
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list
find /etc/apt/sources.list.d -name "*.list" -exec sed -i 's/bookworm/trixie/g' {} \;

apt update

apt upgrade --without-new-pkgs
apt full-upgrade

apt autoremove
apt autoclean
reboot
```

Verify
```
cat /etc/os-release
uname -a

apt update
```

Change to new Debian Sources
```
apt modernize-sources
```

