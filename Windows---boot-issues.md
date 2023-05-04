# Error c0000034 - applying update operation

1) Launch Startup Repair
Begin by restarting your computer. While it’s starting up, reboot it again.
You will see an error report and will be prompted to “Launch Startup Repair.” If you do not have this program installed on your computer, use the installation disc of your Windows OS. Boot from the CD and continue the process from there.
Once the Startup Repair runs, click Cancel.
When you click Cancel, a dialog box will show up. Click Don’t Send and then click the hyperlinked “View advanced options for recovery and support.”
A new window will open. At the bottom, you will find the Command Prompt.
In the Command Prompt, type “%windir%system32notepad.exe” (no quotes) and hit Enter.
By running this command, you will be able to open Notepad. In Notepad, go to File and click Open.
Go to the list of files that Notepad views and change it from .txt to All Files.
In the file explorer, follow this path: C:\Windows\Winsxs (or whichever drive you installed your system on).
Inside the Winsxs folder, search for the pending.xml file and copy it.
You will paste the file in the same folder just to make sure that you’d still have a copy in case something happens to the original pending.xml file.
Open the original pending.xml file. (You may have to wait for a while for the file to load because it’s huge.)
On your keyboard, type Ctrl +F and search for the command “0000000000000000.cdf-ms” (no quotes).
Delete the text below:
<Checkpoint/>

<DeleteFile path=”SystemRootWinSxSFileMaps_0000000000000000.cdf-ms”/>

<MoveFile source=”SystemRootWinSxSTempPendingRenamese56db1db48d4cb0199440000b01de419._0000000000000000.cdf-ms” destination=”SystemRootWinSxSFileMa_0000000000000000.cdf-ms”/>

Save the file and close the Command Prompt.
Restart your computer.
If this method does not work for you or if some of the steps are not available on your computer, try the solution below.

# Démarrage en loop sur WinRE

En cas de démarrage en boucle sur WinRE et en contexte de virtualization. Pour reprendre la main:
- passer le controleur SCSI en LSI SAS
- démarrer en WinRE
- s'authentifier avec compte local puis ouverture CLI
- bcdedit /set {default} recoveryenabled No
- arrêt VM
- repasser le controleur SCSI à la valeur originale 
- redémarrer la VM