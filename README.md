# Laboratoire d'infrastructure d'entreprise – Homelab

Infrastructure d'entreprise complète, conçue et administrée sur un serveur **Dell PowerEdge R730** virtualisé avec **Proxmox VE**.
Objectif : pratiquer en conditions réelles l'administration réseau, l'administration de systèmes et la cybersécurité.

*Enterprise-grade homelab on a Dell PowerEdge R730 running Proxmox VE: pfSense firewall, VLAN segmentation, Active Directory, RADIUS (NPS) authentication for network devices, Wazuh SIEM and a Cisco 9800-CL wireless controller.*

> Projet en cours. Les adresses IP, noms d'hôtes internes et mots de passe sont volontairement exclus de ce dépôt.

## Architecture

```mermaid
flowchart TB
    INET((Internet)) --> PF[Pare-feu pfSense<br/>1er point de filtrage]
    PF --> SW[Commutateur Cisco Catalyst 3560<br/>trunk 802.1Q]
    SW --> V20[VLAN Gestion<br/>Proxmox, commutateur]
    SW --> V30[VLAN Serveurs<br/>AD DS, DNS, NPS, Wazuh]
    SW --> V40[VLAN Clients]
    SW --> V10[VLAN DMZ]
    SW --> V50[VLAN Lab attaque]
    SW --> V60[VLAN Lab victime]
    SW --> V99[VLAN Quarantaine]
    WLC[Cisco 9800-CL<br/>contrôleur sans-fil] -.-> SW
    subgraph R730[Dell PowerEdge R730 – Proxmox VE]
        PF
        V30
        WLC
    end
```

## Segmentation (VLAN par rôle)

| VLAN | Rôle | Principe de sécurité |
|---|---|---|
| DMZ | Services exposés | Isolée du réseau interne |
| Gestion | Hyperviseur, commutateur, pare-feu | Accès réservé aux administrateurs |
| Serveurs | Contrôleur de domaine, SIEM | Accès filtré par service |
| Clients | Postes utilisateurs | Accès Internet et services autorisés seulement |
| Lab attaque / Lab victime | Exercices de cybersécurité | Isolés du reste du réseau |
| Quarantaine | Équipements non conformes | Aucun accès |
| VLAN natif | Inutilisé | VLAN natif dédié, aucun hôte |

## Composants

| Domaine | Mise en œuvre |
|---|---|
| Virtualisation | Proxmox VE sur Dell PowerEdge R730 (RAID 5 configuré via Lifecycle Controller, gestion iDRAC) |
| Pare-feu | pfSense : règles avec état par interface, DHCP, résolveur DNS (Unbound) |
| Commutation | Cisco Catalyst 3560 : VLAN, trunk 802.1Q, authentification RADIUS |
| Annuaire | Windows Server 2022 : AD DS, DNS, unités d'organisation et groupes d'administration |
| Authentification | NPS (RADIUS) : accès aux équipements (pfSense, Proxmox, commutateur) réservé au groupe des administrateurs AD |
| Supervision | Wazuh (SIEM) : centralisation des journaux |
| Sans-fil | Cisco 9800-CL : séparation du trafic des clients sans-fil et de la gestion (policy profiles, policy tags) |
| Pratique IOS | Routeur Cisco 2811 isolé (OSPF, BGP, VPN IOS) |

## Choix techniques
- **pfSense en premier point de filtrage**, avant le commutateur : tout le trafic inter-VLAN passe par des règles explicites.
- **Chaîne DNS** : clients → contrôleur de domaine → pfSense → résolveurs publics.
- **Authentification centralisée** : les comptes d'administration des équipements réseau sont validés par RADIUS contre Active Directory.
- **Supervision centralisée** avec Wazuh, ce qui a permis de retirer un serveur DHCP/DNS Windows redondant.

## Accès distant sécurisé (en conception)
Objectif : administrer le labo depuis l'extérieur **sans exposer Proxmox ni les équipements sur Internet**.
- Une VM Debian dédiée héberge **Tailscale** (tunnel chiffré **WireGuard**) et sert de routeur de sous-réseau, dans une zone VPN/DMZ isolée.
- Après déchiffrement, le trafic repasse par **pfSense**, qui applique des règles restrictives avant d'autoriser l'accès au LAN.
- Accès limités par les règles **Tailscale Grants** et les politiques du pare-feu : principe du moindre privilège.

## Problèmes résolus
Voir [docs/problemes-resolus.md](docs/problemes-resolus.md) : récupération de mot de passe Cisco après un verrouillage AAA, plantage NMI d'une carte GPU, contrôle des ventilateurs du R730, conflit de SVI VLAN 1 sur le contrôleur sans-fil.

## Compétences démontrées
Conception de réseau segmenté · pare-feu · Active Directory · RADIUS · SIEM · virtualisation · administration de serveurs physiques · dépannage · documentation

## Auteur
**Yves Michaël Domche Koudjou** – technicien réseaux et systèmes, Cisco CCNA – objectif : administrateur réseau et cybersécurité
[Portfolio](https://domche-michael.github.io) · [LinkedIn](https://www.linkedin.com/in/yves-michael-domche-koudjou)
