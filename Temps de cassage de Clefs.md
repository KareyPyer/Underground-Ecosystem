# Matrice des temps de craquage cryptographique — Métriques, variables et implications défensives

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Cryptographie opérationnelle dans l'Underground » et « Calcul distribué et détournement cryptographique ». Il fournit une base de référence chiffrée pour évaluer la robustesse des secrets face aux capacités de calcul actuelles.

**Posture** : analyse d'architecte et de cryptanalyste appliquée. Les temps de craquage sont présentés à titre indicatif pour dimensionner les politiques de sécurité (longueur des mots de passe, choix des algorithmes de hachage). **Ce document ne fournit aucun outil, script ou méthode pour réaliser ces attaques.** Les calculs sont basés sur une attaque par force brute exhaustive (worst-case scenario), et non sur des attaques par dictionnaire intelligent, qui sont statistiquement beaucoup plus rapides contre des cibles humaines.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

La résistance d'un secret ne dépend pas uniquement de sa longueur, mais de l'adéquation entre l'algorithme de dérivation utilisé et la plateforme de calcul de l'attaquant. En 2026, une puissance de calcul GPU massive rend obsolète tout hachage rapide (MD5, SHA-1, SHA-256 nu) pour la protection des mots de passe, même longs. La défense efficace repose sur l'utilisation d'algorithmes **à dureté mémoire (memory-hard)** comme Argon2id ou bcrypt, qui neutralisent l'avantage des GPU et des ASIC, ramenant le temps de craquage à des échelles géologiques, même pour des espaces de clés réduits.

* * *

## 1. Tableau récapitulatif des temps de craquage (Force brute exhaustive)

*Note méthodologique : Les temps indiqués représentent le **temps maximal** pour explorer 100 % de l'espace de clés. En moyenne statistique, la clé est trouvée à 50 % de ce temps. Les taux de hachage (H/s) sont des estimations réalistes pour fin 2026 basées sur des outils comme Hashcat optimisés.*

| Algorithme / Scénario | Espace de clés (Complexité) | Taille de l'espace | Taux estimé (1x RTX 4090) | Taux estimé (Cluster 8x NVIDIA H100) | Temps maximal estimé (Cluster 8x H100) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MD5** (Non salé) | 8 caractères (a-z, A-Z, 0-9) | ~2,18 × 10¹⁴ | ~110 GH/s | ~800 GH/s | **~3 jours** |
| **SHA-1** (ex: WPA2) | 8 caractères (a-z, A-Z, 0-9) | ~2,18 × 10¹⁴ | ~35 GH/s | ~250 GH/s | **~10 jours** |
| **SHA-256** (Rapide) | 12 caractères (95 chars ASCII) | ~5,40 × 10²³ | ~18 GH/s | ~130 GH/s | **~130 millions d'années** |
| **bcrypt** (Coût = 12) | 12 caractères (95 chars ASCII) | ~5,40 × 10²³ | ~3,5 KH/s | ~25 KH/s | **~680 milliards d'années** |
| **Argon2id** (1 Go, 3 itérations) | 12 caractères (95 chars ASCII) | ~5,40 × 10²³ | ~2,0 KH/s | ~12 KH/s *(limité par la bande passante mémoire)* | **~1 400 milliards d'années** |
| **AES-256** (Clé brute) | Clé aléatoire 256 bits | ~1,15 × 10⁷⁷ | N/A (Non applicable) | N/A | **> Âge de l'Univers** (Physiquement impossible) |
| **Dictionnaire intelligent** | 100 Millions de mots + règles de mutation (ex: "Password123!") | ~10¹⁰ combinaisons | ~35 GH/s (SHA-1) | ~250 GH/s (SHA-1) | **~40 secondes** |

🟡 **Lecture critique** : Le tableau montre que passer de 8 à 12 caractères rend le SHA-256 "incassable" par force brute. **Cependant**, la dernière ligne (Dictionnaire intelligent) illustre la réalité du terrain : un attaquant n'explore jamais l'espace complet de manière aléatoire. Il utilise des listes de mots, des fuites précédentes et des règles de mutation. Un mot de passe de 12 caractères comme `MonEntreprise2026!` sera craqué en quelques secondes, quel que soit l'algorithme, car il figure dans les dictionnaires étendus.

* * *

## 2. Variables influentes et limites du modèle

Le temps de craquage réel dépend de plusieurs variables qui peuvent faire varier ces estimations de plusieurs ordres de grandeur :

### 2.1 La plateforme de calcul (Hardware)
- **GPU (Graphics Processing Unit)** : Roi des algorithmes rapides (MD5, SHA, NTLM). Les architectures modernes (NVIDIA H100/Blackwell) offrent des milliers de cœurs CUDA optimisés pour le calcul parallèle massif.
- **CPU (Central Processing Unit)** : Généralement inefficace pour le hachage pur, sauf pour les algorithmes spécifiquement conçus pour être "lents" sur GPU (certains modes de scrypt ou Argon2 mal optimisés).
- **ASIC (Application-Specific Integrated Circuit)** : Circuits dédiés (ex: mineurs Bitcoin). Extrêmement rapides pour SHA-256 (centaines de TH/s), mais **totalement inefficaces** pour bcrypt ou Argon2, car ces derniers exigent un accès aléatoire à une grande quantité de mémoire (RAM), ce que les ASIC ne possèdent pas.
- **FPGA (Field-Programmable Gate Array)** : Offre un compromis entre la flexibilité du logiciel et la vitesse de l'ASIC. De plus en plus utilisé pour des attaques ciblées sur des algorithmes spécifiques.

### 2.2 La configuration logicielle et l'optimisation
- **Masques et règles (Mask Attacks & Rules)** : Au lieu de tester `aaaaaaaa`, puis `aaaaaaab`, l'attaquant utilise des règles (ex: "mettre une majuscule au début, ajouter un chiffre à la fin"). Cela réduit l'espace de recherche de 10¹⁴ à 10⁸, divisant le temps de calcul par un million.
- **Tables Arc-en-ciel (Rainbow Tables)** : Un compromis temps-mémoire. Elles rendent le craquage de hashs **non salés** quasi instantané. L'ajout d'un **sel (salt)** unique par utilisateur rend cette attaque obsolète, forçant l'attaquant à recalculer pour chaque hash individuellement.

### 2.3 La "Dureté" algorithmique (Algorithmic Hardness)
- **Dureté de calcul (CPU-hard)** : Ralentit le hachage en exigeant beaucoup d'opérations (ex: nombre d'itérations dans PBKDF2). Contournable par des GPU/ASIC plus puissants.
- **Dureté mémoire (Memory-hard)** : Exige une quantité importante de RAM (ex: 1 Go pour Argon2id) pour chaque tentative de hachage. Un cluster de 8x H100 possède beaucoup de cœurs, mais la mémoire est un goulot d'étranglement physique. Cela nivelle les chances entre un attaquant disposant d'un supercalculateur et un défenseur avec un serveur standard.

* * *

## 3. Implications défensives et recommandations

Sur la base de cette matrice, les stratégies de défense doivent évoluer comme suit :

### 3.1 Pour la protection des mots de passe et secrets (Stockage)
- **Interdiction formelle** : Ne plus utiliser MD5, SHA-1, ou SHA-256 nu pour hacher des mots de passe ou des secrets. Même avec un sel, ils sont vulnérables aux attaques par dictionnaire sur GPU.
- **Standard 2026** : Utiliser **Argon2id** (avec au moins 64 Mo à 1 Go de mémoire et 3 à 4 itérations) ou **bcrypt** (coût ≥ 12). Ces algorithmes rendent l'attaque par force brute économiquement et temporellement non viable.
- **Longueur > Complexité** : Encourager les phrases de passe (passphrases) de 15+ caractères plutôt que des mots de passe courts et complexes (`P@ssw0rd!`), qui sont trivialement devinés par les moteurs de règles.

### 3.2 Pour la protection des données au repos (Chiffrement)
- **AES-256-GCM** ou **ChaCha20-Poly1305** restent les standards absolus. L'espace de clés (2²⁵⁶) est si vaste qu'aucune plateforme de calcul, actuelle ou pré-quantique à court terme, ne peut le brute-forcer. La faille ne sera jamais l'algorithme, mais la gestion de la clé (ex: clé stockée en clair dans un fichier de configuration).

### 3.3 Détection des activités de craquage internes ou détournées
- **Surveillance des ressources** : Configurer des alertes EDR/SIEM sur toute utilisation soutenue (>80 %) des ressources GPU ou CPU sur des postes de travail ou des serveurs non dédiés au calcul.
- **Contrôle des processus** : Bloquer ou alerter sur l'exécution non autorisée de binaires connus de craquage (Hashcat, John the Ripper, XMRig) ou de leurs variantes obfusquées.
- **Audit des API Cloud** : Surveiller les pics de consommation de facturation liés au provisionnement d'instances de calcul (GPU) non approuvées.

* * *

## 4. Annexes opérationnelles

### 4.1 Glossaire des unités de mesure
- **H/s** : Hashes par seconde.
- **KH/s** : Kilo-hashes par seconde (10³ H/s).
- **MH/s** : Méga-hashes par seconde (10⁶ H/s).
- **GH/s** : Giga-hashes par seconde (10⁹ H/s).
- **TH/s** : Téra-hashes par seconde (10¹² H/s).

### 4.2 Points à vérifier avant utilisation de cette matrice
01. **Ne pas confondre vitesse de hachage et sécurité** : Un algorithme rapide (MD5) est une *faiblesse* pour le stockage des mots de passe, mais une *force* pour l'intégrité des fichiers (vérification rapide de grands volumes de données).
02. **L'obsolescence rapide** : Les taux de hachage (H/s) augmentent d'environ 30 à 50 % par an avec les nouvelles générations de GPU. Les temps indiqués sont des ordres de grandeur pour 2026 ; ils doivent être divisés par deux environ tous les deux ans pour les algorithmes non "memory-hard".
03. **Marquage TLP** : Ce document est TLP:CLEAR. Les métriques sont publiques. Ne pas y inclure de hashs réels ou des configurations spécifiques à l'organisation.

---

*Ce dossier est une carte de référence : datée, chiffrée et explicite sur ses limites. L'objectif est de fournir aux équipes d'architecture et de sécurité (CISO, SOC, DevSecOps) des ordres de grandeur concrets pour justifier les choix cryptographiques et les politiques de gestion des secrets face à la réalité des capacités de calcul adverses.*
