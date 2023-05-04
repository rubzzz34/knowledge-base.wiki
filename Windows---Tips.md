# Purge Memory Cache:

32 bits:
%windir%\system32\rundll32.exe advapi32.dll,ProcessIdleTasks

64 bits:
%windir%\SysWOW64\rundll32.exe advapi32.dll,ProcessIdleTasks

# Enable WinRM
Générer certificat FQDN => LocalMAchine 
Récupérer Thumbprint cert

Get-ChildItem -Path Cert:\LocalMachine\My

> winrm create winrm/config/Listener?Address=*+Transport=HTTPS '@{Hostname="fqdn";CertificateThumbprint="XXXXXXXXXXXXXXXXXXXXXXXXXX";Port="5986"}'
> winrm set winrm/config/client '@{TrustedHosts="*"}'

