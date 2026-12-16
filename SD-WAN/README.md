# Cisco SD-WAN multisite sous PNETLab

**Projet de fin d’études · DUT GRS · EST de Fès · 2026**

Comment maintenir les communications entre trois agences quand le lien MPLS tombe ? Pour le vérifier, nous avons construit une maquette Cisco SD-WAN avec deux transports par site, puis simulé une panne depuis vManage.

## Architecture logique

Chaque agence dispose d’un routeur vEdge et d’un poste de test sur son réseau local. Les trois routeurs utilisent les mêmes deux réseaux de transport.

```mermaid
flowchart TB
  A[Agence A · vEdge] --- M[MPLS]
  B[Agence B · vEdge] --- M
  C[Agence C · vEdge] --- M
  A --- I[Internet]
  B --- I
  C --- I
```

Les traits représentent les accès WAN. Les routeurs vEdge établissent des tunnels IPsec entre sites sur ces transports.

| Composant | Rôle dans la maquette |
| --- | --- |
| vBond | Orchestre la connexion initiale des équipements. |
| vSmart | Distribue les routes via OMP et applique les politiques de contrôle. |
| vManage | Centralise la supervision et permet de simuler la coupure d’un transport. |
| vEdge | Achemine le trafic des agences et surveille les chemins avec BFD. |

## Du partage de charge à la préférence MPLS

Au départ, chaque routeur reçoit deux chemins de coût égal pour chaque réseau distant. Le trafic peut emprunter les deux transports (ECMP). Nous avons ensuite appliqué une politique de contrôle pour privilégier MPLS tout en conservant le chemin Internet comme secours.

## Tests et résultats

| Test | Méthode | Résultat observé |
| --- | --- | --- |
| Connectivité | Envoyer des requêtes ICMP depuis les postes des trois agences. | Les réseaux distants répondent dans les deux sens. |
| Tunnels | Examiner les sessions BFD depuis un vEdge. | Quatre sessions actives, soit deux transports vers chacune des deux autres agences. |
| Routage | Comparer les routes OMP avant et après la politique. | Les deux chemins restent visibles. Cette vue seule ne permet pas de confirmer la priorité effective du MPLS. |
| Bascule | Désactiver un transport dans vManage. | BFD détecte la panne. Le trafic passe sur le lien de secours avec moins de trois paquets perdus lors de cet essai. |
| Supervision | Examiner les indicateurs de qualité dans vManage. | Les graphiques permettent de suivre les pertes de paquets et la latence des tunnels. |

## Retour d’expérience

La tentative de coupure en ligne de commande s’est heurtée à la gestion centralisée du routeur. Nous avons donc déclenché la panne depuis vManage. Le suivi des sessions BFD et des pertes de paquets a permis de distinguer la détection de la panne de son effet sur les communications entre agences.

[Retour aux projets réseau](../)
