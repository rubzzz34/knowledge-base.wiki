Ø Autoriser et activer SNMPD sur ESX
	esxcli system snmp set --communities schneider
	esxcli network firewall ruleset set --ruleset-id snmp --allowed-all false
	esxcli network firewall ruleset allowedip add --ruleset-id snmp --ip-address 172.18.3.151/32
	esxcli network firewall ruleset set --ruleset-id snmp --enabled true
	/etc/init.d/snmpd restart

Ø Création user 'centreon' => R/O

![image](https://user-images.githubusercontent.com/49754582/236209367-2db85d05-4cda-40ca-af06-dd0780b836e0.png)

puis

![image](https://user-images.githubusercontent.com/49754582/236209410-dcf298cc-57dd-492c-b241-f99402bbf597.png)

puis

![image](https://user-images.githubusercontent.com/49754582/236209445-9391f652-d39b-4354-a3ee-a4a0998281d5.png)

