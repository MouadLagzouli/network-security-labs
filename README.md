# Réseaux et cybersécurité · Mouad Lagzouli

![Cisco SD WAN](https://img.shields.io/badge/Cisco-SD%20WAN-145584?style=flat-square) ![Fortinet HA en cours](https://img.shields.io/badge/Fortinet-HA%20en%20cours-AD510A?style=flat-square) ![Simulation PNETLab](https://img.shields.io/badge/Simulation-PNETLab-176B68?style=flat-square) ![Campus Packet Tracer](https://img.shields.io/badge/Campus-Packet%20Tracer-145584?style=flat-square)

**Recherche de stage · 350 h · Toulouse · Février 2027**

Comment garder une agence connectée lorsqu’un lien tombe ? Mon [projet de fin d’études](https://github.com/MouadLagzouli/network-security-labs/tree/main/SD-WAN) traite cette question à l’échelle du WAN. À IRIS Toulouse, je poursuis ce travail sur la disponibilité des pare-feu avec un cluster FortiGate.

## Projets par compétence

| Domaine | Projet | Environnement | État |
| --- | --- | --- | --- |
| Résilience WAN | [01 · Cisco SD-WAN multisite](https://github.com/MouadLagzouli/network-security-labs/tree/main/SD-WAN) | PNETLab, vManage, vSmart | Terminé |
| Haute disponibilité | [02 · Cluster FortiGate](https://github.com/MouadLagzouli/network-security-labs/tree/main/FortiGate-HA) | Deux FortiGate 100F | **En cours** |
| Traduction d’adresses | [03 · NAT et PAT](https://github.com/MouadLagzouli/network-security-labs/tree/main/NAT-PAT) | Cisco Packet Tracer | Terminé |
| Segmentation LAN | [04 · VLAN et routage inter-VLAN](https://github.com/MouadLagzouli/network-security-labs/tree/main/VLAN-InterVLAN) | Cisco Packet Tracer | Terminé |

## Résultat du projet SD-WAN

> Lors de la coupure simulée depuis vManage, le trafic a basculé sur le transport de secours avec **moins de trois paquets perdus** pendant cet essai sous PNETLab.

[Schéma des trois agences](https://github.com/MouadLagzouli/network-security-labs/tree/main/SD-WAN#architecture-logique) · [Cinq tests de validation](https://github.com/MouadLagzouli/network-security-labs/tree/main/SD-WAN#tests-et-résultats) · [Diagnostic de la coupure](https://github.com/MouadLagzouli/network-security-labs/tree/main/SD-WAN#diagnostic)

## Travaux pratiques à reproduire

- **Comparer les traductions** — [Cinq fichiers NAT/PAT](https://github.com/MouadLagzouli/network-security-labs/tree/main/NAT-PAT#simulations) pour observer le partage d’une adresse et l’utilisation d’un pool.
- **Suivre le chemin d’un paquet** — [Topologie inter-VLAN](https://github.com/MouadLagzouli/network-security-labs/blob/main/VLAN-InterVLAN/TP%20INTER%20VLAN.pkt) pour comparer un échange local et un échange routé.

[Mon profil](https://github.com/MouadLagzouli) · [Programmation en C et Java](https://github.com/MouadLagzouli/programming-labs)
