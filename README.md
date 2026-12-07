# Pseudonymiseur

Pseudonymiser ses documents avant de les confier à une IA, et travailler ses
dossiers avec Claude sans livrer les noms de ses clients.

- Toute l’analyse (lecture, reconnaissance des scans, détection des données
  personnelles) est faite **sur votre ordinateur**, sans Internet.
- Claude ne reçoit que le texte pseudonymisé ; les vrais noms sont rétablis
  dans sa réponse, sur votre ordinateur.
- La table de correspondance et les conversations sont chiffrées sur votre poste.

## Télécharger

👉 **[Dernière version](https://github.com/demsnawak/Pseudonymiseur/releases/latest)**,
puis, dans « Assets », le fichier de votre système :

| Système | Fichier |
|---|---|
| Windows 10/11 (64 bits) | `Pseudonymiseur-…-Windows-x86_64-Setup.exe` |
| Mac à puce Apple (M1 et suivants) | `Pseudonymiseur-…-macOS-arm64.dmg` |
| Linux (64 bits) | `Pseudonymiseur-…-Linux-x86_64.AppImage` |

Les Mac à processeur Intel ne sont pas pris en charge.

## Installer

- **Windows** : lancez le fichier `Setup.exe`. Si Windows affiche « Windows a
  protégé votre ordinateur », cliquez sur « Informations complémentaires »
  puis « Exécuter quand même ».
- **macOS** : ouvrez le `.dmg` et glissez Pseudonymiseur dans Applications.
  Au premier lancement, faites un clic droit sur l’application puis « Ouvrir ».
- **Linux** : rendez l’AppImage exécutable (`chmod +x`) puis lancez-la.

L’application se met ensuite à jour d’elle-même : elle vérifie l’empreinte
de chaque nouvelle version avant de l’installer.

## Avertissement

Pseudonymiser n’est pas anonymiser : le contexte peut suffire à reconnaître
quelqu’un, et ces données restent personnelles au sens du RGPD. Relisez
toujours les détections avant d’envoyer un texte.

Ce dépôt ne contient que les installateurs.
