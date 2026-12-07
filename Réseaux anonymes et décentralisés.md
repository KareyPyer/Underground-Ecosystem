# Architecture technique des réseaux anonymes et décentralisés — Analyse défensive approfondie

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Écosystème des Forums et Canaux Underground » et « Outils avancés d'exploration des réseaux P2P ». Il fournit les fondations techniques nécessaires à l'analyse défensive des infrastructures décrites dans ces dossiers.

**Posture** : analyse d'architecte-investigateur orientée compréhension, détection et attribution. Les protocoles, les primitives cryptographiques et les mécanismes de routage sont décrits au niveau de détail nécessaire pour identifier les artefacts réseau, corréler les flux et concevoir des défenses. Aucune procédure d'évasion, aucun exploit, aucun guide d'anonymisation opérationnelle n'est fourni.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Les réseaux anonymes et décentralisés contemporains ne sont pas monolithiques : ils réalisent des **compromis architecturaux distincts** entre anonymat du lecteur, anonymat du serveur, résilience à la censure, performance et déniabilité. TOR optimise pour l'anonymat du client face à un service ; I2P pour la communication pair-à-pair au sein d'un réseau overlay isolé ; IPFS pour la persistance d'adressage par contenu ; Freenet pour la déniabilité cryptographique totale ; ZeroNet pour la persistance hybride ; Session/Threema pour la messagerie à métadonnées réduites. Pour la défense, la compréhension fine de ces architectures est un **multiplicateur de détection** : chaque compromis laisse des artefacts observables (empreintes de port, timing, en-têtes, structures de message) qui permettent de classifier le trafic hostile et d'identifier les infrastructures malveillantes sans avoir à les compromettre.

* * *

## 1. Matrice comparative des architectures

| Technologie | Type de réseau | Modèle d'anonymat | Routage | Adressage | Cas d'usage souterrain dominant |
| --- | --- | --- | --- | --- | --- |
| **TOR v3** | Overlay onion-routing | Fort (client ↔ serveur) | Circuits 3 nœuds + rendez-vous | `.onion` (v3, 56 chars, ed25519) | Services cachés, panels RaaS, escrow |
| **I2P** | Overlay garlic-routing | Moyen (pair-à-pair interne) | Tunnels unidirectionnels + leases | `.b32.i2p` (base32) ou `.i2p` (via jump) | Stockage de dumps, forums fermés |
| **IPFS** | Réseau P2P adressé par contenu | Faible (pas d'anonymat natif) | DHT + requêtes bitswap | CID (multihash, multicodec) | Fuites massives, contenu statique résistant au takedown |
| **Freenet** | Réseau distribué à déniabilité | Très fort (déniabilité totale) | Datastore distribué + clés CHK/SSK | Clés CHK/SSK/USK | Contenu sensible persistant, forums anonymes |
| **ZeroNet** | Réseau hybride P2P+BitTorrent | Faible à moyen | DHT BitTorrent + trackers | Adresses par clé publique | Sites de fuites, blogs sous pseudonyme |
| **DHT (Kademlia, etc.)** | Couche de découverte P2P | Aucun | RPC de découverte | Clé de 160/256 bits | Infrastructure sous-jacente d'IPFS, ZeroNet, torrents |
| **Session** | Messagerie décentralisée | Fort (métadonnées réduites) | Réseau de nœuds de relais (Lokinet/SO) | Session ID (clé publique) | Communications opérationnelles post-2025 |
| **Threema** | Messagerie fédérée | Fort (pas de numéro requis) | Serveurs fédérés + E2EE | Threema ID (8 chars) | Communications opérationnelles à faible empreinte |

🟡 **Lecture** : aucun réseau n'est « parfaitement anonyme ». Chacun expose des signaux exploitables par un observateur disposant de capteurs adaptés et d'une compréhension architecturale fine.

* * *

## 2. TOR v3 : services cachés et onion-routing de nouvelle génération

### 2.1 Architecture du protocole (depuis 2017)

TOR v3 (protocole `rend3` et `hsdir3`) remplace la construction v2 vulnérable à plusieurs attaques cryptographiques et d'enumeration. Les changements fondamentaux :

- **Cryptographie moderne** : remplacement de RSA-1024 par **Ed25519** pour les clés d'identité des services cachés, et **Curve25519** pour l'échange de clés éphémère.
- **Adresses `.onion`** : dérivées directement de la clé publique Ed25519 du service. Format : 56 caractères base32 (35 octets : 32 octets de clé publique + 2 octets de checksum + 1 octet de version).
- **HSDir v3 (Hidden Service Directory)** : la publication des descripteurs de service utilise une **DHT distribuée** plutôt qu'une liste fixe d'autorités, réduisant les points uniques de compromission.
- **Proof of Work optionnel** : introduit en 2023-2024 pour mitiger les attaques par déni de service sur les services cachés.

### 2.2 Cycle de vie d'un service caché v3

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Génération : clé privée Ed25519 → adresse .onion dérivée    │
│     (hash SHA-3 de la clé publique + version)                   │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Publication : le service choisit des HSDirs (nœuds TOR      │
│     choisis par un algorithme déterministe basé sur le temps    │
│     et l'adresse) et y dépose un descripteur chiffré            │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Découverte : le client calcule la même liste de HSDirs      │
│     pour la période courante (epoch de 10 minutes), récupère    │
│     le descripteur (points d'introduction + clé de service)     │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Connexion : le client établit un circuit de rendez-vous     │
│     (rendezvous circuit) et contacte un point d'introduction    │
│     pour négocier la rencontre                                  │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. Communication : circuit de 6 nœuds (3 client → rendez-vous  │
│     → 3 service), chiffrement en couches (oignon)               │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 Cryptographie du descripteur v3

Le descripteur publié sur HSDir est structuré ainsi :

- **Identité du service** : clé publique Ed25519 (`service-auth-key`)
- **Points d'introduction** : liste de 10 nœuds TOR sélectionnés par le service
- **Clés éphémères** : sous-clés signées par la clé maîtresse pour les rotations
- **Chiffrement** : le descripteur est chiffré avec une clé dérivée de l'adresse `.onion` (pour empêcher la lecture par des HSDirs non autorisés)

🟡 **Vecteur de détection défensif** : un observateur disposant de capteurs sur le réseau TOR public peut, par analyse des flux vers les HSDir, détecter la publication répétée de descripteurs depuis un même service (périodicité de ~10 minutes). La **stabilité temporelle** de l'adresse `.onion` est un signal fort d'un service actif et opérationnel.

### 2.4 Faiblesses connues et limites

| Faiblesse | Mécanisme | Statut 2026 |
| --- | --- | --- |
| **Attaques par corrélation de trafic** | Analyse du timing et du volume entre circuit d'entrée et de sortie | Mitigée par padding, mais non éliminée ✓ |
| **Déni de service sur services cachés** | Saturation des points d'introduction ou du nœud de rendez-vous | Mitigée par proof-of-work (depuis 2024) ✓ |
| **Énumération par analyse HSDir** | Un nœud HSDir malveillant peut observer les adresses qu'il sert | Limitée par rotation de descripteurs ✓ |
| **Attaque Sybil sur gardes** | Contrôle d'une fraction des gardes pour observer l'entrée | Mitigée par pinning de garde (10 ans) ✓ |
| **Exposition par métadonnées applicatives** | Un service mal configuré (HTTP headers, erreurs) peut révéler son IP | Fréquent, non protocolaire † |

* * *

## 3. I2P : réseau overlay isolé et garlic-routing

### 3.1 Différences fondamentales avec TOR

Contrairement à TOR, I2P est conçu dès l'origine comme un **réseau overlay autonome** (pas une passerelle vers le web public). Conséquences architecturales :

- **Tunnels unidirectionnels** : contrairement aux circuits TOR bidirectionnels, I2P construit des tunnels distincts pour l'envoi et la réception, ce qui complique les attaques par corrélation.
- **Routage garlic** : plusieurs messages sont regroupés (ail) et chiffrés ensemble, masquant les patterns de taille.
- **Réseau fermé** : par défaut, I2P ne communique pas avec Internet clair ; les « outproxies » vers le web sont opt-in et peu nombreux.
- **Stockage distribué natif** : la DHT intégrée (NetDB) permet la publication de services cachés (« eepsites ») sans infrastructure centralisée.

### 3.2 Architecture du routage

```
┌─────────────────────────────────────────────────────────────────┐
│  Client A                                                        │
│  ├─ Tunnel d'envoi (A → R1 → R2 → R3)                            │
│  └─ Tunnel de réception (R3' → R2' → R1' → A)                    │
│                                                                   │
│  Le chemin de retour est INDEPENDANT du chemin d'envoi.         │
│  Les tunnels sont reconstruits toutes les 10 minutes.           │
└─────────────────────────────────────────────────────────────────┘
```

Chaque tunnel est composé de 3 à 4 nœuds (hops) choisis par l'utilisateur local. Les profils de tunnel sont configurables :

- **High-bandwidth** : pour les eepsites avec fort trafic
- **Low-latency** : pour la messagerie instantanée
- **Shared** : tunnels partagés avec d'autres utilisateurs (par défaut)

### 3.3 NetDB et les eepsites

La **NetDB** est la DHT d'I2P qui stocke :
- Les **RouterInfos** : métadonnées de chaque nœud du réseau (clé, adresse IP, capacités)
- Les **LeaseSets** : informations de contact des destinations (adresses d'eepsites, clés de chiffrement)

Un **eepsite** est identifié par :
- **Adresse base32** : `<hash de la destination>.b32.i2p` (52 caractères, dérivé de la clé publique)
- **Nom `.i2p` humain** : résolu via des jump lists (équivalent DNS décentralisé, maintenu manuellement)

### 3.4 Cryptographie

- **Chiffrement par tunnel** : AES-256 ou ChaCha20 selon la version
- **Échange de clés** : ElGamal 2048 (en cours de migration vers ECIES)
- **Signatures** : DSA-1024 ou Ed25519 pour les RouterInfos
- **Intégrité des messages** : HMAC-SHA256

🟡 **Vecteur de détection défensif** : I2P utilise des ports UDP/TCP typiquement dans la plage **2827** (par défaut) et présente un motif de connexions pair-à-pair dense et régulier. Un observateur réseau peut identifier un nœud I2P actif par :
- Nombre élevé de connexions simultanées (> 50 pairs)
- Trafic UDP dominant avec paquets de taille fixe
- Échanges périodiques de RouterInfo (~ toutes les 60 minutes)

### 3.5 Cas d'usage souterrain 2026

- **Hébergement de dumps massifs** : les eepsites résistent aux takedowns car il n'y a pas d'hébergeur central à contacter.
- **Forums fermés** : utilisés en tandem avec TOR (double-couche) pour les communications les plus sensibles.
- **Stockage de preuves de vie** : les canaris et échantillons sont hébergés sur des eepsites pour garantir leur accessibilité après une revendication.

* * *

## 4. IPFS : InterPlanetary File System et adressage par contenu

### 4.1 Principes fondamentaux

IPFS n'est **pas** un réseau anonyme. C'est un **système de fichiers distribué pair-à-pair** dont l'adressage est basé sur le contenu (Content Addressing). Implications :

- Tout fichier est identifié par le **hachage cryptographique de son contenu** (CID : Content Identifier).
- Modifier un seul bit d'un fichier produit un CID totalement différent.
- L'adressage est **permanent et déniéable** : quiconque possède le fichier peut l'héberger, et le CID reste valide.

### 4.2 Structure d'un CID

Un CID est composé de plusieurs parties encodées en multiformats :

```
CID = <version> <multicodec> <multihash>
      v1        raw/dag-pb   SHA-256 / BLAKE3 / etc.
```

Exemple : `bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi`
- `b` : préfixe base32 (base32lower)
- `afy` : version CID v1, codec dag-pb
- `beig...` : hachage SHA-256 encodé

### 4.3 Protocoles sous-jacents

| Protocole | Fonction |
| --- | --- |
| **libp2p** | Couche réseau P2P, gestion des transports, NAT traversal |
| **Bitswap** | Protocole de transfert de blocs entre pairs |
| **DHT Kademlia** | Découverte des pairs possédant un CID donné |
| **IPLD** | Modèle de données graphe (Directed Acyclic Graph) |
| **GossipSub** | Publication/abonnement pour les mises à jour de contenu |

### 4.4 Cycle de récupération d'un fichier

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Client demande CID X via requête DHT (FIND_NODE + GET_VALUE) │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. DHT retourne liste de peers possédant X (Provider Records)  │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Client établit connexions Bitswap avec plusieurs peers      │
│     et demande les blocs manquants (WANTLIST)                   │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Blocs reçus, vérification de l'intégrité par hachage        │
│     (merkle tree), assemblage du fichier complet                │
└─────────────────────────────────────────────────────────────────┘
```

### 4.5 Implications pour la défense

IPFS laisse des **artefacts extrêmement exploitables** pour l'investigation :

- **Preuve d'antériorité** : le CID d'un document publié sur IPFS est une preuve cryptographique de son existence à une date donnée (horodatage par le nœud de publication).
- **Traçabilité des fournisseurs** : un observateur qui interroge la DHT peut obtenir la liste des **Provider Records** (pairs qui hébergent le CID), révélant l'infrastructure de distribution.
- **Fingerprinting de contenu** : des documents partiellement modifiés partagent des blocs communs (via le DAG IPLD), permettant de relier des fuites successives.
- **Pas d'anonymat** : les adresses IP des nœuds hébergeant un CID sont publiquement interrogables via la DHT.

🟡 **Règle d'investigation** : une fuite publiée sur IPFS doit immédiatement faire l'objet d'une requête DHT pour lister les pairs fournisseurs, d'un téléchargement complet pour archivage probatoire, et d'une recherche d'indices dans les métadonnées des blocs.

### 4.6 Cas d'usage souterrain

- **Publication de dumps après compromission** : un groupe publie un lien IPFS dans un canal Telegram. Le CID peut être copié, ré-hébergé et devient pratiquement impossible à supprimer.
- **Preuves de concept d'extorsion** : un échantillon de données est hébergé sur IPFS avec un CID fourni à la victime pour démontrer la possession réelle.

* * *

## 5. Freenet : réseau à déniabilité cryptographique totale

### 5.1 Concept fondamental

Freenet est le réseau qui pousse le plus loin le principe de **déniabilité** : un nœud Freenet ne peut **pas** prouver qu'il connaît le contenu qu'il stocke. Chaque fichier est chiffré et fragmenté, et chaque nœud ne possède que des fragments dont il ne connaît ni le sens ni l'origine.

### 5.2 Architecture : deux modes de réseau

- **Opennet** : réseau public, les pairs sont découverts automatiquement. Plus accessible, mais offre une déniabilité réduite.
- **Darknet** : réseau sur invitation stricte (friends-of-friends), où les pairs ne se connectent qu'à des personnes dont ils connaissent la clé publique. Déniabilité maximale, réseau plus petit.

### 5.3 Types de clés et adressage

| Type de clé | Structure | Usage |
| --- | --- | --- |
| **CHK** (Content Hash Key) | `CHK@<hash>,<cryptkey>,<taille>` | Fichiers statiques anonymes, adressés par contenu |
| **SSK** (Signed Subspace Key) | `SSK@<pubkey>/<path>` | Espaces personnels signés, permettant la mise à jour |
| **USK** (Updateable Subspace Key) | `USK@<pubkey>/<path>/<version>` | Contenu versionné (équivalent d'un site web mis à jour) |

### 5.4 Mécanisme de stockage

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Insertion d'un fichier : chiffrement AES + fragmentation     │
│     en blocs (typiquement 32 Ko), hachage de chaque bloc        │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Les blocs sont insérés dans le datastore distribué via       │
│     routage à clé (key-based routing). Chaque bloc est routé     │
│     vers les nœuds dont l'identifiant est proche du hash du bloc │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Chaque nœud stocke le bloc dans son datastore local          │
│     (taille configurable, souvent 1-10 Go), sans savoir ce      │
│     qu'il contient                                                │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Récupération : requête par clé, routage inverse,              │
│     assemblage des blocs, déchiffrement                           │
└─────────────────────────────────────────────────────────────────┘
```

### 5.5 Cryptographie

- **Chiffrement** : AES-256 en mode CTR, avec clé dérivée du hash du contenu (CHK) ou fournie séparément.
- **Signatures** : Ed25519 pour les SSK et USK.
- **Hachage** : SHA-256 pour l'adressage par contenu.

### 5.6 Implications pour la défense

La déniabilité de Freenet est un défi majeur pour l'investigation :

- **Pas de Provider Records** : contrairement à IPFS, il n'y a pas de mécanisme pour lister publiquement les nœuds hébergeant un contenu donné.
- **Pas de métadonnées de contenu** : les fragments sont chiffrés ; un nœud saisi ne révèle pas le contenu stocké.
- **Requêtes visibles** : un observateur réseau peut détecter des connexions au port **9481** (par défaut) et le motif de requêtes à clé, mais ne peut pas les corréler à un contenu spécifique.

🟡 **Stratégie défensive** : face à Freenet, l'investigation doit se concentrer sur :
1. **L'analyse du côté client** : identifier le nœud qui a initialement inséré le contenu (par analyse de timing ou infiltration ciblée).
2. **La corrélation avec d'autres canaux** : les clés CHK/SSK/USK sont souvent publiées sur des canaux Clearnet ou Telegram ; elles peuvent être tracées.
3. **La surveillance des forums Freenet** : Freenet héberge des forums internes (FMS) et des microblogs (Flog) dont les métadonnées de publication peuvent être analysées.

### 5.7 Cas d'usage souterrain

- **Forums anonymes (FMS)** : système de messagerie asynchrone utilisé pour des discussions sensibles.
- **Bibliothèques de contenu interdit** : stockage pérenne de documents, sans possibilité de takedown.
- **Communication à déniabilité forte** : groupes cherchant à éviter toute corrélation possible.

* * *

## 6. ZeroNet : hybridation P2P + BitTorrent

### 6.1 Architecture hybride

ZeroNet combine plusieurs technologies :

- **Adressage par clé publique** : chaque site (ZeroNet site) est identifié par une clé publique ECDSA (adresse Bitcoin-like, 26 caractères base58).
- **Distribution BitTorrent** : le contenu du site est distribué via un tracker BitTorrent et la DHT BitTorrent.
- **Signature cryptographique** : les mises à jour du site sont signées par la clé privée du propriétaire.
- **Persistance locale** : chaque visiteur devient un hébergeur du site (mécanisme « always-online »).

### 6.2 Structure d'un site ZeroNet

```
site/
├── content.json          # Manifeste signé (liste des fichiers, hash, propriétaires)
├── index.html            # Page d'accueil
├── css/                  # Ressources statiques
├── js/                   # Scripts
├── data/                 # Données dynamiques (JSON, SQLite)
└── users/                # Contenu généré par les utilisateurs (signé)
```

Le `content.json` contient :
- **Liste des fichiers** avec leurs hash SHA-512
- **Clé publique** du propriétaire
- **Signature** ECDSA du manifeste
- **Peer list** initiale pour bootstrapper la découverte
- **Port optionnel** (généralement 15441)

### 6.3 Mécanisme de découverte

1. **Bootstrapping** : le client se connecte aux trackers BitTorrent listés dans le `content.json`.
2. **DHT BitTorrent** : découverte des pairs possédant les fichiers du site.
3. **P2P direct** : téléchargement des fichiers manquants.
4. **Mises à jour** : les clients vérifient périodiquement les nouveaux `content.json` auprès des pairs.

### 6.4 Implications pour la défense

ZeroNet présente des avantages d'investigation notables par rapport à Freenet :

- **Adresses publiques** : les adresses de sites ZeroNet sont publiquement listées sur des trackers et des annuaires communautaires.
- **Port visible** : le port **15441** (par défaut) et les ports UDP BitTorrent (6881-6889) sont observables.
- **Métadonnées riches** : le `content.json` contient la liste exacte des fichiers, permettant le fingerprinting.
- **Hébergeurs identifiés** : les clients ZeroNet exposent souvent leur adresse IP publiquement dans le protocole.

🟡 **Vecteur de détection** : un observateur réseau peut identifier un nœud ZeroNet par :
- Connexions sortantes vers le port 15441 (WebSocket + HTTP)
- Trafic BitTorrent associé à des infohashes correspondants à des sites connus
- Requêtes DNS pour les trackers BitTorrent listés

### 6.5 Cas d'usage souterrain

- **Blogs et forums pseudo-anonymes** : populaires parmi les acteurs cherchant une persistance facile sans l'infrastructure lourde de Freenet.
- **Publication de revendications** : certains groupes utilisent ZeroNet pour publier des manifestes et des échantillons de données.

* * *

## 7. Réseaux DHT : Kademlia et protocoles de découverte

### 7.1 Rôle architectural

Les DHT (Distributed Hash Tables) sont l'**infrastructure de découverte** sous-jacente à de nombreux réseaux anonymes et P2P :

- **TOR v3** : utilise une DHT pour la distribution des descripteurs de services cachés.
- **I2P** : NetDB est une DHT propriétaire.
- **IPFS** : utilise une DHT Kademlia (libp2p).
- **ZeroNet** : utilise la DHT BitTorrent.
- **Freenet** : utilise un routage à clé propriétaire (pas une DHT au sens strict).

### 7.2 Kademlia : principes

Kademlia est le protocole DHT le plus répandu (BitTorrent Mainline DHT, IPFS, Ethereum). Principes :

- **Identifiants** : chaque nœud et chaque clé a un identifiant de 160 bits (SHA-1) ou 256 bits (SHA-256).
- **Distance XOR** : la « distance » entre deux nœuds est le XOR de leurs identifiants. Plus la distance est petite, plus les nœuds sont « proches ».
- **k-buckets** : chaque nœud maintient des tables de contacts (k-buckets) indexées par distance. Le bucket i contient des contacts dont la distance est dans [2^i, 2^(i+1)).
- **Requêtes RPC** : PING, STORE, FIND_NODE, FIND_VALUE.

### 7.3 Protocoles spécifiques

| DHT | Taille d'ID | Chiffrement | Transport |
| --- | --- | --- | --- |
| **BitTorrent Mainline** | 160 bits | Non | UDP port 6881+ |
| **IPFS** | 256 bits (libp2p peer ID) | TLS 1.3 sur transport | TCP/QUIC/WebSocket |
| **I2P NetDB** | Variable (clé publique) | Propriétaire | Propriétaire (I2P tunnels) |
| **Ethereum Discv5** | 256 bits | ECIES sur ENR | UDP port 30303+ |

### 7.4 Vecteurs de détection et d'investigation

Les DHT sont une **mine d'informations** pour l'investigateur :

- **Énumération de pairs** : un client DHT peut interroger la table pour obtenir la liste complète des nœuds hébergeant une clé (dans IPFS) ou participant à un torrent.
- **Analyse de topologie** : en observant les requêtes DHT, on peut reconstruire la topologie d'un réseau et identifier les nœuds centraux (supernodes).
- **Corrélation temporelle** : les requêtes DHT sont datées et peuvent être corrélées avec d'autres événements (publication d'une revendication).

🟡 **Exemple d'investigation défensive** : pour une fuite publiée sur IPFS avec le CID `bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi` :
1. Lancer une requête `GET_PROVIDERS` sur la DHT IPFS.
2. Récupérer la liste des adresses IP des nœuds hébergeant le contenu.
3. Analyser ces adresses (ASN, géolocalisation, historique de réputation).
4. Rechercher dans les logs internes si ces adresses ont été contactées par des systèmes de l'organisation.

* * *

## 8. Session : messagerie décentralisée à métadonnées réduites

### 8.1 Architecture

Session est une messagerie instantanée conçue pour minimiser les métadonnées collectées :

- **Pas de numéro de téléphone** : l'identifiant utilisateur est une clé publique Ed25519 (Session ID, 66 caractères hex).
- **Réseau de nœuds de relais (Service Nodes)** : inspiré de Lokinet (overlay basé sur LLARP), les messages transitent par des nœuds qui ne peuvent pas corréler expéditeur et destinataire.
- **Chiffrement** : Signal Protocol (Double Ratchet) pour les conversations 1:1, MLS (Messaging Layer Security) pour les groupes.
- **Stockage décentralisé** : les messages sont stockés temporairement sur des Service Nodes (max 14 jours) et récupérés par le destinataire à la connexion.

### 8.2 Protocole de messagerie

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Alice génère Session ID A (clé publique Ed25519)              │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Alice établit session X3DH avec Bob (clé publique B)          │
│     échange initial de clés éphémères                            │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Message chiffré avec Signal Double Ratchet, routé via        │
│     3 Service Nodes (path onion)                                 │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Bob récupère le message à la prochaine connexion             │
└─────────────────────────────────────────────────────────────────┘
```

### 8.3 Service Nodes et Lokinet

Les **Service Nodes** sont rémunérés en tokens $OXEN pour :
- Relayer les messages
- Stocker temporairement les messages hors-ligne
- Fournir l'infrastructure de Lokinet (overlay network sous-jacent)

Exigences pour devenir Service Node :
- Stake de 15 000 $OXEN (verrouillé)
- Uptime > 98 %
- Bande passante minimale

🟡 **Vecteur de détection** : un Service Node expose des ports spécifiques :
- **22021/TCP** : stockage de messages
- **22022/UDP** : quorum et gossip
- **22023/UDP** : communications Lokinet

Un observateur peut identifier les Service Nodes par leur comportement (stake on-chain, port fingerprinting).

### 8.4 Implications pour la défense

Session offre un **anonymat fort mais pas parfait** :

- **Métadonnées limitées** : seul le Service Node d'entrée connaît l'IP d'Alice, seul le Service Node de sortie connaît le Session ID de Bob. Aucun nœud ne connaît les deux.
- **Preuve de communication** : les messages sont stockés temporairement, mais un observateur avec accès au réseau peut détecter le motif de communication entre Service Nodes.
- **Groupes** : depuis 2025, Session utilise MLS pour les groupes, ce qui expose plus de métadonnées que le Double Ratchet en 1:1 (notamment la liste des membres dans les messages de groupe).

🟡 **Stratégie défensive** : face à Session, l'investigation doit se concentrer sur :
1. **Analyse du comportement client** : détection d'installation sur les postes de travail (empreintes de fichiers, connexions aux bootstrap nodes).
2. **Corrélation temporelle** : les communications Session laissent des artefacts de timing exploitables si corrélées avec d'autres événements.
3. **Analyse des messages récupérés** : si un endpoint Session est saisi, les messages stockés localement peuvent être extraits (base SQLite chiffrée, clé dérivée du PIN).

### 8.5 Cas d'usage souterrain

- **Remplacement de Telegram/Signal** : groupes cherchant à éviter la centralisation et la collecte de métadonnées.
- **Communications opérationnelles** : coordination d'attaques, négociations de ransomwares.

* * *

## 9. Threema : messagerie fédérée à identité découplée

### 9.1 Architecture

Threema est une messagerie instantanée suisse qui a ouvert son protocole et son client en 2023-2024. Caractéristiques :

- **Threema ID** : identifiant de 8 caractères alphanumériques (ex: `A1B2C3D4`), créé lors de l'installation sans téléphone ni email requis.
- **Chiffrement** : NaCl (librairie cryptographique), protocole propriétaire mais documenté.
- **Serveurs fédérés** : Threema GmbH opère les serveurs principaux, mais le protocole permet la fédération (pas encore largement adoptée en 2026).
- **Modes d'usage** : Threema standard (grand public), Threema Work (entreprise), Threema Libre (version open-source sans GCM/APNs).

### 9.2 Protocole cryptographique

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Génération du Threema ID : paire de clés Ed25519            │
│     (clé publique = ID, hachée et encodée en 8 caractères)       │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Échange de clés : chaque client envoie sa clé publique        │
│     au serveur lors de l'enregistrement                           │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Chiffrement de bout en bout : NaCl box (Curve25519 + XSalsa20 │
│     + Poly1305) pour chaque message                              │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Routage : les messages chiffrés transitent par le serveur     │
│     Threema, qui ne peut pas les déchiffrer                      │
└─────────────────────────────────────────────────────────────────┘
```

### 9.3 Threema Libre vs Threema standard

- **Threema Libre** : remplace les services Google (GCM) et Apple (APNs) par des mécanismes alternatifs (polling, WebSocket). Plus respectueux de la vie privée, mais nécessite une connexion active.
- **Threema standard** : utilise GCM/APNs pour les notifications push, ce qui expose des métadonnées à Google/Apple.

### 9.4 Implications pour la défense

Threema offre un **anonymat fort au niveau de l'identité**, mais pas au niveau des métadonnées réseau :

- **Pas de numéro requis** : contrairement à Signal, Threema ne nécessite pas de numéro de téléphone, ce qui rend l'attribution plus difficile.
- **Serveurs centralisés** : les messages transitent par les serveurs de Threema GmbH (en Suisse), ce qui permet théoriquement la collecte de métadonnées (qui communique avec qui, quand).
- **Preuve de confiance** : Threema utilise un système de « niveaux de confiance » basé sur la vérification mutuelle des identités (scan de QR code en présentiel), ce qui crée des liens sociaux exploitables.

🟡 **Vecteur de détection** : un observateur réseau peut identifier un client Threema par :
- Connexions aux serveurs Threema : `*.threema.ch` (généralement port 443/TLS)
- Motif de polling pour les notifications (si Threema Libre)
- Requêtes DNS spécifiques

### 9.5 Cas d'usage souterrain

- **Communications à faible empreinte** : groupes cherchant une messagerie sans inscription visible et sans numéro de téléphone.
- **Communications inter-organisationnelles** : échanges entre affiliés de ransomwares.
- **Alternative post-Signal** : après les controverses sur Signal en 2024-2025 (métadonnées, collecte), certains groupes ont migré vers Threema.

* * *

## 10. Matrice des artefacts détectables

Pour l'investigateur, chaque réseau laisse des **artefacts observables** à différents niveaux du stack réseau.

### 10.1 Artefacts réseau

| Technologie | Ports typiques | Motif de trafic | Empreinte TLS |
| --- | --- | --- | --- |
| **TOR v3** | 9001, 9030, 443 (bridges) | Circuits chiffrés, taille variable | Certificate TOR spécifique |
| **I2P** | 2827 (UDP/TCP) | Connexions P2P denses, paquets fixes | Non-TLS, protocole propriétaire |
| **IPFS** | 4001 (TCP/QUIC), 8080 (gateway) | Requêtes Bitswap, DHT | Libp2p fingerprint |
| **Freenet** | 9481 (UDP/TCP) | Requêtes à clé, taille variable | Protocole propriétaire |
| **ZeroNet** | 15441 (TCP), 6881-6889 (BT) | WebSocket + BitTorrent | Non-TLS (sauf gateway) |
| **DHT BitTorrent** | 6881+ (UDP) | PING, FIND_NODE, GET_PEERS | bencode encoding |
| **Session** | 22021-22023 (TCP/UDP) | Relai de messages, gossip | Lokinet protocol |
| **Threema** | 443 (HTTPS) | Polling, envoi de messages | Certificate Threema GmbH |

### 10.2 Artefacts de fichier et de contenu

| Technologie | Fingerprinting possible | Preuve d'antériorité | Attribution possible |
| --- | --- | --- | --- |
| **TOR v3** | Adresse `.onion` stable | Oui (publication de descripteur) | Faible (sauf fuite d'IP) |
| **I2P** | Adresse `.b32.i2p` stable | Oui (LeaseSet) | Faible |
| **IPFS** | CID (hachage de contenu) | **Forte** (horodatage DHT) | Moyenne (Provider Records) |
| **Freenet** | Clé CHK/SSK | Oui (insertion datée) | Très faible |
| **ZeroNet** | Adresse Bitcoin-like | Oui (signature ECDSA) | Moyenne (trackers) |
| **Session** | Session ID (clé publique) | Oui (timestamping) | Faible |
| **Threema** | Threema ID | Oui (horodatage serveur) | Faible |

### 10.3 Vecteurs d'attribution indirecte

L'attribution d'un acteur à travers ces réseaux repose rarement sur la cryptographie seule. Les vecteurs dominants :

1. **Erreurs opérationnelles** : réutilisation d'adresses email, de pseudonymes, de portefeuilles crypto.
2. **Métadonnées applicatives** : fuite d'IP par headers HTTP, erreurs de configuration.
3. **Corrélation temporelle** : activité sur un réseau coïncidant avec des événements du monde clair.
4. **Analyse de contenu** : style rédactionnel, connaissances spécifiques, canaris insérés.
5. **Infiltration contrôlée** : recrutement d'un membre ou compromission d'un endpoint.

🟡 **Règle d'investigation** : ne jamais compter sur une attribution purement technique. L'investigation défensive combine toujours : artefacts réseau + analyse de contenu + corrélation contextuelle + intelligence humaine.

* * *

## 11. Ingénierie de détection défensive

### 11.1 Télémétrie à collecter

| Source | Événements clés | Fréquence de collecte |
| --- | --- | --- |
| **Passerelles réseau** | Connexions vers ports typiques des réseaux anonymes | Temps réel |
| **DNS** | Requêtes vers des trackers BitTorrent, DHT bootstrap, .onion résolution | Temps réel |
| **Proxys** | Trafic vers des gateways IPFS publics (ipfs.io, cloudflare-ipfs.com) | Temps réel |
| **Endpoints (EDR)** | Installation de clients TOR/I2P/Session, processus associés | Temps réel |
| **NetFlow/sFlow** | Motifs de connexions pair-à-pair denses (I2P, DHT) | 5 min |
| **Fournisseurs CTI** | Listes de nœuds TOR/I2P, adresses connues pour héberger du contenu souterrain | Quotidien |

### 11.2 Logique de détection

| Réseau | Règle de détection | Priorité | Faux positifs |
| --- | --- | --- | --- |
| **TOR v3** | Connexion sortante vers 9001 ou utilisation de bridges TOR | Moyenne | Utilisateurs légitimes (censure) |
| **I2P** | Trafic UDP dense sur port 2827, connexions P2P > 50 | Moyenne | Applications P2P légitimes |
| **IPFS** | Requêtes vers gateway IPFS ou port 4001 sortant | Haute | Développeurs, outils légitimes |
| **Freenet** | Trafic sur port 9481, processus freenet.jar | Haute | Faible |
| **ZeroNet** | Trafic sur port 15441, processus zeronet | Haute | Faible |
| **DHT BT** | Trafic UDP 6881+ avec motifs bencode | Faible | Torrents légitimes |
| **Session** | Connexions aux bootstrap nodes Session | Haute | Faible |
| **Threema** | Connexions à *.threema.ch | Moyenne | Utilisateurs légitimes |

### 11.3 Investigation proactive

Une fois un artefact détecté, l'investigation suit une méthodologie structurée :

1. **Préservation** : capture des flux réseau (PCAP), snapshots des endpoints.
2. **Enrichissement** : corrélation avec les listes CTI, bases WHOIS, ASN.
3. **Analyse de contenu** : si un CID IPFS ou une clé Freenet est identifié, récupération du contenu pour analyse.
4. **Reconstruction de timeline** : établissement de la chronologie d'activité, corrélation avec d'autres événements.
5. **Attribution** : combinaison des indices techniques, comportementaux et contextuels.

🟡 **Principe** : l'investigation défensive doit rester dans un cadre légal strict. L'interrogation de DHT publiques est généralement légale (collecte passive) ; le téléchargement de contenu potentiellement illicite (CSAM) est strictement interdit et nécessite une procédure spécifique.

* * *

## 12. Défense : architecture et maturité

### 12.1 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Blocage ou journalisation des connexions vers les ports connus des réseaux anonymes (9001, 2827, 4001, 9481, 15441).
- Surveillance des requêtes DNS vers les trackers et bootstrap nodes.
- Sensibilisation des utilisateurs aux risques liés aux messageries anonymes.

**Niveau 2 : Détection structurée**
- Détection par signature et comportement (IDS/IPS, EDR).
- Intégration de feeds CTI pour les nœuds connus.
- Investigation proactive des artefacts détectés (analyse de PCAP, corrélation).
- Utilisation de passerelles DNS filtrantes pour bloquer les résolutions de gateways IPFS publics.

**Niveau 3 : Capacité proactive et résiliente**
- Honeytokens conçus pour être détectés s'ils sont publiés sur IPFS/Freenet (CID spécifiques).
- Analyse comportementale fine pour détecter les usages détournés (ex: utilisation de TOR depuis un poste serveur).
- Collaboration avec les fournisseurs CTI et les forces de l'ordre pour l'investigation d'infrastructures souterraines.
- Exercices réguliers de simulation (tabletop « fuite publiée sur IPFS »).

### 12.2 Test express en huit questions

1. Détectez-vous les connexions sortantes vers les ports TOR (9001), I2P (2827), IPFS (4001) ?
2. Avez-vous des règles pour identifier le trafic de messagerie Session/Threema ?
3. Pouvez-vous identifier un endpoint qui installe un client ZeroNet ou Freenet ?
4. Votre SOC sait-il interpréter une requête DHT BitTorrent et la corréler à un contexte métier ?
5. Avez-vous une procédure pour traiter la découverte d'un CID IPFS contenant des données sensibles ?
6. Vos passerelles réseau bloquent-elles les connexions vers les outproxies TOR/I2P connus ?
7. Disposez-vous de capteurs pour observer le trafic P2P dense (I2P, DHT) ?
8. Votre équipe juridique a-t-elle validé le périmètre légal de l'investigation sur ces réseaux ?

* * *

## 13. Annexes opérationnelles

### 13.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Bitswap** | Protocole de transfert de blocs dans IPFS, basé sur des listes de requêtes (WANTLIST). |
| **Bootstrap nodes** | Nœuds initiaux permettant à un client de rejoindre un réseau P2P (TOR, IPFS, DHT). |
| **CID** | Content Identifier : identifiant d'un fichier dans IPFS, dérivé du hachage de son contenu. |
| **CHK** | Content Hash Key : type de clé Freenet pour les fichiers statiques anonymes. |
| **DHT** | Distributed Hash Table : table de hachage distribuée pour la découverte pair-à-pair. |
| **Eepsite** | Site web hébergé sur le réseau I2P (équivalent des services cachés .onion de TOR). |
| **Garlic routing** | Variante du onion-routing utilisée par I2P, regroupant plusieurs messages. |
| **LeaseSet** | Structure I2P contenant les informations de contact d'une destination. |
| **MLS** | Messaging Layer Security : protocole de chiffrement de groupe moderne (RFC 9420). |
| **NaCl** | Networking and Cryptography Library : librairie cryptographique utilisée par Threema. |
| **Onion routing** | Technique de routage par couches de chiffrement successives (TOR). |
| **Outproxy** | Passerelle permettant de quitter un réseau anonyme (TOR, I2P) vers le web public. |
| **Provider Record** | Enregistrement DHT indiquant qu'un nœud héberge un CID donné (IPFS). |
| **Service Node** | Nœud d'infrastructure rémunéré du réseau Session (relai, stockage). |
| **SSK** | Signed Subspace Key : type de clé Freenet pour les espaces signés et mis à jour. |
| **USK** | Updateable Subspace Key : type de clé Freenet pour les contenus versionnés. |

### 13.2 Points à vérifier avant diffusion externe

01. **Cadre légal** : s'assurer que l'investigation des réseaux anonymes respecte les législations locales (CNIL, RGPD, cadre pénal).
02. **Contenu sensible** : les CID IPFS ou clés Freenet récupérés lors d'investigations peuvent contenir du contenu illicite (CSAM). Des procédures strictes de manipulation doivent être en place.
03. **Marquage TLP** : ce document est TLP:CLEAR. Tout artefact d'investigation en cours doit être extrait et re-marqué TLP:AMBER ou TLP:RED.
04. **Pas d'exploitation** : aucune technique d'exploitation des faiblesses protocolaires ne doit être détaillée dans ce document.

### 13.3 Références et standards (décembre 2026)

- **TOR v3** : `tor-spec.txt`, `rend-spec-v3.txt` (spec.torproject.org)
- **I2P** : Documentation officielle (i2pd.readthedocs.io)
- **IPFS** : Specs IPFS (specs.ipfs.tech), libp2p docs (docs.libp2p.io)
- **Kademlia** : « Kademlia: A Peer-to-peer Information System Based on the XOR Metric » (Maymounkov & Mazières, 2002)
- **MLS** : RFC 9420 (Messaging Layer Security)
- **Session** : White paper Session Protocol (getsession.org/whitepaper)
- **Threema** : Threema Cryptography Whitepaper (threema.ch/press-files)

---

*Ce dossier est une carte technique : datée, sourcée autant que possible, et explicite sur ce qu'elle ne sait pas. L'objectif est de fournir aux équipes de défense (SOC, CTI, investigateurs) la profondeur architecturale nécessaire pour naviguer ces écosystèmes, détecter leurs artefacts et mener des investigations probantes dans un cadre légal strict.*
