# Économie souterraine des accès serveurs et cloud — De la compromission à la monétisation

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Commerce clandestin de Bases de Données », « Malwares — État de la menace » et « Industrialisation de la menace ». Il se concentre spécifiquement sur le marché des accès initiaux et persistants aux infrastructures (Web, FTP, Bases de données, Cloud, CI/CD).

**Posture** : analyse d'architecte et d'investigateur orientée compréhension des modèles économiques adverses, détection des artefacts d'intrusion et réponse. Les mécanismes de validation et de vente des accès sont décrits pour identifier les indicateurs de compromission (IoC) et les comportements anormaux. **Aucun guide d'exploitation de vulnérabilité, aucun code de webshell, et aucune procédure d'achat ou de revente d'accès n'est fourni.**

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Le marché des accès serveurs a atteint un stade de maturité industrielle. L'acteur malveillant n'est plus nécessairement celui qui compromet la machine ; il est souvent celui qui l'achète. Les **Courtiers d'Accès Initial (Initial Access Brokers - IAB)** ont professionnalisé la chaîne de valeur : ils automatisent la reconnaissance, valident la qualité de l'accès (privilèges, persistance, connectivité réseau), cartographient les mouvements latéraux possibles, et vendent des "packs" garantis avec un service après-vente (remplacement si l'accès est révoqué). En 2026, la valeur d'un accès ne se mesure plus à l'adresse IP, mais à la richesse du contexte (rôle IAM cloud, appartenance à un domaine Active Directory, présence dans un pipeline CI/CD).

* * *

## 1. Périmètre et taxonomie des accès compromis

| Type d'actif | Vecteur de compromission typique | Valeur souterraine | Usage principal par l'acheteur |
| --- | --- | --- | --- |
| **Serveur Web / FTP** | Vulnérabilités N-day (CMS, plugins), credentials faibles, webshells. | Faible à Moyenne (50 $ - 500 $) | Hébergement de phishing, point d'entrée pour mouvement latéral, défiguration. |
| **Base de données (Exposée)** | Authentification par défaut, ports ouverts (3306, 5432, 27017), fuites de secrets. | Élevée (500 $ - 10 000 $+) | Exfiltration de PII, extorsion (double extorsion), injection de ransomware. |
| **Accès RDP / SSH** | Credential stuffing, broutage de credentials (Password Spraying), fuites Infostealer. | Moyenne à Élevée (200 $ - 5 000 $) | Déploiement de loaders, prise de contrôle manuelle, mouvement latéral vers le domaine. |
| **Console Cloud (AWS/Azure/GCP)** | Clés d'accès (Access Keys) exposées dans des dépôts GitHub, phishing MFA-fatigue, rôles IAM trop permissifs. | Très Élevée (2 000 $ - 100 000 $+) | Cryptojacking, exfiltration massive de S3/Blob, destruction d'infrastructure, pivot vers d'autres services. |
| **Pipeline CI/CD (GitHub, GitLab)** | Jetons d'intégration (PAT, OIDC) volés, dépendances compromises, secrets en clair. | Critique (5 000 $ - 50 000 $+) | Empoisonnement de la chaîne d'approvisionnement (Supply Chain), injection de backdoors dans les builds. |

🟡 **Point d'attention** : un accès "faible" (ex: un serveur web Linux sans privilèges root) peut voir sa valeur multipliée par 100 si l'IAB découvre qu'il partage des clés SSH ou des mots de passe avec un contrôleur de domaine ou un compte administrateur cloud. C'est ce qu'on appelle la "vente avec preuve de chemin d'élévation".

* * *

## 2. Évolution du marché (2015 → 2026)

### 2.1 Cinq âges de la vente d'accès serveurs

| Âge | Période | Paradigme dominant | Mécanisme de vente | Illustration |
| --- | --- | --- | --- | --- |
| **1. Artisanat du Shell** | 2015–2017 | Vente manuelle d'IP et de ports avec un webshell ou un accès RDP brut. | Forums, messages privés, paiement crypto direct sans garantie. | Vente d'accès RDP "bruts" issus de bruteforce † |
| **2. Professionnalisation des IAB** | 2018–2020 | Émergence de courtiers spécialisés qui testent et valident les accès avant la vente. | Marketplaces dédiées, système de réputation, garantie de remplacement (24-48h). | Rise of IABs sur des forums comme Exploit.in † |
| **3. L'ère du RaaS et de l'affiliation** | 2021–2023 | Les IAB deviennent les fournisseurs officiels des groupes de Ransomware. | Modèle d'affiliation : l'IAB fournit l'accès, le groupe RaaS exécute, les profits sont partagés (70/30). | Accès vendus directement via des canaux Telegram fermés ✓ |
| **4. Automatisation et Cloud-Native** | 2024–2025 | Scanners automatisés cherchant spécifiquement des clés AWS/Azure et des buckets S3 ouverts. | Vente de "packs" cloud avec preuves d'identité (quiami, liste des buckets). | Campagnes massives de vol de clés d'API via Infostealers ✓✓ |
| **5. Vente de contexte et de CI/CD (2026)** | 2026+ | La valeur réside dans la capacité à injecter du code ou à pivoter silencieusement. | Vente d'accès avec cartographie réseau automatisée, preuves de mouvement latéral potentiel. | Compromission de runners GitHub Actions et pipelines Azure DevOps 🔪 |

* * *

## 3. Anatomie de la chaîne de compromission et de validation (Le rôle de l'IAB)

L'IAB ne se contente pas de trouver une porte ouverte ; il prépare le produit pour le rendre attractif.

### 3.1 Phase 1 : Reconnaissance et Compromission Initiale
- Utilisation de scanners massifs (inspirés de Censys/Shodan) couplés à des bases de données de credentials issues d'Infostealers (Vidar, Lumma).
- Exploitation de vulnérabilités N-day ou de mauvaises configurations (ex: RDP sans NLA, SSH avec authentification par mot de passe).

### 3.2 Phase 2 : Validation et "Packaging" (La valeur ajoutée)
C'est l'étape critique qui justifie le prix. L'IAB exécute un script de reconnaissance (souvent en PowerShell, Bash ou Python) pour collecter des preuves :
- **Identité** : Résultat de `whoami`, `net user`, ou `aws sts get-caller-identity`.
- **Système** : Version de l'OS, correctifs manquants, solutions EDR/AV détectées (ex: présence de `csrss.exe` spécifique à CrowdStrike ou SentinelOne).
- **Réseau** : Résultat d'un `ipconfig /all`, `netstat`, ou d'un scan interne rapide (ex: détection d'un contrôleur de domaine ou d'une base de données SQL interne).
- **Preuve visuelle** : Captures d'écran du bureau (via RDP/VNC) ou du terminal.

### 3.3 Phase 3 : Persistance discrète
Avant la vente, l'IAB installe un mécanisme de persistance léger pour garantir qu'il pourra "remplacer" l'accès si l'acheteur se fait éjecter, ou pour reprendre le contrôle si la victime change ses mots de passe.
- Création d'un compte utilisateur caché ou d'un service.
- Ajout d'une clé SSH dans `~/.ssh/authorized_keys`.
- Création d'un rôle IAM cloud ou d'une clé d'accès secondaire (dans le cas du cloud).

### 3.4 Phase 4 : Vente et Garantie
L'accès est listé avec un titre descriptif : `[CORP] Fortune 500 Manufacturing | Domain Admin Path | AWS Root | No EDR`. Le paiement se fait via des cryptomonnaies (Monero, Bitcoin via mixer), souvent via un système d'entiercement (Escrow) du forum pour protéger l'acheteur et le vendeur.

* * *

## 4. Marché et chaîne de valeur

### 4.1 Acteurs
- **Les Scanners / Collecteurs** : Opèrent des botnets ou des scripts automatisés. Ils vendent leurs résultats en vrac à bas prix aux IAB.
- **Les IAB (Initial Access Brokers)** : Les grossistes. Ils valident, documentent et garantissent les accès. Ils ont une réputation à tenir.
- **Les Revendeurs / Affiliés** : Les détaillants ou les utilisateurs finaux. Il peut s'agir de groupes de Ransomware, d'équipes d'espionnage étatique (APT), ou de fraudeurs cherchant à détourner des flux financiers.
- **Les Services de Blanchiment** : Indispensables pour convertir les cryptomonnaies issues de ces ventes en monnaie fiduciaire.

### 4.2 Dynamique des prix (Estimations 2026)
- **Accès Web/FTP basique** : 50 $ – 200 $ (souvent vendu en lots de 10 ou 100).
- **Accès RDP/SSH utilisateur standard** : 200 $ – 1 000 $ (dépend de la taille de l'entreprise cible).
- **Accès Administrateur de Domaine (AD) ou Root** : 5 000 $ – 30 000 $+.
- **Accès Console Cloud (avec privilèges d'écriture/lecture S3/EC2)** : 2 000 $ – 50 000 $+ (le prix explose si des données sensibles sont prouvées).
- **Accès Pipeline CI/CD** : 10 000 $ – 100 000 $+ (valeur stratégique extrême pour les opérations de supply chain).

🟡 **Lecture** : Le marché est soumis à la "loi de Gresham" : les accès de mauvaise qualité inondent le marché à bas prix, tandis que les accès validés, avec chemin d'élévation de privilèges prouvé et sans EDR, atteignent des prix d'enchères très élevés entre acteurs privilégiés.

* * *

## 5. Études de cas

### 5.1 Le pivot "Cheap Access" vers le Cloud (2024) ✓
- **Mécanisme** : Un IAB achète un accès RDP à bas prix (200 $) sur un serveur de développement externe. En explorant la machine, il trouve un fichier `.aws/credentials` en clair. Il utilise ces clés pour accéder à l'environnement de production AWS, élève ses privilèges via une mauvaise configuration de rôle IAM, et revend l'accès "AWS Root" pour 15 000 $ à un groupe de Ransomware.
- **Leçon** : La segmentation réseau et la gestion des secrets (pas de clés en clair sur les postes de travail) sont des contrôles critiques. Un accès périphérique faible peut mener au cœur du système.

### 5.2 Compromission de runners CI/CD (2025-2026) ✓✓
- **Mécanisme** : Des acteurs ont ciblé des jetons d'authentification (OIDC ou PAT) stockés dans des variables d'environnement de pipelines GitHub Actions ou GitLab CI. Une fois l'accès obtenu, ils n'ont pas volé de données immédiatement, mais ont injecté un script de "dependency confusion" ou modifié le processus de build pour insérer une backdoor dans les logiciels distribués aux clients finaux.
- **Leçon** : Les pipelines CI/CD sont devenus des cibles de choix. Leur compromission est vendue très cher car elle offre un effet de levier massif (un accès, des centaines de victimes finales).

### 5.3 La garantie de remplacement (Replacement Guarantee) ✓
- **Mécanisme** : Un groupe d'extorsion achète un accès "Domain Admin" pour 10 000 $. Deux jours plus tard, le SOC de l'entreprise détecte l'intrusion, réinitialise tous les mots de passe et révoque les sessions. Le groupe contacte l'IAB. Conformément aux règles du forum, l'IAB fournit un nouvel accès (qu'il avait conservé via une persistance discrète, comme un compte de service oublié) ou rembourse l'acheteur.
- **Leçon** : La révocation des accès doit être exhaustive. Changer un mot de passe ne suffit pas si des clés API, des certificats ou des comptes de service cachés persistent.

* * *

## 6. Ingénierie de détection (SOC / CTI)

La détection de la vente d'accès est difficile (elle se passe sur le Darknet/Telegram), mais la détection de la *préparation* et de l'*utilisation* de ces accès est faisable.

### 6.1 Télémétrie à collecter

| Source | Signaux / Artefacts clés |
| --- | --- |
| **Authentification** | Connexions réussies depuis des pays ou des ASN inhabituels (Impossible Travel). Utilisation de comptes de service à des heures atypiques. |
| **Endpoint (EDR)** | Exécution rapide de commandes de reconnaissance (`whoami`, `net group "Domain Admins"`, `ipconfig`, `aws sts get-caller-identity`) suivie d'une activité réseau inhabituelle. |
| **Cloud (CloudTrail / Activity Logs)** | Création de nouvelles clés d'accès (Access Keys), création de rôles IAM ou d'utilisateurs avec des privilèges élevés, désactivation de la journalisation (CloudTrail, GuardDuty). |
| **Réseau (NetFlow / Proxy)** | Connexions sortantes depuis des serveurs internes vers des IP de scanners connus (Shodan, Censys) ou vers des services de tunneling (ngrok, Cloudflare Tunnel, Tailscale). |
| **Dépôts de code (GitHub/GitLab)** | Détection de secrets (clés API, mots de passe) commités dans le code ou les fichiers de configuration (via des outils comme Trivy, Gitleaks). |

### 6.2 Logique de détection (Règles Sigma / Comportementales)

1. **Séquence de reconnaissance** : Alerte si plusieurs commandes de reconnaissance (système, réseau, utilisateurs) sont exécutées dans une fenêtre de temps très courte (ex: < 2 minutes) après une connexion interactive (RDP/SSH) ou l'exécution d'un webshell.
2. **Anomalie de privilège cloud** : Alerte critique sur toute tentative d'attachement d'une politique administrateur (`AdministratorAccess`) à un utilisateur ou un rôle nouvellement créé, ou à un rôle existant qui n'en avait pas besoin.
3. **Détection de persistance IAB** : Surveillance de la création de comptes avec des noms ressemblant à des services système (ex: `svc_update`, `admin_backup`) mais créés récemment, ou de l'ajout de clés SSH dans des répertoires `~/.ssh` d'utilisateurs non développeurs.

🟡 **Principe** : Les IAB cherchent à être discrets, mais leurs scripts de validation sont souvent bruyants. La corrélation entre une connexion anormale et une rafale de commandes de reconnaissance est l'un des signaux les plus fiables d'une prise de contrôle en cours de validation pour la vente.

* * *

## 7. Défense : architecture et maturité

### 7.1 Principes d'architecture

- **Zéro Confiance (Zero Trust)** : Ne jamais faire confiance à une connexion, même si elle provient de l'intérieur du réseau. Vérification continue de l'identité, de l'appareil et du contexte.
- **Gestion stricte des identités et des accès (IAM)** : Principe du moindre privilège. Révision régulière des droits (Access Reviews). Utilisation exclusive de l'authentification multifacteur (MFA) résistante au phishing (FIDO2/WebAuthn) pour les accès critiques.
- **Gestion des secrets** : Aucune clé, mot de passe ou jeton ne doit être stocké en clair dans le code, les configurations ou les postes de travail. Utilisation de coffres-forts de secrets (HashiCorp Vault, AWS Secrets Manager).
- **Segmentation** : Isoler les environnements de production, de développement et les pipelines CI/CD. Un compromis dans un environnement de test ne doit pas permettre un pivot vers la production.

### 7.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- MFA activé sur tous les accès externes (RDP, SSH, VPN, Cloud).
- Désactivation des protocoles hérités et non sécurisés (FTP, Telnet, RDP sans NLA).
- Analyse régulière des dépôts de code à la recherche de secrets exposés.

**Niveau 2 : Détection structurée**
- Journalisation centralisée et monitoring des activités d'administration (création de comptes, modification de droits).
- Détection comportementale (UEBA) pour identifier les anomalies de connexion et les séquences de reconnaissance.
- Mise en place d'une solution CSPM (Cloud Security Posture Management) pour détecter les mauvaises configurations cloud en temps réel.

**Niveau 3 : Capacité proactive et résiliente**
- Rotation automatique et fréquente des secrets et des clés d'accès (idéalement via des identités managées ou des certificats à courte durée de vie).
- Chasse aux menaces (Threat Hunting) proactive ciblant les TTP des IAB (recherche de webshells, de comptes cachés, de tunnels inverses).
- Exercices réguliers de simulation d'intrusion (Red Teaming) incluant des scénarios de compromission d'accès initiaux et de mouvement latéral.

### 7.3 Test express en huit questions

1. L'authentification multifacteur (MFA) est-elle obligatoire pour *tous* les accès administratifs et distants, sans exception ?
2. Avez-vous un processus automatisé pour détecter et révoquer les secrets (clés API, mots de passe) exposés dans vos dépôts de code ?
3. Pouvez-vous détecter si un compte de service ou un utilisateur exécute une série de commandes de reconnaissance (`whoami`, `net user`, etc.) après une connexion inhabituelle ?
4. Les environnements de production, de développement et les pipelines CI/CD sont-ils strictement segmentés ?
5. Utilisez-vous des identités managées ou des jetons à courte durée de vie pour les communications entre vos services cloud, plutôt que des clés d'accès statiques ?
6. Avez-vous désactivé ou strictement contrôlé l'utilisation d'outils de tunneling inversé (ngrok, Cloudflare Tunnel) depuis votre réseau interne ?
7. Effectuez-vous des révisions trimestrielles des droits d'accès (IAM) pour supprimer les privilèges obsolètes ?
8. Votre plan de réponse à incident inclut-il une procédure de "révocation totale" (mots de passe, clés, sessions, certificats) en cas de compromission avérée ?

* * *

## 8. Annexes opérationnelles

### 8.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **IAB (Initial Access Broker)** | Courtier spécialisé dans l'acquisition, la validation et la revente d'accès initiaux à des réseaux d'entreprise. |
| **Living off the Land (LotL)** | Utilisation d'outils et de binaires légitimes déjà présents sur le système (ex: PowerShell, WMI, outils d'administration cloud) pour mener des activités malveillantes, évitant ainsi la détection par signature. |
| **Pivot** | Action d'utiliser une machine compromise comme point de départ pour attaquer d'autres machines au sein du même réseau ou d'un réseau connecté. |
| **Replacement Guarantee** | Engagement pris par un vendeur (souvent un IAB) de fournir un accès de remplacement ou un remboursement si l'accès vendu est révoqué par la victime dans un délai spécifié (généralement 24 à 72 heures). |
| **Webshell** | Script malveillant téléchargé sur un serveur web pour permettre à un attaquant d'exécuter des commandes à distance via un navigateur web. |

### 8.2 Points à vérifier avant diffusion externe

01. **Cadre légal** : La surveillance des activités des utilisateurs et l'inspection du trafic réseau doivent respecter les réglementations locales sur la vie privée et les politiques d'entreprise.
02. **Ne pas interagir** : Il est strictement interdit aux équipes de défense de tenter d'acheter des accès ou d'interagir avec des IAB sur les forums underground, car cela expose l'organisation à des risques juridiques et opérationnels.
03. **Marquage TLP** : Ce document est TLP:CLEAR. Les indicateurs de compromission (IoC) spécifiques (adresses IP, hachages de scripts de reconnaissance, URL de C2) découverts lors d'incidents réels doivent être traités en TLP:AMBER ou TLP:RED.

---

*Ce dossier est une carte de travail : datée, axée sur les modèles opérationnels et explicite sur les limites de la détection. L'objectif est de fournir aux équipes de défense (SOC, Architecture, Cloud Security) une compréhension claire de la "chaîne d'approvisionnement" des accès compromis pour mieux en briser les maillons.*
