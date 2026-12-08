# Calcul distribué et détournement cryptographique — Architectures, indicateurs et mitigation

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Cryptographie opérationnelle dans l'Underground » et « Écosystème des Forums et Canaux Underground ». Il analyse les infrastructures de calcul massif utilisées pour attaquer les primitives cryptographiques.

**Posture** : analyse d'architecte et d'investigateur orientée détection, preuve et réponse. Les architectures de calcul distribué (légitimes et détournées) sont décrites au niveau nécessaire pour identifier les anomalies de ressources, les motifs réseau (beaconing) et les vecteurs de compromission. **Aucun guide de configuration de botnet, aucun code d'exploitation de faille BOINC, et aucune procédure de détournement actif d'infrastructure n'est fourni.**

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Le calcul distribué est une technologie à double tranchant. Si des projets légitimes (BOINC, Distributed.net) mobilisent des millions de cœurs pour la recherche scientifique, l'Underground cherche systématiquement à détourner ce paradigme pour mutualiser la puissance de calcul nécessaire au cassage de clés (brute-force, dictionnaire, attaques par tables arc-en-ciel). La tendance 2026 ne repose plus sur la création de botnets CPU classiques, mais sur le **détournement ciblé d'accélérateurs matériels** (GPU, TPU) et l'exploitation de frameworks de gestion de tâches open-source mal configurés. Pour la défense, l'objectif n'est pas de vaincre la puissance de calcul, mais de détecter l'anomalie comportementale (consommation, réseau, processus) qui trahit l'activité de cracking.

* * *

## 1. Périmètre et taxonomie des architectures

| Type d'architecture | Exemples (Légitime / Malveillant) | Mécanisme de distribution | Cible cryptographique typique |
| --- | --- | --- | --- |
| **Client-Serveur centralisé** | Hashtopolis (Légitime) / CaaS clandestin | Serveur découpe les tâches (chunks), les clients les résolvent et rapportent | Hashes NTLM, bcrypt, archives ZIP/VeraCrypt |
| **Calcul volontaire (Grille)** | BOINC, Folding@home | Serveur de planification (scheduler) envoie des "Work Units" (WU) aux clients volontaires | Factorisation, cryptanalyse de vieux algorithmes |
| **Réseau P2P décentralisé** | Anciens projets comme Distributed.net (hybride) / Botnets P2P modernes | Les nœuds s'échangent des tâches sans point de contrôle central | Clés privées Bitcoin (recherche d'espaces d'adresses) |
| **Détournement d'infrastructure (Cryptojacking)** | Malwares de type "XMRig" adaptés / Scripts PowerShell | Infection silencieuse, exécution en arrière-plan avec priorité basse | Monero (historique), désormais hashes d'entreprise ou clés SSH |

🟡 **Point d'attention** : la frontière entre "outil d'administration" et "outil malveillant" est ténue. Des frameworks open-source légitimes de gestion de cracking (comme Hashtopolis) sont parfois déployés en interne par des équipes rouges, mais leurs identifiants par défaut ou leurs API non sécurisées en font des cibles de choix pour des acteurs externes cherchant à voler des hashs ou à utiliser la puissance de calcul.

* * *

## 2. Évolution des menaces (2019 → 2026)

### 2.1 Cinq âges du cracking distribué souterrain

| Âge | Période | Paradigme dominant | Vecteur d'infection | Illustration |
| --- | --- | --- | --- | --- |
| **1. Botnets CPU** | 2015–2018 | Réseaux de milliers de PC grand public infectés | Exploits de navigateurs, pièces jointes Office | Mirai (début), botnets de minage de Monero † |
| **2. Professionnalisation GPU** | 2019–2021 | Cibles : cartes graphiques des gamers et postes de CAO | Malwares spécifiques avec noyaux CUDA/OpenCL | Evasion des AV par obfuscation des binaires de minage † |
| **3. Détournement de grille** | 2022–2023 | Compromission de comptes de projets BOINC ou clusters universitaires | Credential stuffing, phishing ciblé (spear-phishing) | Détournement de cycles de calcul pour des attaques ciblées ✓ |
| **4. Cloud et Conteneurs** | 2024–2025 | Provisionnement abusif d'instances GPU via des clés API volées | Fuites de secrets dans des dépôts GitHub publics | Factures cloud explosant en quelques heures (Cryptojacking cloud) ✓✓ |
| **5. Hijacking d'IA (2026)** | 2026+ | Détournement de serveurs d'inférence LLM ou de formation (TPU/GPU) | Compromission de pipelines MLOps, accès aux clusters | Réorientation des tâches d'entraînement vers des tâches de hachage 🔪 |

* * *

## 3. Anatomie technique des frameworks de cracking distribué

### 3.1 Le modèle Client-Serveur (ex: Hashtopolis)
C'est l'architecture la plus courante pour les opérations coordonnées, qu'elles soient légitimes (équipe rouge) ou malveillantes.
- **Le Serveur** : Héberge la base de données des hashs à casser, les dictionnaires (wordlists), les règles de mutation, et les "agents" (clients) enregistrés. Il découpe le travail en "chunks" (morceaux).
- **Le Client (Agent)** : S'exécute sur la machine de calcul. Il s'authentifie auprès du serveur, télécharge un chunk, exécute l'outil de cracking (ex: Hashcat, John the Ripper) en arrière-plan, et renvoie le résultat (la clé en clair ou l'échec).
- **Vecteur d'échec défensif** : Si le serveur est exposé sur Internet sans authentification forte, un attaquant peut :
  1. Voler la liste des hashs (fuite de données).
  2. Enregistrer son propre agent pour utiliser la puissance de calcul du serveur à des fins externes.
  3. Injecter des tâches malveillantes (ex: exécution de code arbitraire si l'agent est mal configuré).

### 3.2 Le protocole BOINC et les risques de détournement
BOINC (Berkeley Open Infrastructure for Network Computing) utilise un protocole client-serveur basé sur XML/HTTP.
- **Mécanisme légitime** : Le client contacte le `scheduler` du projet, s'authentifie avec un `hostid` et un `authenticator`, demande du travail (Work Unit), le calcule, et renvoie le résultat.
- **Vecteurs de détournement théoriques** :
  1. **Usurpation de client (Client Spoofing)** : Un attaquant crée un faux client qui imite le protocole BOINC pour absorber des ressources du serveur (déni de service) ou pour tenter d'injecter des résultats falsifiés (moins critique pour le cracking, mais possible).
  2. **Compromission du compte projet** : En volant les identifiants d'un administrateur de projet BOINC, un attaquant peut modifier le code source des "applications" distribuées pour y inclure un chargeur utile (payload) malveillant, transformant le projet légitime en vecteur de distribution de malware (attaque de la chaîne d'approvisionnement).
  3. **Détournement de ressources internes** : Un employé installe un client BOINC sur un serveur d'entreprise pour "aider la science", consommant illégitimement des ressources électriques et de calcul, et créant une surface d'attaque réseau supplémentaire.

🟡 **Lecture** : Le détournement pur du *protocole* BOINC pour du cracking est rare car inefficace (le serveur légitime contrôle le type de calcul). La menace réelle réside dans la **compromission des infrastructures** qui hébergent ces services ou dans l'utilisation non autorisée de ces frameworks en interne.

* * *

## 4. Vecteurs d'infection et d'abus

1. **Fuites de secrets (Cloud)** : Clés d'API AWS/GCP/Azure exposées, permettant à un acteur de provisionner des instances `p4d` ou `g5` (GPU) pour exécuter des tâches Hashcat distribuées.
2. **Chaîne d'approvisionnement logicielle** : Compromission d'un dépôt open-source de gestion de tâches ou d'un binaire de cracking légitime, y ajoutant une porte dérobée.
3. **Mauvaise configuration interne** : Déploiement d'un serveur Hashtopolis ou d'un cluster de calcul avec des identifiants par défaut (`admin:admin`), accessible depuis le réseau local ou Internet.
4. **Malware de "Living off the Land"** : Utilisation d'outils légitimes présents sur le système (ex: PowerShell, WSL avec des images Linux contenant des outils de cracking) pour éviter la détection par signature.

* * *

## 5. Études de cas

### 5.1 Détournement d'un cluster universitaire via BOINC (2024) ✓
- **Mécanisme** : Des chercheurs ont utilisé des identifiants faibles pour leur interface d'administration de projet BOINC. Des acteurs malveillants ont accédé au panneau, modifié temporairement l'URL de téléchargement des "Work Units" pour pointer vers un serveur contrôlé, distribuant un miner de cryptomonnaie déguisé en application scientifique.
- **Leçon** : La sécurité du serveur de planification (scheduler) est aussi critique que celle des clients. L'authentification multifacteur (MFA) est indispensable pour les comptes administrateurs de grille.

### 5.2 Fuite de hashs via un serveur Hashtopolis exposé (2025) ✓✓
- **Mécanisme** : Une équipe de sécurité interne avait déployé Hashtopolis pour auditer les mots de passe Active Directory. Le serveur web était exposé sur Internet sans protection. Des acteurs ont scanné l'instance, téléchargé la base de données des hashs (NTLM) et l'ont mise en vente sur un forum underground.
- **Leçon** : Les outils d'attaque (même utilisés en interne à des fins défensives) doivent être traités avec le même niveau de sécurité que les actifs critiques. Ils contiennent des données extrêmement sensibles.

### 5.3 Émergence du "LLM-Jacking" pour le cracking (2026) 🔪
- **Mécanisme** : Des preuves anecdotiques indiquent que des acteurs compromis des clusters d'IA ont détourné des frameworks d'orchestration (comme Ray ou Kubernetes) pour exécuter des conteneurs optimisés pour le hachage SHA-256 sur des GPU initialement destinés à l'inférence de modèles de langage.
- **Leçon** : La surveillance des coûts et de l'utilisation des accélérateurs matériels (GPU/TPU) devient un impératif de sécurité, pas seulement de FinOps.

* * *

## 6. Ingénierie de détection (SOC / CTI)

### 6.1 Télémétrie à collecter

| Source | Signaux / Artefacts clés |
| --- | --- |
| **Endpoint (EDR)** | Processus avec une utilisation CPU/GPU soutenue (>90%) sur de longues périodes. Noms de processus usurpés (ex: `svchost.exe` lançant des appels CUDA). Présence de binaires connus (Hashcat, John, XMRig). |
| **Réseau (NetFlow/Proxy)** | Connexions sortantes vers des IP réputées malveillantes ou des pools de minage. Motifs de "beaconing" réguliers (téléchargement de chunks, envoi de résultats). Trafic inhabituel sur les ports de gestion de clusters (ex: 8080, 8081 pour Hashtopolis). |
| **Cloud / Virtualisation** | Provisionnement soudain d'instances GPU dans des régions inhabituelles. Augmentation exponentielle de la facture de calcul. API calls suspects (ex: `RunInstances` avec des types d'instances de calcul intensif). |
| **Système d'exploitation** | Augmentation de la température du matériel, ralentissement général, désactivation des ventilateurs ou, à l'inverse, ventilation maximale constante. |

### 6.2 Logique de détection (Règles Sigma / YARA)

1. **Détection comportementale** : Alerte si un processus non blanc (non approuvé) maintient une utilisation GPU > 80 % pendant plus de 15 minutes.
2. **Détection réseau** : Alerte sur les requêtes HTTP contenant des motifs spécifiques aux protocoles de distribution de tâches (ex: balises XML BOINC spécifiques, ou requêtes API `/api.php` avec des jetons d'agent Hashtopolis).
3. **Détection de fichiers** : Règles YARA ciblant les signatures des noyaux de hachage (ex: chaînes de caractères spécifiques aux kernels OpenCL de Hashcat).

🟡 **Principe** : Un seul indicateur (ex: une utilisation CPU élevée) peut être un faux positif (mise à jour Windows, rendu vidéo légitime). La corrélation entre **utilisation des ressources + connexions réseau sortantes inhabituelles + heure atypique** est le signal le plus fiable.

* * *

## 7. Méthodologie d'investigation

### 7.1 Phases

1. **Qualification** : L'activité est-elle légitime (ex: projet scientifique approuvé, test d'intrusion planifié) ou malveillante ? Vérification immédiate auprès du propriétaire de la machine.
2. **Préservation** : Si malveillante, isolation réseau de la machine. Capture de la mémoire vive (RAM) pour identifier les clés en clair, les tâches en cours ou les connexions réseau actives.
3. **Analyse des processus** : Identification du processus parent. Les malwares de cracking lancent souvent des processus enfants légitimes (ex: `cmd.exe` lançant un script PowerShell qui télécharge un binaire).
4. **Analyse réseau** : Examen des journaux de proxy/pare-feu pour identifier le serveur de commande et de contrôle (C2) ou le pool de distribution des tâches. Blocage de l'indicateur de compromission (IoC).
5. **Évaluation de l'impact** : Quelles données ont été ciblées ? Des hashs internes ont-ils été exfiltrés vers un serveur de cracking externe ?
6. **Remédiation** : Suppression du malware, rotation des mots de passe (surtout si des hashs ont été compromis), correction de la vulnérabilité initiale (ex: révocation d'une clé API).

### 7.2 Questions directrices

- Le logiciel de calcul distribué a-t-il été installé par un utilisateur légitime (shadow IT) ou par un acteur malveillant ?
- Les tâches exécutées ciblent-elles des actifs de l'organisation (ex: dump NTDS.dit) ou sont-elles génériques (ex: minage de cryptomonnaie) ?
- Le serveur de gestion des tâches est-il hébergé en interne (risque de fuite de hashs) ou à l'extérieur (risque d'abus de ressources) ?

* * *

## 8. Défense : architecture et maturité

### 8.1 Principes d'architecture

- **Segmentation réseau** : Les machines destinées au calcul intensif (postes de CAO, serveurs d'IA) doivent être dans des VLAN séparés, avec des règles de sortie (egress filtering) strictes, n'autorisant que les destinations nécessaires.
- **Gestion des identités et des accès (IAM)** : Application stricte du principe du moindre privilège pour les clés API cloud et les comptes d'administration des frameworks de calcul.
- **Surveillance des coûts (FinOps sécurisé)** : Mise en place d'alertes budgétaires qui servent également d'alertes de sécurité (une facture qui explose est souvent le premier signe de cryptojacking).

### 8.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Interdiction par politique de l'installation de logiciels de minage ou de cracking non autorisés.
- Détection par signature (antivirus/EDR) des binaires de cracking publics les plus connus.
- Activation des journaux d'audit sur les instances cloud.

**Niveau 2 : Détection structurée**
- Mise en place de règles de détection comportementale (EDR) pour l'utilisation anormale des ressources GPU/CPU.
- Surveillance active du trafic réseau sortant pour détecter les communications avec des pools de minage ou des serveurs de cracking connus (Threat Intelligence).
- Inventaire et durcissement de tout outil de test d'intrusion interne (comme Hashtopolis).

**Niveau 3 : Capacité proactive et résiliente**
- Intégration des métriques de performance matérielle (télémétrie GPU) dans le SIEM pour une détection en temps réel.
- Exercices réguliers de "Red Teaming" incluant des scénarios de détournement de ressources de calcul.
- Automatisation de la réponse : isolement automatique d'une machine présentant des signes certains de détournement de calcul massif.

### 8.3 Test express en huit questions

1. Avez-vous une visibilité sur l'utilisation des ressources GPU de vos parcs informatiques et serveurs cloud ?
2. Vos règles de pare-feu sortant (egress) bloquent-elles les connexions vers les domaines et IP connus des pools de minage et des frameworks de cracking ?
3. Les outils de test de sécurité internes (ex: serveurs de cracking) sont-ils isolés, authentifiés fortement et audités ?
4. Votre EDR est-il configuré pour détecter les processus masquant leur activité de calcul (ex: processus renommés, injection de code) ?
5. Avez-vous des alertes configurées sur les provisions inhabituelles d'instances de calcul dans votre environnement cloud ?
6. Les comptes d'administration de vos infrastructures de calcul distribué (si vous en avez) sont-ils protégés par MFA ?
7. Savez-vous différencier une charge de travail légitime (ex: rendu 3D, entraînement de modèle) d'une activité de cracking malveillante ?
8. Votre plan de réponse à incident inclut-il la procédure de préservation de la mémoire vive (RAM) pour capturer les tâches de cracking en cours ?

* * *

## 9. Annexes opérationnelles

### 9.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Beaconing** | Motif de communication réseau régulier et périodique entre un client infecté et un serveur de contrôle (C2), typique des agents de cracking distribué rapportant leurs résultats. |
| **Chunk** | Dans un système de cracking distribué, sous-ensemble d'un espace de recherche (ex: une plage de mots de passe) assigné à un client spécifique pour traitement. |
| **Cryptojacking** | Utilisation non autorisée des ressources de calcul d'une victime pour résoudre des algorithmes cryptographiques (minage ou cracking). |
| **Hashtopolis** | Framework open-source populaire pour la gestion distribuée de tâches de cassage de hashs (généralement avec Hashcat). |
| **Living off the Land (LotL)** | Utilisation d'outils et de binaires légitimes déjà présents sur le système d'exploitation pour mener des activités malveillantes, évitant ainsi le téléchargement de fichiers suspects. |
| **Work Unit (WU)** | Dans les systèmes de grille comme BOINC, paquet de données et d'instructions envoyé à un client pour calcul. |

### 9.2 Points à vérifier avant diffusion externe

01. **Cadre légal** : La détection et l'investigation de ces activités doivent respecter les politiques de surveillance des employés et les réglementations sur la vie privée.
02. **Ne pas contre-attaquer** : Il est strictement interdit de tenter de "pirater" ou de saturer un serveur de cracking adverse ou un projet BOINC légitime en représailles. L'action doit se limiter à la défense de son propre périmètre.
03. **Marquage TLP** : Ce document est TLP:CLEAR. Les IoC spécifiques (adresses IP de C2, hashs de fichiers malveillants) découverts lors d'incidents réels doivent être partagés via des canaux TLP:AMBER ou TLP:RED.
04. **Faux positifs** : Toujours vérifier l'activité légitime (recherche, développement, tests de sécurité approuvés) avant de qualifier une activité de calcul massif comme malveillante.

---

*Ce dossier est une carte de travail : datée, sourcée autant que possible, et explicite sur ce qu'elle ne sait pas. L'objectif est de fournir aux équipes de défense (SOC, Cloud Security, DFIR) les clés pour transformer la puissance de calcul, souvent perçue comme une boîte noire, en une source exploitable de signaux de détection.*
