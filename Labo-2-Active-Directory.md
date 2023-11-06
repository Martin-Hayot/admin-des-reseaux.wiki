# But du labo

Utiliser un hyperviseur ESXi pour y installer un
Windows Server et y configurer plusieurs services.
A la fin du labo, il faudra normalement avoir trois VMs pouvant communiquer en
réseau :
- Une machine Windows Server
- Un poste client Windows
- Une machine Linux

## 1. Accès à l'ESXi

Au moyen d’un navigateur web, il faut se connecter sur l’hyperviseur du laboratoire https://hyp01.lssystem.be. Les identifiants sont donner dans un pdf sur Moodle.

repérez dans l’interface une VM ESXi dont l’identifiant est 4[GG]1, avec [GG] l’identifiant de votre groupe.

Ensuite, connectez-vous sur la VM avec la console. Changez la configuration IP pour lui
attribuer l’adresse statique de votre premier hyperviseur (ESX1 mgmt IP). La gateway sera
le .254

pour se connecter : root / MartinGaetan!

## 2. Modifier hostname et iqn


## Manque le fichier de conf openvpn pour accéder a distance à l'ESXi