### ESXi Installation Script
### Hostname: GETEX-HOTE1
### Author: Rubén Pérez (ruben.perez@non.se.com)
### Date: 2020-08-12
### Tested with: 
 
##### Stage 01 - Pre installation:
 
    ### Accept the VMware End User License Agreement
    vmaccepteula
 
    ### Set the root password for the DCUI and Tech Support Mode
    rootpw P@ssw0rd
	
	### Set Keyboard layout 
	keyboard French
	 
    ### The install media (priority: local / remote / USB)
    install --firstdisk=usb --overwritevmfs --novmfsondisk
 
    ### Set the network to DHCP on the first network adapter
    network --bootproto=static --device=vmnic0 --ip=172.51.1.1 --netmask=255.0.0.0 --gateway=172.51.254.254 --nameserver=172.51.254.254 --hostname=GETEX-HOTE1.rle.local --addvmportgroup=0
 
    ### Reboot ESXi Host
    reboot --noeject
 
##### Stage 02 - Post installation:
 
    ### Open busybox and launch commands
    %firstboot --interpreter=busybox
 
	sleep 30
	
	vim-cmd hostsvc/maintenance_mode_enter
 
    ### Set Search Domain
    esxcli network ip dns search add --domain=rle.local
 
	### Add PortGroup to vSwitchs
	esxcli network vswitch standard portgroup add --portgroup-name "VM Network" --vswitch-name vSwitch0
	
 
    ### Add second NIC to vSwitch0
    # esxcli network vswitch standard uplink add --uplink-name=vmnic1 --vswitch-name=vSwitch0
 
    ###  Disable IPv6 support (reboot is required)
    esxcli network ip set --ipv6-enabled=false
	 
    ### Add NTP Server addresses
    #echo "server 192.168.126.21" >> /etc/ntp.conf;
    #echo "server 192.168.151.254" >> /etc/ntp.conf;
 
    ### Allow NTP through firewall
    esxcfg-firewall -e ntpClient
 
    ### Enable NTP autostartup
    /sbin/chkconfig ntpd on;
 
    ### Rename local datastore (currently disabled because of --novmfsondisk)
    #vim-cmd hostsvc/datastore/rename datastore1 "DAS - $(hostname -s)"
 
	### Disable Swap Usage
	esxcli sched swap system set –l false
	esxcli sched swap system set -c false

 
    ### Disable CEIP
    esxcli system settings advanced set -o /UserVars/HostClientCEIPOptIn -i 2
 
	### Set Power Profile to MaxPerformance
	esxcli system settings advanced set --option=/Power/CpuPolicy --string-value="High Performance"
 
	### Disable IPv6 support for all vmknic
	esxcli system module parameters set -m tcpip4 -p ipv6=0
	esxcli network ip set --ipv6-enabled=false
 
	### Assign license
	vim-cmd vimsvc/license --set "MJ6C4-0CJD4-48AG8-0U920-A5MQ1"
 
	### Enable & Configure VM Autostart Policy
	vim-cmd hostsvc/autostartmanager/enable_autostart true
	vim-cmd hostsvc/autostartmanager/update_defaults 120 120 "Power off" 

	### Backup Settings applied
	/sbin/auto-backup.sh

    ### Enable maintaince mode
    #esxcli system maintenanceMode set -e true
 
    ### Reboot
    esxcli system shutdown reboot -d 15 -r "rebooting after ESXi host configuration"
	
	