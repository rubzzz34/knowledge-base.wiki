# Démarrage d'une tache en contexte élevé

Pour faire l'élevation de privilèges en automatique 
> powershell -command "& {chaine d'attaque cmd à executer}" -verb runas

# Bypass Execution Policy
> powershell -command "& {Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Force}"

