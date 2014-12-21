# Accessing Lakka

## SSH

The easiest way to configure Lakka is to connect it via SSH. SSH is a service running on your Lakka box, it lets you run commands on your box, such as editing configuration files.

To access your Lakka box through SSH, you need to connect your box to your router by an ethernet cable. Lakka will get an IP address via DHCP, so you need DHCP enabled on your network (it should already be the case if you don't know what DHCP is).

You will need an SSH client to connect to your box. You will also need to know the IP address of your Lakka box.

### Finding the IP of your box

#### On Linux

If you're on Linux, you can install the arp-scan utility, and run this command in a terminal:

    sudo arp-scan -l

You will get this kind of output

    Interface: wlan0, datalink type: EN10MB (Ethernet)
    Starting arp-scan 1.9 with 256 hosts (http://www.nta-monitor.com/tools/arp-scan/)
    192.168.0.14	f4:ca:e5:67:fe:7e	FREEBOX SA
    192.168.0.1		cc:3a:61:37:e2:95	SAMSUNG ELECTRO MECHANICS CO., LTD.
    192.168.0.1		cc:3a:61:37:e2:95	SAMSUNG ELECTRO MECHANICS CO., LTD. (DUP: 2)
    192.168.0.5		d0:92:9e:a7:6b:24	(Unknown)
    192.168.0.254	f4:ca:e5:49:f6:b5	FREEBOX SA
    
    5 packets received by filter, 0 packets dropped by kernel
    Ending arp-scan 1.9: 256 hosts scanned in 2.673 seconds (95.77 hosts/sec). 5 responded

#### On Windows

If you're on Windows, you can install this http://www.netscantools.com/nstpro_arp_scan.html

#### On Mac OS X

TODO

### Connecting your box using an SSH client

If you're using Linux or Mac OS X, there is already an SSH client on your system. Just open a terminal, and type this command:

    ssh root@ip-of-your-box

SSH will then ask for your password, the default password is *root*.

## Direct access

## Serial

# Configuring Lakka

## Input settings



## Video settings

