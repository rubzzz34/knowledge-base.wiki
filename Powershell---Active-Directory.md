# Recherche computer sur pattern défini

import-module ActiveDirectory
Get-ADComputer -filter * | Where-Object {$_.Name -like "*8116"} | Select -Property Name

# Recherche user avec filtre

Get-ADUser -filter 'Samaccountname -like "MAG*"'

# Décharger fonction Powershell

Remove-Item -Path Function:\{nom-fonction}

# Déterminer si environnement 64 bits

$targetOScpuArch = [System.Environment]::Is64BitOperatingSystem


