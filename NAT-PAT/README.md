# 03 · Traduction d’adresses avec Cisco IOS

**TP terminé** · Cisco Packet Tracer · 5 simulations

[Objectif](#objectif) · [Architecture](#architecture) · [Simulations](#simulations) · [Validation](#validation) · [Diagnostic](#diagnostic)

## Objectif

Comment plusieurs postes peuvent-ils partager une seule adresse publique ? J’ai comparé le NAT statique, le NAT dynamique et le PAT en observant les traductions sur un routeur Cisco.

## Architecture

```mermaid
flowchart LR
  A[Poste A] --> R[Routeur Cisco]
  B[Poste B] --> R
  R --> E[Réseau externe]
```

Ce schéma de principe résume le trajet du trafic sortant. La différence entre les simulations se situe sur le routeur, au moment où il traduit la source.

## Simulations

| Fichier Packet Tracer | Ce qu’il faut comparer |
| --- | --- |
| [NAT statique](https://github.com/MouadLagzouli/network-security-labs/blob/main/NAT-PAT/NAT%20STATIQUE.pkt) | Une adresse interne reste associée à la même adresse externe. |
| [NAT dynamique](https://github.com/MouadLagzouli/network-security-labs/blob/main/NAT-PAT/NAT%20DYNAMIQUE.pkt) | Une adresse disponible est attribuée depuis un pool. |
| [PAT](https://github.com/MouadLagzouli/network-security-labs/blob/main/NAT-PAT/PAT.pkt) | Les ports permettent de distinguer les connexions TCP ou UDP. |
| [PAT avec une seule adresse](https://github.com/MouadLagzouli/network-security-labs/blob/main/NAT-PAT/PAT%201%20seul%20address%20publique%20.pkt) | Deux postes peuvent partager la même adresse externe. |
| [PAT avec un pool](https://github.com/MouadLagzouli/network-security-labs/blob/main/NAT-PAT/PAT%20pool%20adreses%20publiqiues.pkt) | Plusieurs adresses externes sont disponibles pour les traductions avec surcharge. |

## Validation

J’ai testé la connectivité vers le réseau externe et vérifié les traductions d’adresses. Pour reproduire la comparaison, ouvrir deux simulations dans Packet Tracer et générer du trafic depuis les postes du LAN.

```text
show ip nat translations
show ip nat statistics
```

La colonne **Inside local** identifie la source interne. **Inside global** indique l’adresse sous laquelle elle apparaît à l’extérieur. Pour le PAT, comparer aussi les ports TCP ou UDP, ou les identifiants pour les requêtes ICMP.

## Diagnostic

Si la table reste vide, vérifier que le trafic traverse bien le routeur, puis contrôler les interfaces internes et externes et la sélection des adresses à traduire. Si une entrée existe sans réponse, vérifier le chemin de retour.

**Compétences** · Adressage IPv4, configuration de routeurs Cisco, lecture d’une table NAT et diagnostic de connectivité.

**Piste d’amélioration** · Comparer le comportement du NAT dynamique et du PAT lorsque le pool ne contient plus d’adresse libre.

[← Portfolio réseau](https://github.com/MouadLagzouli/network-security-labs) · [Profil de Mouad Lagzouli](https://github.com/MouadLagzouli)
