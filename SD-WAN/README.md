# Optimisation des réseaux WAN multisites par le SD-WAN

**Projet de fin d’études · DUT Gestion des réseaux et sécurité · EST de Fès · 2026**  
Mouad Lagzouli · Projet réalisé en binôme · Maquette Cisco SD-WAN sous PNETLab

## Sommaire

1. [Problématique du WAN multisite](#problématique)
2. [Du SDN au choix du SD-WAN](#du-sdn-au-sd-wan)
3. [Étude de la banque fictive Los Polos](#étude-de-la-banque-los-polos)
4. [Fonctionnement de la solution](#architecture-sd-wan)
5. [Choix du fournisseur, architecture cible et matériel](#architecture-proposée)
6. [Topologie PNETLab et ressources](#architecture-logique)
7. [Mise en œuvre en dix étapes](#mise-en-œuvre)
8. [Six tests et résultats](#tests-et-résultats)
9. [Incidents et diagnostic](#diagnostic)
10. [Bilan et perspectives](#bilan)

## Problématique

Quand une agence bancaire perd sa liaison principale, disposer d’un second accès ne suffit pas. Comment détecter la panne, acheminer les flux sur le lien disponible et vérifier depuis le siège que les agences restent joignables ?

Dans un WAN administré site par site, une modification de routage demande autant d’interventions que de routeurs concernés. Des configurations différentes peuvent alors coexister. Lors d’un incident, l’équipe doit rapprocher plusieurs tables de routage et journaux avant de pouvoir situer la panne.

Nous avons étudié comment **centraliser les décisions de routage tout en laissant chaque agence acheminer ses paquets localement**. Notre maquette devait aussi montrer le comportement du réseau lors de la perte d’un transport.

## Du SDN au SD-WAN

Le *Software Defined Networking* (SDN) sépare trois fonctions. Les applications expriment un besoin, le plan de contrôle décide des chemins et le plan de données transmet les paquets. Cette séparation permet de modifier une politique commune depuis un point central.

Pour notre projet, il fallait traduire ce principe en mécanismes utilisables entre agences distantes.

| Besoin | Apport du SDN | Mise en pratique avec le SD-WAN |
| --- | --- | --- |
| Modifier plusieurs sites | Centraliser les règles | Associer un modèle commun aux routeurs et renseigner les variables de chaque agence |
| Utiliser deux opérateurs ou transports | Découpler la décision du lien physique | Distinguer les chemins MPLS et Internet et suivre leur disponibilité |
| Protéger les échanges | Appliquer une politique commune | Authentifier les équipements et chiffrer les communications intersites avec IPsec |
| Identifier une dégradation | Consolider les informations du réseau | Examiner les sessions BFD et les pertes par tunnel dans vManage |

Nous avons retenu le **SD-WAN comme application du SDN aux réseaux étendus**. Il permet de conserver les deux transports et de piloter les routes annoncées aux agences depuis les contrôleurs.

## Étude de la banque Los Polos

Los Polos est une banque fictive dont le siège est à **Rabat**, avec des agences à **Casablanca, Fès et Tanger**. Chaque agence dispose de son LAN. L’accès aux applications métier et les échanges de données clients dépendent du WAN.

| Difficulté de départ | Besoin de la banque | Critère retenu pour la maquette |
| --- | --- | --- |
| Configuration manuelle | Ouvrir une agence avec une configuration reproductible | Déployer un même modèle sur trois vEdge |
| Visibilité fragmentée | Localiser le site affecté | Retrouver les trois sites et leurs indicateurs dans une console |
| Règles hétérogènes | Maîtriser les échanges entre agences | Définir une topologie commune pour le VPN de service |
| Dépendance au lien principal | Maintenir les communications | Observer le chemin de secours pendant une coupure |

La banque souhaite aussi limiter ses dépenses d’exploitation. Nous avons étudié la mutualisation des configurations et l’utilisation des liens existants. La simulation ne mesure pas les économies financières.

## Architecture SD-WAN

Le réseau de transport, ou *underlay*, fournit la connectivité IP sur MPLS et Internet. Au-dessus, les vEdge établissent un réseau logique, ou *overlay*, où circulent les flux chiffrés des agences.

| Plan | Composant | Fonction |
| --- | --- | --- |
| Gestion | vManage | Déployer les modèles, suivre les équipements et examiner les performances |
| Orchestration | vBond | Authentifier les nouveaux équipements et les orienter vers les contrôleurs |
| Contrôle | vSmart | Échanger les routes via OMP et appliquer les politiques de contrôle |
| Données | vEdge | Acheminer les paquets dans les tunnels IPsec et surveiller les chemins avec BFD |

**Exemple de trajet.** Un poste de Fès envoie un paquet vers le LAN de Tanger. Le vEdge de Fès consulte la table de son VPN de service. Les routes apprises par OMP indiquent les destinations et les points de sortie disponibles. Le routeur encapsule ensuite le paquet sur le chemin autorisé. Les contrôleurs distribuent les informations de routage sans transporter les données des clients.

## Architecture proposée

### Pourquoi Cisco ?

Nous avons comparé Cisco, VMware VeloCloud, Fortinet et HPE Aruba Silver Peak. Notre grille attribuait 25 % à la sécurité, 20 % aux performances, 15 % à la centralisation, 15 % à l’intégration cloud, 10 % à l’écosystème et 15 % au coût.

Le parc Cisco existant dans le scénario, la gestion unifiée dans vManage et les possibilités de segmentation ont orienté notre choix. Le coût de Cisco était un point faible dans notre grille. Pour cette banque, nous avons privilégié la cohérence avec le parc existant et l’administration des agences.

### Matériel prévu pour la banque

![Cisco UCS, Catalyst et vEdge reliés par Internet et MPLS](./materiel-banque.jpeg)

*Mémoire, p. 47.* Les liaisons rouges représentent le transport MPLS et les bleues le transport Internet dans l’architecture cible.

| Emplacement | Matériel proposé | Rôle |
| --- | --- | --- |
| Gestion | 3 Cisco UCS C240 M5 | Cluster vManage |
| Contrôle et orchestration | 6 Cisco UCS C220 M4 | 3 instances vSmart et 3 instances vBond |
| Siège de Rabat | Catalyst C8500-20X6C | Agrégation des flux des agences |
| Centre de données | vEdge 5000 | Accès aux applications centrales |
| Grandes agences | vEdge 2000 | Raccordement aux transports WAN |

Ce dimensionnement décrit la cible étudiée. Pour expérimenter le routage et la bascule, nous avons réduit l’architecture à un contrôleur de chaque type et trois routeurs virtuels. La redondance des serveurs physiques reste hors du périmètre des essais.

## Architecture logique

### Topologie PNETLab

Nous avons reproduit trois zones fonctionnelles. À gauche de la topologie du mémoire, les contrôleurs rejoignent le commutateur SW. Au centre, le routeur de distribution DSTR les relie aux deux réseaux de transport. Côté agences, chaque vEdge possède deux accès WAN et dessert un poste de test.

```mermaid
flowchart TB
  M[vManage] --- S[Commutateur SW]
  C[vSmart] --- S
  O[vBond] --- S
  S --- D[Distribution DSTR]
  D --- I[Internet]
  D --- P[MPLS]
  I --- A[vEdge1 · Casablanca]
  I --- B[vEdge2 · Fès]
  I --- T[vEdge3 · Tanger]
  P --- A
  P --- B
  P --- T
  A --- X[VPC Casablanca]
  B --- Y[VPC Fès]
  T --- Z[VPC Tanger]
```

*Topologie redessinée d’après la figure 17 du mémoire, p. 52. Le réseau de gestion hors bande relie séparément les contrôleurs et les vEdge.*

**Rabat et Casablanca ont des rôles différents.** Rabat est le siège de la banque dans l’étude. Dans la maquette à trois sites, vEdge1 à Casablanca joue le rôle de concentrateur dans la politique Hub-and-Spoke. Fès et Tanger représentent les deux sites distants.

| Espace de routage | Interfaces des vEdge | Usage |
| --- | --- | --- |
| VPN 0 | `ge0/0` et `ge0/1` | Internet et MPLS, respectivement |
| VPN 512 | `eth0` | Accès d’administration hors bande |
| VPN 80 | `ge0/2` | LAN de chaque agence et passerelle du VPC |

### Ressources de la maquette

PNETLab permettait au binôme de travailler sur une topologie commune, d’ouvrir les consoles des équipements et de conserver des points de restauration. Le premier hôte peinait à démarrer tous les nœuds simultanément. Après migration, nous avons utilisé les allocations suivantes, exprimées **par instance**.

| Nœud | Instances | vCPU | RAM | Disque |
| --- | ---: | ---: | ---: | ---: |
| vManage | 1 | 8 | 16 Go | 100 Go |
| vSmart | 1 | 4 | 8 Go | 50 Go |
| vBond | 1 | 2 | 4 Go | 50 Go |
| vEdge | 3 | 2 | 4 Go | 20 Go |
| Routeurs IOL de distribution et de transport | 3 | 1 | 512 Mo | — |

## Mise en œuvre

### 01 · Préparer les images et les nœuds

Nos premiers essais en version 20.3.x ont rencontré des démarrages instables et des difficultés à établir les connexions de contrôle. Nous avons retenu la branche **20.6.x** après avoir vérifié son fonctionnement sur notre hôte.

1. Ouvrir une session SSH sur le serveur PNETLab avec PuTTY et préparer le gestionnaire d’images iShare2.
2. Rechercher les images Viptela et distinguer les machines QEMU des routeurs Cisco IOL utilisés pour le transport.
3. Charger les images correspondant aux rôles de la maquette. Le mémoire identifie notamment `vtedge-20.6.4`, `vtsmart-20.6.4`, `vtbond-20.6.4` et l’image IOL L3 15.4-2T.
4. Vérifier la présence de vManage, vSmart, vBond et vEdge dans *Add a new node*. Créer trois instances vEdge, régler leurs ressources, puis ajouter les VPC et câbler les interfaces.

![Menu PNETLab de création des nœuds Viptela](./menu-pnetlab.png)

*Mémoire, p. 61.* Le menu de création de PNETLab permet de vérifier que les quatre modèles Viptela sont disponibles.

### 02 · Établir la connectivité initiale en CLI

Nous avons renseigné le nom, l’identité logique, le site, l’organisation et le point de contact vBond de chaque composant. Nous avons séparé les interfaces de gestion des interfaces de transport avant de configurer les routeurs DSTR, Internet et MPLS.

OSPF assure la joignabilité dans le réseau de transport. Sur chaque vEdge, les deux interfaces WAN du VPN 0 portent les couleurs `biz-internet` et `mpls`. Cette distinction permet ensuite de suivre les chemins indépendamment. OMP intervient plus tard pour distribuer les routes des agences.

### 03 · Accéder à vManage

Depuis le poste d’administration, nous avons ouvert la console web via le réseau de gestion. Un verrouillage du compte au premier démarrage s’est reproduit après reconstruction de la VM. La mise en place d’un second compte d’administration a permis de poursuivre le déploiement en conservant la configuration.

### 04 · Établir la chaîne de confiance

Dans les paramètres d’administration, nous avons défini l’organisation et l’orchestrateur, puis choisi une autorité de certification d’entreprise. Nous avons créé l’autorité racine dans XCA et importé son certificat public dans vManage. Les équipements disposent ainsi d’une référence commune pour vérifier les certificats présentés.

### 05 · Intégrer et certifier les contrôleurs

Nous avons ajouté vBond et vSmart à l’inventaire. Pour vManage, vSmart et vBond, nous avons généré les demandes de signature (CSR), signé les demandes dans XCA, puis réimporté les certificats correspondants. Nous avons contrôlé leur état avant d’intégrer les routeurs d’agence.

### 06 · Préparer le provisionnement Cisco Plug and Play

Le Smart Account et le Virtual Account ont servi à regrouper les équipements du projet. Dans Plug and Play, nous avons créé un profil de contrôleur associé à vBond et enregistré les vEdge Cloud. L’import du fichier de provisionnement `.viptela` dans *Configuration → Devices → WAN Edge List* a constitué la liste des équipements à intégrer.

### 07 · Activer les routeurs vEdge

Nous avons transféré le certificat racine sur chaque routeur avec WinSCP, installé la chaîne de confiance, puis utilisé les informations de provisionnement propres à chaque instance. La synchronisation de la liste WAN Edge avec les contrôleurs a permis de suivre l’enregistrement des trois routeurs dans vManage.

### 08 · Déployer les modèles de configuration

Un *Feature Template* décrit une fonction, par exemple une interface ou un VPN. Un *Device Template* réunit les fonctions nécessaires à un équipement. Nous avons préparé les modèles des contrôleurs, puis un modèle commun aux trois vEdge.

| Paramètres communs | Variables propres à chaque site |
| --- | --- |
| VPN de service 80, interface LAN, annonces OMP | Identité du routeur, identifiant du site et adresse de passerelle |

Après l’attachement des équipements et la saisie des variables, nous avons relu les différences de configuration avant le déploiement. vManage a indiqué **Success sur les trois vEdge**. Nous avons ensuite vérifié le VPN 80 sur vEdge2, consulté les routes OMP et configuré les postes de test.

### 09 · Appliquer une politique centralisée

Nous avons défini des listes de sites, de points de transport (TLOC) et de VPN. La politique Hub-and-Spoke associée au VPN 80 vise à faire transiter les échanges entre Fès et Tanger par Casablanca. Après prévisualisation, nous avons activé la politique dans vManage.

![Sélection du modèle Hub-and-Spoke dans vManage](./politique-hub-spoke.png)

*Mémoire, p. 116.* Dans le menu *Add Topology*, nous avons choisi *Hub-and-Spoke* avant de désigner Casablanca comme concentrateur.

Trois décisions sont à distinguer. La topologie définit les relations entre sites. La préférence MPLS exprime le chemin souhaité pour les flux prioritaires. La restriction des couleurs limite les combinaisons de transports admises entre routeurs.

### 10 · Valider la maquette

Nous avons commencé par les pings entre VPC, puis examiné les sessions et les routes avant de provoquer une panne. Cet ordre permet de comparer le comportement dégradé à un état initial connu.

## Tests et résultats

| Essai | Méthode | Résultat observé |
| --- | --- | --- |
| 1 · Connectivité | Envoyer des pings depuis les trois LAN | Les postes de Casablanca, Fès et Tanger atteignent les réseaux distants dans les deux sens. |
| 2 · IPsec et BFD | Examiner les sessions de vEdge1 lors du contrôle initial | Quatre sessions actives, soit deux transports vers chacun des deux autres sites. |
| 3 · Routes OMP | Comparer les routes du VPN 80 avec `show ip route omp` avant et après politique | Avant la politique, deux chemins de coût égal sont disponibles. Après activation, les deux restent visibles. Cette vue seule ne prouve pas la priorité effective du MPLS. |
| 4 · Bascule | Couper un transport depuis vManage | BFD détecte la panne. Le trafic passe sur le chemin de secours avec **moins de trois paquets perdus** pendant cet essai. |
| 5 · Supervision | Comparer l’état global et les mesures par tunnel | Trois sites connectés et trois WAN Edge en état normal lors de la capture. |
| 6 · Restriction des couleurs | Simuler un flux ICMP de Fès vers Tanger dans *Simulate Flows* | Quatre combinaisons possibles avant restriction, deux après restriction. |

### Pourquoi quatre chemins deviennent deux

Avec deux transports à chaque extrémité, quatre associations sont possibles. L’option `restrict` élimine les deux associations croisées.

| Départ → arrivée | Avant | Après |
| --- | --- | --- |
| Internet → Internet | Autorisé | Autorisé |
| Internet → MPLS | Autorisé | Exclu |
| MPLS → Internet | Autorisé | Exclu |
| MPLS → MPLS | Autorisé | Autorisé |

Dans *Simulate Flows*, la vue *All Paths* énumère les possibilités. Quand cette option est désactivée, le flux ICMP étudié emprunte le chemin Internet de bout en bout. Cette observation concerne ce flux précis.

### Supervision

![Tableau de bord vManage indiquant trois sites connectés et trois routeurs en état normal](./vmanage-dashboard.png)

*Figure 68 du mémoire, p. 127.* La colonne **Site Health** compte les sites joignables. **WAN Edge Health** donne l’état des équipements. Ces deux indicateurs permettent de distinguer la disponibilité d’un site de la santé de son routeur.

![Graphique de perte par chemin MPLS et Internet dans vManage](./vmanage-loss.png)

*Application-Aware Routing, p. 129.* Les points visibles restent sous 0,5 % de pertes. Cette vue agrégée renseigne sur la qualité des chemins. Le comptage des paquets perdus pendant la coupure provient de l’essai de bascule.

## Diagnostic

### Pourquoi la coupure locale a échoué

Nous avons d’abord tenté de désactiver l’interface MPLS de vEdge1 depuis sa console. Au moment de valider, le routeur a refusé la modification avec le message `system is-vmanaged`. La configuration de cette interface dépendait du modèle centralisé.

![Console de vEdge1 indiquant le refus de la modification locale](./diagnostic-vmanage.png)

*Mémoire, p. 126.* La dernière ligne explique pourquoi la commande locale n’a pas provoqué de coupure.

Nous avons donc désactivé le transport depuis vManage. Cette fois, la modification a été appliquée et nous avons pu observer la détection BFD et la reprise des échanges sur le second chemin. Le refus initial expliquait pourquoi notre première tentative ne provoquait aucune bascule.

## Bilan

Le projet a permis de déployer une configuration commune sur trois agences, de vérifier les routes distribuées par OMP et de suivre les communications lors de la perte d’un transport. Le principal enseignement est de croiser **la configuration demandée, les chemins disponibles et le trafic réellement observé**. Une route présente dans une table ne suffit pas à démontrer le trajet d’une application.

La maquette valide la connectivité IP en laboratoire. Pour évaluer la continuité d’une transaction bancaire, il faudrait également tester des sessions applicatives persistantes, chronométrer plusieurs bascules dans les deux sens et vérifier le passage effectif des flux par le concentrateur. La panne d’un contrôleur et la montée en charge restent aussi à étudier.

**Compétences mobilisées** · Conception WAN, virtualisation PNETLab, OSPF, PKI avec XCA, déploiement par modèles, routage OMP, supervision BFD et diagnostic de bascule.

*Source · Mémoire de fin d’études « Optimisation des réseaux WAN multi-sites à travers une solution SD-WAN », EST de Fès, 2026. Étude et conception p. 18–48, réalisation p. 49–120, validation p. 121–137.*

[Retour au sommaire](#sommaire) · [Portfolio réseau](../) · [Profil GitHub](https://github.com/MouadLagzouli)
