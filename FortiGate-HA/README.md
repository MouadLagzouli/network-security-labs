# 02 · Haute disponibilité FortiGate

**En cours** · Projet en équipe à IRIS Toulouse · 2 FortiGate 100F · Mode actif-passif

[Objectif](#objectif) · [Architecture](#architecture) · [Configuration](#configuration) · [Validation](#validation)

## Objectif

Maintenir l’accès au réseau si le pare-feu actif devient indisponible. Dans l’équipe, je suis chargé de la configuration des deux pare-feu et du suivi de leur état HA.

## Architecture

```mermaid
flowchart TB
  A[FortiGate 100F · Primaire] <-->|HA1 et HA2| B[FortiGate 100F · Secondaire]
```

Les deux liens HA permettent aux équipements de surveiller l’état de leur pair. En fonctionnement normal, le membre actif traite le trafic et le secondaire se tient prêt à prendre le relais.

## Configuration

J’ai configuré le cluster en mode actif-passif, puis vérifié les rôles depuis la console FortiGate. La commande `get system ha status` permet d’identifier le membre primaire et le membre secondaire.

## Diagnostic

Si le client atteint une adresse IP externe mais ne résout plus les noms, vérifier le serveur DNS utilisé et sa réponse avant de conclure à un défaut de bascule.

## Validation

| Contrôle | État | Observation ou critère |
| --- | --- | --- |
| Formation du cluster | Vérifié | Les deux membres apparaissent avec des rôles distincts. |
| Bascule du membre actif | Prévu | Vérifier le changement de rôle et mesurer la durée de l’interruption depuis un poste client. |
| Accès après bascule | Prévu | Tester séparément la connectivité IP, la résolution DNS et l’accès à un service web. |

**Prochaine étape** · Pendant la bascule, comparer le rétablissement des nouvelles connexions au comportement d’une session déjà ouverte. Les deux tests répondent à des questions différentes sur la continuité de service.

**Compétences** · Configuration HA actif-passif, lecture de l’état du cluster et préparation de tests de continuité.

[← Portfolio réseau](https://github.com/MouadLagzouli/network-security-labs) · [Profil de Mouad Lagzouli](https://github.com/MouadLagzouli)
