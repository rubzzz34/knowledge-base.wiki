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

# Upgrade from Win Pro to LTSC

1. Open Registry Editor(WIN + R, type regedit, hit Enter)
2. Browse to key HKEY_Local Machine > Software > Microsoft > Windows NT > CurrentVersion
3. Change EditionID to Pro (double click EditionID, change value, click OK). In your case it should at the moment show Enterprise
4. Change ProductName to Windows 10 Pro. In your case it should at the moment show Windows 10 Professional
5. Browse to key HKEY_Local Machine > Software > Wow6432Node > Microsoft > Windows NT > CurrentVersion, change the same two values as in steps 3 and 4 above
6. Close the Registry Editor
7. Insert the Windows 10 Proinstallation media, do an in-place upgrade by launching the setup from desktop (not booting with Windows 10 Pro install media)
8. When asked, enter your valid Windows 10 Pro product key and select what to keep(settings, personal files and apps, only personal files or nothing)
Windows 10 Pro in-place upgrade will be done now.