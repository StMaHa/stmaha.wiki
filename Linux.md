# Network

## Normalize interface name (eth0, eth1, etc.)
Edit /etc/default/grub  
Add 'net.ifnames=0 biosdevname=0' to 'GRUB_CMDLINE_LINUX_DEFAULT'
```
GRUB_CMDLINE_LINUX_DEFAULT="net.ifnames=0 biosdevname=0"
```