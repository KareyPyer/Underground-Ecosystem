# Écosystème des Forums et Canaux Underground (Clearnet, Darknet, Messageries) — Cartographie, infiltration, détection et investigation

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Commerce clandestin de Bases de Données », « Outils avancés d'exploration des réseaux P2P » et « Veille Marché Souterrain & Menaces IA ». Il reprend leur légende épistémique et leur posture défensive.

**Posture** : analyse d'investigateur orientée détection, preuve et réponse. Les architectures et les dynamiques de ces espaces sont décrites au niveau utile pour concevoir des défenses, mener une enquête de CTI (Cyber Threat Intelligence) et évaluer la crédibilité d'une menace. Aucune procédure d'infiltration illégale, aucun guide d'achat de marchandises illicites, aucune méthode de contournement des mesures de sécurité des plateformes n'est fournie.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

L'« Underground » n'est plus un lieu monolithique caché dans les tréfonds du réseau. C'est un **écosystème hybride, fragmenté et stratifié**. La valeur a migré des marchés anonymes et sans confiance du Darknet pur (ère Silk Road) vers des espaces **semi-publics à forte réputation** (canaux Telegram, forums Clearnet sur invitation). Le Darknet (TOR, I2P) n'a pas disparu : il a été relégué au rôle d'infrastructure de soutien résiliente (hébergement de dumps massifs, escrow, communication de crise), tandis que la vitrine commerciale et la négociation se déroulent sur des plateformes de messagerie grand public. La défense ne surveille plus un « forum » : elle cartographie un graphe de réputation, de flux de communication et d'infrastructure d'hébergement.

* * *

## 1. Périmètre et taxonomie des espaces

### 1.1 Typologie des espaces d'échange souterrains

| Type d'espace | Technologies / Protocoles 2026 | Valeur pour les acteurs malveillants | Surface de visibilité pour la défense |
| --- | --- | --- | --- |
| **Forums Clearnet (semi-publics)** | Stack web classique (XenForo, etc.), hébergés sur des FAI tolérants (Bulletproof hosting) | Élevée (réputation, recrutement, vente de services RaaS/FaaS) | Haute (indexation partielle, scraping accessible) |
| **Canaux/Groupes de messagerie** | Telegram (majoritaire), Discord (éphémère), Session, Threema | Très élevée (reach immédiat, bots de vente automatisés, faible barrière à l'entrée) | Moyenne à Haute (API publique pour les canaux, privée pour les groupes fermés) |
| **Marchés Darknet (DNM)** | Services cachés TOR (v3), I2P (eepsites) | Élevée pour les biens physiques ou les données hautement sensibles (anonymat fort) | Faible (nécessite des outils spécifiques, risque de honeypots) |
| **Stockage décentralisé / P2P** | IPFS, Freenet, ZeroNet, réseaux DHT | Critique pour la résilience des fuites de données (impossibilité de takedown centralisé) | Moyenne (nécessite des outils d'exploration P2P, voir dossier dédié) |
| **Forums sur invitation (Invite-only)** | Clearnet ou TOR, accès par parrainage ou preuve de compétence | Très élevée (qualité des données, confiance élevée, prix élevés) | Très faible (nécessite une infiltration ou une fuite interne) |

🟡 **Point d'attention** : Telegram est devenu l'épine dorsale du cybercrime de masse. Sa facilité d'utilisation, ses API robustes et ses fonctionnalités de bots en font la plateforme de choix pour la vente de « combos », de logs et d'accès, reléguant les forums traditionnels à un rôle de support technique ou de validation de réputation.

* * *

## 2. Évolution de l'écosystème 2019 → 2026

### 2.1 Cinq âges des espaces underground

| Âge | Période | Espace dominant | Mécanisme de confiance | Illustration |
| --- | --- | --- | --- | --- |
| **1. Anonymat pur** | 2013–2017 | Marchés TOR (Silk Road, AlphaBay) | PGP obligatoire, Escrow natif, pseudonymes stricts | Silk Road, AlphaBay † |
| **2. Normalisation Clearnet** | 2018–2021 | Forums Clearnet ouverts ou semi-ouverts | Système de « vouch » (parrainage), réputation du compte | RaidForums, Nulled, BreachForums (v1) † |
| **3. Migration vers la messagerie** | 2022–2023 | Canaux et groupes Telegram | Vente par bots automatisés, réputation du canal, administrateurs connus | Montée en puissance des "shop bots" Telegram ✓ |
| **4. Fragmentation et répression** | 2024–2025 | Éclatement des grands forums | Méfiance accrue, migration vers des espaces fermés (Discord privés, Session) | Saisies de BreachForums, arrestation d'admins de XSS.is ✓✓ |
| **5. Hybridation résiliente (2026)** | 2026 | Vitrine Telegram + Stockage I2P/IPFS + Escrow TOR | Confiance distribuée, utilisation de canaris et de preuves cryptographiques | Campagnes de vente de données avec liens de téléchargement I2P ✓ |

### 2.2 Chiffres clés 2026

- **Fragmentation des forums** : Depuis les perturbations majeures de 2024-2025, le nombre de forums actifs de plus de 10 000 membres a chuté de 40 %, au profit d'une augmentation de 300 % des canaux Telegram spécialisés ✓✓.
- **Automatisation** : Plus de 60 % des ventes de données de faible valeur (combos, logs infostealer) sur Telegram sont gérées par des bots automatisés avec intégration de passerelles de paiement crypto ✓.
- **Bruit et bluff** : Conformément aux observations de l'ANSSI, environ 65 % des « preuves » de fuites publiées sur ces canaux sont des recyclages d'anciennes fuites ou des tentatives d'extorsion sans donnée réelle (bluff) ✓✓.

* * *

## 3. Focus Texture : Anatomie technique du DarkNet et des réseaux anonymes

Bien que la vitrine se soit déplacée vers le Clearnet et Telegram, le DarkNet reste l'infrastructure de confiance et de résilience pour les opérations sensibles.

### 3.1 TOR (The Onion Router)
- **Services cachés (v3)** : Adresses en `.onion` de 56 caractères. En 2026, la configuration par défaut est plus robuste, mais les services cachés restent vulnérables aux attaques par déni de service (DDoS) en raison de la topologie du réseau (les gardes et les nœuds de rendu peuvent être saturés).
- **Usage 2026** : Principalement utilisé pour les panneaux de contrôle (panel) des ransomwares, les services d'escrow (tiers de confiance) et les communications de crise des administrateurs de forums. Moins pour la vente au détail de masse.

### 3.2 I2P (Invisible Internet Project)
- **Architecture** : Routage « à l'ail » (garlic routing), optimisé pour les communications pair-à-pair (P2P) et les services cachés (eepsites). Contrairement à TOR, I2P est un réseau overlay isolé, ce qui le rend intrinsèquement plus résistant à la cartographie et aux attaques par corrélation de trafic.
- **Usage 2026** : Montée en puissance pour l'hébergement de dumps de données massifs. Un lien I2P partagé sur Telegram est beaucoup plus résistant à une demande de suppression (DMCA ou intervention policière) qu'un lien Mega ou Google Drive.

### 3.3 Réseaux décentralisés et P2P
- **IPFS / Freenet** : Utilisés pour héberger le contenu statique des fuites. Une fois le contenu haché et propagé, il est pratiquement impossible à supprimer sans contrôler une majorité du réseau.
- **SimpleX / Session** : Messageries sans métadonnées (pas de numéros de téléphone, pas d'identifiants centraux). Adoption croissante pour les communications opérationnelles sensibles entre acteurs de haut niveau, en remplacement partiel de Signal (qui conserve des métadonnées de compte).

🟡 **Lecture** : L'architecture typique d'une fuite majeure en 2026 est : **Annonce sur un canal Telegram** (pour le reach) → **Négociation via un bot ou un groupe fermé** → **Preuve de concept (quelques lignes)** sur un forum Clearnet invité → **Lien de téléchargement complet** hébergé sur un eepsite I2P ou IPFS, avec une clé de déchiffrement fournie uniquement après paiement via un Escrow TOR.

* * *

## 4. Vecteurs d'opération et chaînes de confiance

### 4.1 Mécanismes de confiance (Trust Mechanisms)
Dans un environnement sans foi ni loi, la confiance est artificiellement recréée :
1. **Vouching (Parrainage)** : Système de réputation où des membres établis garantissent un nouveau vendeur. Les faux « vouches » sont une industrie à part entière (vente de réputation).
2. **Middleman / Escrow** : Un tiers de confiance (souvent un administrateur de forum) détient les fonds jusqu'à ce que l'acheteur confirme la réception et la validité des données. Des frais de 2 % à 10 % sont prélevés.
3. **PGP (Pretty Good Privacy)** : En déclin pour les petites transactions, mais reste la norme pour les communications sensibles, la signature des messages d'administration et la validation des adresses de portefeuille crypto.
4. **Proof of Life / Canaris** : Pour les données, fournir un échantillon haché ou contenant des canaris spécifiques pour prouver la possession réelle sans tout divulguer.

### 4.2 Vecteurs d'infiltration pour la défense (CTI)
- **Collecte passive (Scraping)** : Utilisation d'outils automatisés pour surveiller les canaux publics et les forums. Nécessite une gestion rigoureuse des empreintes numériques (fingerprinting) pour éviter le blocage.
- **Analyse des métadonnées** : Sur Telegram, l'ID utilisateur numérique (et non le @username) permet de dater la création d'un compte et de relier des pseudonymes différents.
- **Honeypots et leurre** : Création de données fictives (honeytokens) conçues pour être détectées si elles apparaissent dans ces canaux (ex: noms d'entreprises fictifs, adresses e-mail leurre).

* * *

## 5. Études de cas

### 5.1 La fragmentation de BreachForums (2023-2026) ✓✓
- **Mécanisme** : Après les arrestations successives de ses administrateurs (« Pompompurin », puis « ShinyHunters »), la plateforme a subi des saisies répétées.
- **Conséquence** : Perte massive de confiance. Les vendeurs ont migré vers des forks (copies) du forum, des canaux Telegram dédiés, ou des plateformes concurrentes (ex: XSS.is, bien que lui-même perturbé).
- **Leçon** : La centralisation sur le Clearnet, même avec un hébergement bulletproof, crée un point de défaillance unique. La tendance est à la distribution des rôles (un canal pour la pub, un autre pour le support, un stockage décentralisé).

### 5.2 L'essor des "Shop Bots" Telegram (2025-2026) ✓
- **Mécanisme** : Des bots automatisés permettent aux utilisateurs de rechercher et d'acheter des « combos » ou des logs d'infostealers directement dans Telegram, avec paiement en crypto-monnaie intégré.
- **Conséquence** : Démocratisation de l'achat de données. La barrière technique est quasi nulle.
- **Leçon** : La surveillance doit inclure l'analyse des bots et des motifs de transaction, pas seulement la lecture des messages textuels.

### 5.3 Résilience d'une fuite via I2P (2026) 🔪
- **Mécanisme** : Un groupe d'extorsion publie un lien vers un eepsite I2P contenant des téraoctets de données volées. Les tentatives de signalement aux hébergeurs traditionnels échouent car il n'y a pas d'hébergeur central.
- **Leçon** : La réponse à incident ne peut pas compter sur la suppression du contenu (takedown). Elle doit se concentrer sur l'atténuation de l'impact (rotation des credentials, notification légale) et l'investigation proactive (analyse du code de l'eepsite, traçage des dépôts crypto).

* * *

## 6. Marché et chaîne de valeur (Spécifique aux espaces)

### 6.1 Acteurs de l'écosystème des forums/canaux

| Rôle | Fonction | Modèle économique |
| --- | --- | --- |
| **Administrateur / Owner** | Gère l'infrastructure du forum ou du canal. | Frais d'inscription, vente de rangs « VIP », pourcentage sur les ventes (si escrow), publicité. |
| **Vendeur (Vendor)** | Possède les données ou les accès. | Vente directe, abonnement pour l'accès à des canaux privés. |
| **Middleman (Escrow)** | Tiers de confiance pour les transactions. | Commission de 2 % à 10 % sur le montant de la transaction. |
| **Revendeur de réputation** | Vend des comptes anciens ou des « vouches ». | Prix fixe par compte ou par vouch (faible coût, haut volume). |
| **Scraper / Agrégateur** | Automatise la collecte de données sur d'autres espaces. | Vente de l'accès à sa base de données agrégée ou à son bot de recherche. |

### 6.2 Dynamique des prix et de l'attention
- **Économie de l'attention** : Sur Telegram, la valeur d'un canal se mesure à son nombre d'abonnés et à son taux d'engagement. Les administrateurs achètent parfois de faux abonnés pour paraître plus crédibles (🟡 à vérifier par l'analyse de la courbe de croissance).
- **Dépréciation rapide** : Une donnée annoncée sur un canal public perd 80 % de sa valeur marchande en 48 heures, car elle est rapidement copiée, reconditionnée et redistribuée gratuitement ou à bas prix (loi de Gresham souterraine).

* * *

## 7. Ingénierie de détection et de veille (CTI)

### 7.1 Télémétrie à collecter

| Source | Événements clés |
| --- | --- |
| **Forums / Canaux publics** | Mentions du nom de l'organisation, de ses dirigeants, de ses produits ou de ses clients. |
| **Mots-clés et hachages** | Détection de noms de fichiers spécifiques, de structures de base de données connues, ou hachage perceptuel (pHash) de documents internes volés. |
| **Portefeuilles Crypto** | Surveillance des adresses de portefeuille mentionnées dans les annonces de vente liées à l'organisation (via des outils de clustering). |
| **Métadonnées de compte** | Création soudaine de comptes utilisant le nom de l'organisation ou des variations (typosquatting) pour des campagnes de phishing. |

### 7.2 Logique de détection et de qualification

1. **Collecte et agrégation** : Centralisation des mentions dans une plateforme de gestion CTI (ex: OpenCTI, MISP).
2. **Filtrage du bruit** : Application de règles pour écarter les faux positifs (homonymes, mentions contextuelles neutres).
3. **Évaluation de la crédibilité (Scoring)** :
   - *Source* : Le canal est-il connu pour des annonces sérieuses ou du bluff ? (Cote A à E, voir dossier « Veille Marché Souterrain »).
   - *Preuve* : Y a-t-il un échantillon de données ? Cet échantillon contient-il des canaris ou des métadonnées vérifiables ?
   - *Récence* : L'annonce est-elle fraîche ou s'agit-il d'un recyclage (repost) d'une fuite vieille de plusieurs années ?
4. **Investigation proactive** : Si la menace est jugée crédible, analyse approfondie de l'échantillon fourni pour déterminer l'étendue réelle de la compromission.

🟡 **Principe** : Ne jamais interagir directement avec un acteur malveillant depuis une infrastructure d'entreprise. Toute investigation active doit passer par des environnements isolés (sandbox, machines virtuelles dédiées, réseaux distincts).

* * *

## 8. Méthodologie d'investigation

### 8.1 Phases

1. **Détection et Triage** : Une alerte est levée. Évaluation rapide de la source et de la crédibilité apparente.
2. **Préservation des preuves** : Archivage de la page ou du message (capture d'écran avec métadonnées, export WARC, hachage du contenu). *Ne pas se fier à un simple copier-coller*.
3. **Analyse de l'échantillon** : Si des données sont fournies, vérification de la présence de canaris, analyse des métadonnées, corrélation avec les journaux d'accès internes (voir dossier « Commerce clandestin de Bases de Données »).
4. **Cartographie de l'acteur** : Analyse des liens (qui a posté, quels autres canaux fréquente-t-il, quelles adresses crypto sont associées).
5. **Qualification juridique et réponse** : Détermination des obligations de notification (RGPD, NIS2, DORA). Décision de contacter les forces de l'ordre ou une plateforme de signalement (ex: plateforme d'IL de l'ANSSI, Europol).
6. **Retour d'expérience** : Mise à jour des règles de détection CTI et des contrôles de sécurité internes ayant permis la fuite initiale.

### 8.2 Questions directrices

- La source de l'information a-t-elle un historique de publications vérifiées ou de bluff ?
- Les données présentées sont-elles suffisamment récentes pour constituer une menace active, ou s'agit-il d'un « dump » recyclé ?
- L'infrastructure utilisée pour héberger la preuve (lien de téléchargement) donne-t-elle des indices sur le niveau technique de l'acteur (Clearnet basique vs I2P/TOR) ?
- Avons-nous des journaux (logs) internes qui corrèlent avec la période de la prétendue exfiltration ?

* * *

## 9. Défense : architecture et maturité

### 9.1 Principes d'architecture

- **Veille structurée** : Ne pas dépendre de recherches manuelles ad hoc. Mettre en place une collecte automatisée, légale et documentée, alimentant une base de connaissances centrale.
- **Isolation des investigations** : Les analystes CTI doivent utiliser des environnements dédiés (VM, navigateurs isolés, réseaux distincts) pour éviter toute contamination ou exposition de l'infrastructure de l'entreprise.
- **Canaris et Honeytokens** : Insérer des données leurre spécifiques et traçables dans les actifs sensibles. Si ces données apparaissent sur un forum ou un canal, c'est une preuve irréfutable de fuite et un indicateur précoce.
- **Cadre légal strict** : La collecte de renseignement sur ces espaces doit respecter les lois en vigueur (pas d'achat de données volées, pas d'intrusion active, respect des conditions d'utilisation dans la mesure du possible pour la collecte passive).

### 9.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Surveillance manuelle ou semi-automatisée des grands forums Clearnet et des canaux Telegram publics les plus connus.
- Procédure documentée pour la préservation des preuves (captures d'écran horodatées).
- Sensibilisation des employés au risque de fuite de données sur les réseaux sociaux et messageries.

**Niveau 2 : Détection structurée**
- Plateforme CTI (ex: OpenCTI) en place, alimentée par des flux structurés (STIX/TAXII) et des collecteurs automatisés.
- Surveillance des adresses crypto associées à l'organisation.
- Déploiement de honeytokens dans les bases de données critiques pour une détection précoce.
- Relations établies avec des fournisseurs de renseignement sur les menaces (CTI vendors) pour accéder à des espaces fermés.

**Niveau 3 : Capacité proactive et résiliente**
- Capacité d'infiltration contrôlée et légale (via des prestataires spécialisés ou des unités dédiées) pour évaluer les menaces dans des espaces sur invitation.
- Intégration en temps réel des alertes CTI avec le SOC pour une corrélation immédiate avec les logs internes.
- Participation active à des groupes de partage d'information sectoriels (ISAC) pour une défense collective.

### 9.3 Test express en huit questions

1. Votre organisation surveille-t-elle activement les canaux Telegram et forums spécialisés mentionnant son nom ou celui de ses dirigeants ?
2. Disposez-vous d'un environnement isolé et sécurisé pour les analystes effectuant de la veille sur ces espaces ?
3. Avez-vous une procédure claire pour valider ou infirmer une revendication de fuite (vérification des canaris, corrélation des logs) ?
4. Vos équipes juridiques connaissent-elles les limites de la collecte passive d'informations sur ces plateformes ?
5. Utilisez-vous des honeytokens conçus spécifiquement pour être détectés s'ils sont publiés sur ces canaux ?
6. Votre solution de veille est-elle capable de détecter les tentatives de recyclage d'anciennes fuites (faux positifs) ?
7. Avez-vous un processus établi pour signaler une fuite avérée aux autorités compétentes et aux partenaires affectés ?
8. La direction est-elle régulièrement informée de la posture de l'organisation face à cette menace via des indicateurs clairs ?

* * *

## 10. Annexes opérationnelles

### 10.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Bluff** | Revendication d'une attaque ou d'une fuite de données sans en posséder réellement la preuve, dans le but d'extorquer ou de gagner en notoriété. |
| **Clearnet** | La partie d'Internet indexée par les moteurs de recherche traditionnels et accessible via des navigateurs standards. |
| **Darknet / Dark Web** | Réseaux superposés (overlay networks) nécessitant des logiciels spécifiques (TOR, I2P) pour accéder à des contenus anonymisés. |
| **Deep Web** | Ensemble des pages web non indexées par les moteurs de recherche classiques (inclut les bases de données privées, les intranets, et le Darknet). |
| **Eepsite** | Site web hébergé et accessible via le réseau I2P (équivalent des services cachés .onion de TOR). |
| **Escrow (Tiers de confiance)** | Service qui détient les fonds d'une transaction jusqu'à ce que les deux parties remplissent leurs obligations. |
| **Honeypot / Honeytoken** | Leurre (système ou donnée) conçu pour être détecté, attaqué ou volé, afin de révéler la présence d'un adversaire. |
| **Middleman (MM)** | Intermédiaire facilitant une transaction sur un forum, souvent pour une commission, afin de garantir la confiance entre vendeur et acheteur. |
| **Sybil Attack** | Création de multiples fausses identités par un seul acteur pour manipuler les systèmes de réputation (ex: faux « vouches »). |
| **Vouch** | Garantie publique donnée par un membre établi d'un forum en faveur d'un nouveau membre ou d'un vendeur. |

### 10.2 Points à vérifier avant diffusion externe

01. **Légalité de la collecte** : S'assurer que les méthodes de scraping ou de collecte passive décrites ou utilisées respectent le cadre juridique local et les conditions d'utilisation des plateformes.
02. **Risque d'interaction** : Vérifier que les procédures d'investigation interdisent strictement toute interaction (achat, message direct) depuis une infrastructure liée à l'organisation.
03. **Marquage TLP** : Ce document est marqué TLP:CLEAR. Toute information spécifique sur des canaux fermés ou des investigations en cours doit être re-marquée (TLP:AMBER ou TLP:RED) et extraite de cette version.
04. **Ne pas nommer** : Éviter de nommer des canaux ou des forums spécifiques de manière à leur faire de la publicité involontaire ; privilégier les catégories ou les exemples historiques déjà rendus publics par les forces de l'ordre.

---

*Ce dossier est une carte de travail : datée, sourcée autant que possible, et explicite sur ce qu'elle ne sait pas. L'objectif est de fournir aux équipes de défense (CTI, SOC, Juridique) une base structurée pour naviguer, évaluer et répondre aux menaces émanant de ces écosystèmes, sans en devenir le complice involontaire.*
