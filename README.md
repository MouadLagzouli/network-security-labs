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

## Réseaux multisites et haute disponibilité

### [Cisco SD-WAN multisite · Projet de fin d’études](./SD-WAN/)

Avec mon équipe, j’ai relié trois agences simulées sous PNETLab via MPLS et Internet. Nous avons vérifié les routes OMP et les tunnels IPsec, puis provoqué une coupure depuis vManage pour observer la bascule du trafic.

[Voir le schéma et les cinq tests](./SD-WAN/)

### FortiGate HA · En cours

À IRIS Toulouse, je suis chargé des pare-feu dans un projet d’équipe. J’ai configuré deux FortiGate 100F en mode actif-passif pour étudier la continuité de service en cas de panne du pare-feu principal.

[Profil GitHub](https://github.com/MouadLagzouli) · [Travaux de programmation](https://github.com/MouadLagzouli/programming-labs)
