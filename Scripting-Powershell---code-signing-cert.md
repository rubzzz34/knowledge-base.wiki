> Request a new code signing cert

- Step 1 ouvrir un mmc sur la console 'Certificates'

![image](https://user-images.githubusercontent.com/49754582/236165381-2630445f-7085-4562-bde1-74e79394c511.png)

- Step 2 : suivre le wizard jusqu'à

![image](https://user-images.githubusercontent.com/49754582/236165576-990653ee-96a3-42e9-8ce1-235e5f6e9a3f.png)

- Step 3 : A l'aide d'un interpreteur Powershell 

Set-Authenticodesignature -Filepath {emplacement_script}.ps1 -Certificate $(Get-ChildItem Cert:\CurrentUser\My -CodeSigningCert)
 