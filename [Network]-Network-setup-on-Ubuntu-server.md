# Network setup of Ubuntu Server
Sources:
 - https://netplan.readthedocs.io/en/latest/examples/ 
 - https://askubuntu.com/questions/1243500/linux-ubuntu-server-20-04-lts-network-unreachable
 - https://askubuntu.com/questions/953263/ubuntu-server-not-accepting-ssh-connection

Ubuntu server might have been wrongly configured, if both wireless and ethernet is configured to access and configured.

## Ethernet is not accessing (ETH down)
Explicitly setup interface, to bring it up (use eth0 for Ethernet port, may vary by system):
```bash
ifconfig eth0 up
```

### Making interface setup permanent
The previous command is not permanent. On a fresh Ubuntu server installation, the following file __/etc/netplan/50_cloud.yaml__ (or something like that) should contain the following tags:
```yaml
network:
  ...
  ethernets:
    eth0:
      dhcp4: true
      dhcp6: true
  ...
```
Then applay the netplan:
```
sudo netplan apply
```
Then reboot the system (_sudo reboot_), and ensure that the output of _ifconfig_ outputs a given IP address.