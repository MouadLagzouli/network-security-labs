# 04 · Segmentation et routage inter-VLAN

**TP terminé** · Cisco Packet Tracer · [Ouvrir la topologie .pkt](https://github.com/MouadLagzouli/network-security-labs/blob/main/VLAN-InterVLAN/TP%20INTER%20VLAN.pkt)

[Objectif](#objectif) · [Architecture](#architecture) · [Configuration](#configuration) · [Validation](#validation) · [Diagnostic](#diagnostic)

## Objectif

Deux postes reliés au même commutateur peuvent appartenir à des réseaux distincts. Dans ce TP, j’ai séparé les postes en VLAN, puis configuré le routage pour permettre les échanges entre groupes.

## Architecture

```mermaid
flowchart LR
 A[Postes du VLAN A] --- S[Commutateur Cisco]
 B[Postes du VLAN B] --- S
 S --- R[Routeur inter-VLAN]
```

Dans ce schéma de principe, le commutateur assure les échanges locaux. Pour joindre un autre sous-réseau, le poste envoie le paquet à sa passerelle.

## Configuration

1. Créer les VLAN sur le commutateur et affecter les ports aux groupes correspondants.
2. Configurer les adresses des interfaces et les passerelles des postes.
3. Mettre en place le routage entre les réseaux, puis comparer les échanges locaux et inter-VLAN.

## Validation

| Vérification réalisée | Critère de réussite |
| --- | --- |
| Appartenance des ports | Chaque port utilisateur figure dans le VLAN prévu. |
| Ping dans un même VLAN | Les deux postes communiquent directement sur leur sous-réseau. |
| Ping entre VLAN | Les réponses reviennent en passant par les passerelles. |

## Diagnostic

Si le ping local fonctionne mais que le ping inter-VLAN échoue, tester la passerelle du poste source avant de vérifier le routage. Cette étape permet de savoir de quel côté poursuivre le diagnostic.

| Équipement | Commande de contrôle | Information utile |
| --- | --- | --- |
| Commutateur | `show vlan brief` | Association entre ports et VLAN |
| Routeur | `show ip interface brief` | État et adressage des interfaces |
| Routeur | `show ip route` | Présence des réseaux de destination |

**Point de sécurité** · Un VLAN délimite un domaine de diffusion. Dès que le routage est actif, le filtrage des échanges entre groupes relève d’une politique d’accès distincte.

**Compétences** · Segmentation, affectation des ports, routage inter-VLAN et diagnostic IP.

**Piste d’amélioration** · Ajouter une règle de filtrage inter-VLAN, puis comparer un flux autorisé à un flux bloqué.

[← Portfolio réseau](https://github.com/MouadLagzouli/network-security-labs) · [Profil de Mouad Lagzouli](https://github.com/MouadLagzouli)
