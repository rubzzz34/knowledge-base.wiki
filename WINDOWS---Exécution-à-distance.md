# Usage PSExec et envoi commande Powershell

_cet example est un controle d'état de Windows Defender via des objets WMI_

psexec -u {login} -p {password} -i -h \\\{computername} powershell -command "((Get-CimInstance -Namespace "ROOT\Microsoft\windows\defender" -class MSFT_MpComputerStatus -Property RealTimeProtectionEnabled).RealTimeProtectionEnabled)"