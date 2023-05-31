# Pour Collecter sur 2 filtres

(get-adcomputer -filter * -properties * | **where-object {($_.OperatingSystem -like 'Windows Server 2016 Standard') -or ($_.OperatingSystem -like 'Windows Server 2019 Standard')})** 

# Pour filtrer via un Select (et convertir une valeur via une méthode)

Select Name, @{N='lastLogonTimestamp'; **E={[DateTime]::FromFileTime($_.LastLogonTimestamp)**}}

# Pour créer un tableau et collecter depuis variable

**$reportWindowsDefenderStatus = @()**
$reportWindowsDefenderStatus += New-Object psobject -Property @{Server=$serverName;WindowsDefenderStatus=$getWindowsDefenderStatus}

# Pour sortir des valeurs en état "string"

$getAllservers = (get-adcomputer -filter * -properties * | where-object ($_.OperatingSystem -like "Windows Server*"))**.Name**