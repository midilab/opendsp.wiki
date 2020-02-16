
# Network Access

There are 3 main network services for you to interact with OpenDSP:  
  
- SSH
- VNC
- Samba File Share

Some networks with DHCP integrated with DNS services can act as DDNS to dinamicly setup the correct ip address grabbed by opendsp to respond to the host name opendsp.
  
$ ping opendsp  
  
So if for any reason when you connect your raspberry to your network via ethernet cable and you could not ping opendsp host is because your network are not able to do DDNS. Instead, you need to grab the IP Address of your machine by booting connected on a hdmi display and check on the top bar of interface for the IP.

There are a DHCP client listenning on ethernet interface that will catch an IP address dinamicly. If he could not find any DHCP server on his way, it will fallback to the 192.168.2.100/16 address.

# SSH

**Accessing**: ...

# VNC

**Accessing**: ...

# Samba File Share

**Accessing**: ...

