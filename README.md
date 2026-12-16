# Réseaux et sécurité · Mouad Lagzouli

Je recherche un **stage de 350 heures à Toulouse** en cybersécurité ou en sécurité des réseaux. Diplômé du DUT Gestion des réseaux et sécurité (GRS) de l’EST de Fès, je poursuis un Bachelor 3 en Administration d’infrastructures sécurisées (AIS) à IRIS Toulouse.

## Travaux pratiques Cisco Packet Tracer

| Thème | Projet | Vérifications décrites dans le TP |
| --- | --- | --- |
| Segmentation du réseau local | [VLAN et routage inter-VLAN](./VLAN-InterVLAN/) | Comparer les pings au sein d’un VLAN et entre deux VLAN différents. |
| Accès à un réseau externe | [NAT statique, NAT dynamique et PAT](./NAT-PAT/) | Vérifier les traductions d’adresses et comparer les variantes de PAT. |

### Parcours de lecture

1. Ouvrir la [topologie inter-VLAN](./VLAN-InterVLAN/TP%20INTER%20VLAN.pkt) dans Packet Tracer. Examiner l’affectation des ports, puis le routage entre les réseaux.
2. Explorer les [cinq simulations NAT/PAT](./NAT-PAT/). Comparer une association fixe, un pool d’adresses et le partage d’une adresse par plusieurs machines grâce aux ports.

## Projets complémentaires

Ces projets sont présentés ici sans publier leurs configurations.

**SD-WAN multisite · Projet de fin d’études à l’EST de Fès**  
Avec mon équipe, j’ai simulé un réseau Cisco SD-WAN sous PNETLab. Le scénario étudie la continuité des communications entre agences en cas de perte d’un lien WAN.

| Étape | Observation en laboratoire |
| --- | --- |
| Connectivité | Les pings entre les sites simulés ont confirmé la communication entre les réseaux locaux. |
| Routage et sécurité | Nous avons vérifié la distribution des routes par OMP, l’établissement des tunnels IPsec et l’état des sessions BFD. |
| Bascule | Après la désactivation d’un transport depuis vManage, BFD a détecté la panne et le trafic a basculé sur le lien de secours. |

Ces résultats concernent la maquette PNETLab. Le projet n’a pas fait l’objet d’un déploiement en production.

**FortiGate HA · En cours à IRIS Toulouse**  
Dans ce projet en équipe, je suis chargé des pare-feu. J’ai configuré deux FortiGate 100F en mode actif-passif. Les tests de bascule et de continuité de service restent à documenter.

[Profil GitHub](https://github.com/MouadLagzouli) · [Travaux de programmation](https://github.com/MouadLagzouli/programming-labs)
