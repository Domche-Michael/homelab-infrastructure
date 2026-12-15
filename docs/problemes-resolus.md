# Problèmes résolus

Chaque incident est décrit selon la méthode : symptôme → diagnostic → solution → leçon retenue.

## 1. Verrouillage du commutateur Cisco après `aaa new-model`
- **Symptôme :** après l'activation d'AAA pour l'authentification RADIUS, plus aucun accès au commutateur, ni par la console ni à distance.
- **Diagnostic :** la méthode d'authentification par défaut exigeait le serveur RADIUS, sans méthode de secours locale.
- **Solution :** procédure de récupération du mot de passe Cisco (registre de configuration), puis reconstruction de la configuration.
- **Leçon :** toujours définir une méthode de secours (`local`) et garder une session ouverte pendant les tests AAA.

## 2. Plantage NMI au démarrage du serveur Dell R730 (carte GPU K2)
- **Symptôme :** erreur NMI au démarrage du serveur.
- **Diagnostic :** la carte GPU NVIDIA K2 provoquait le plantage pendant l'initialisation.
- **Solution :** désactivation du pilote de démarrage de l'emplacement 6 (*Slot 6 Boot Driver Disabled*) dans la configuration du serveur.
- **Leçon :** isoler les composants un par un et lire les journaux matériels (iDRAC / Lifecycle Controller).

## 3. Bruit et température des ventilateurs du R730
- **Symptôme :** ventilateurs à pleine vitesse en permanence.
- **Solution :** contrôle des ventilateurs avec `ipmitool`, automatisé par un service systemd qui ajuste la vitesse selon la température.
- **Leçon :** automatiser avec un garde-fou : la vitesse remonte automatiquement si la température dépasse un seuil.

## 4. Conflit de SVI VLAN 1 sur le contrôleur sans-fil 9800-CL
- **Symptôme :** le trafic des clients sans-fil et celui de la gestion se mélangeaient.
- **Diagnostic :** conflit avec une interface SVI sur le VLAN 1.
- **Solution :** séparation clients / gestion avec des *policy profiles* et des *policy tags*, et conversion en trunk des ports reliés aux points d'accès.
- **Leçon :** ne jamais utiliser le VLAN 1 pour la production ou la gestion.
