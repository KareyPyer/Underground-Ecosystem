# Cloud Attack Paths — De la clé API volée au contrôle total (AWS/Azure/GCP)

**Dossier technique défensif · Édition du 9 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Commerce clandestin de Bases de Données », « Économie souterraine des accès serveurs et cloud » et « Supply Chain des modèles IA ». Il se concentre sur l'anatomie des pivots cloud, des chaînes d'escalade de privilèges et des techniques de persistance dans les environnements multi-cloud.

**Posture** : analyse d'architecte cloud et d'investigateur DFIR orientée détection, preuve et durcissement. Les chemins d'attaque, les primitives IAM et les mécanismes de persistance sont décrits au niveau nécessaire pour concevoir des défenses, auditer les configurations et mener une enquête. **Aucun script d'exploitation Pacu/BloodHound, aucun playbook d'exfiltration, et aucune procédure de pivot offensif n'est fourni.**

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Le cloud n'est pas un datacenter distant : c'est un **graphe de relations d'identité** où une seule clé API compromise peut mener, par une chaîne d'escalade de privilèges, au contrôle total d'un environnement en quelques minutes. En 2026, la surface d'attaque cloud a explosé avec la multiplication des identités non-humaines (service accounts, managed identities, workload identities, OIDC federation), la complexité des politiques IAM (des milliers de policies par environnement), et l'interconnexion croissante entre clouds (multi-cloud federation). Les attaquants ne ciblent plus des machines : ils ciblent des **identités** et enchaînent les permissions via des chemins graphables (Cartography, PMapper, BloodHound pour Entra ID). La défense ne protège plus des périmètres réseau : elle protège un **graphe d'identités**, surveille les **chaînes de permissions critiques** (toxic combinations), et détecte les **anomalies comportementales d'API** (CloudTrail, Entra ID Sign-in Logs, GCP Audit Logs).

* * *

## 1. Périmètre et taxonomie des actifs cloud

### 1.1 Typologie des identités et ressources ciblées

| Type d'identité / Ressource | AWS | Azure | GCP | Valeur souterraine |
| --- | --- | --- | --- | --- |
| **Utilisateur IAM humain** | IAM User | Entra ID User | Google Workspace User | Élevée (accès interactif) |
| **Identité de service** | IAM Role / Role Session | Service Principal / Managed Identity | Service Account | Critique (souvent sur-privilégiée) |
| **Identité de workload** | IRSA (EKS), Lambda Role | Workload Identity (AKS) | Workload Identity Federation | Critique (fédération inter-cloud) |
| **Clé d'accès statique** | Access Key (AKIA...) | Client Secret | Service Account Key JSON | Critique (persistante, rejouable) |
| **Fédération d'identité** | SAML / OIDC Provider | Federated Credentials | Workload Identity Pool | Critique (pivot inter-cloud) |
| **Stockage de données** | S3, EBS, RDS, DynamoDB | Blob, Disk, SQL, Cosmos | GCS, PD, Cloud SQL, Spanner | Élevée (PII, secrets) |
| **Compute** | EC2, Lambda, ECS, EKS | VM, Functions, ACI, AKS | GCE, Cloud Functions, GKE | Élevée (cryptojacking, C2) |
| **Métadonnées d'instance** | IMDSv1/v2 (169.254.169.254) | IMDS (169.254.169.254) | Metadata Server (metadata.google.internal) | Critique (vol de credentials) |

🟡 **Point d'attention** : les identités non-humaines représentent désormais **80 à 90 % des identités** dans un environnement cloud mature (estimation Wiz 2026). Elles sont rarement surveillées avec la même rigueur que les identités humaines et constituent la cible privilégiée des attaquants.

### 1.2 Ce qui se vend réellement sur les marchés souterrains

| Marchandise | Unité | Prix indicatif 2026 | Source |
| --- | --- | --- | --- |
| Clé d'accès AWS (lecture S3) | unité | 50–500 $ | Russian Market, forums ✓ |
| Clé d'accès AWS (Admin / `AdministratorAccess`) | unité | 2 000–50 000 $ | Forums d'élite, Telegram ✓✓ |
| Token OAuth Entra ID (avec MFA validé) | session | 200–5 000 $ | Russian Market, Infostealer logs ✓ |
| Service Account GCP (rôle Owner) | JSON key | 1 000–20 000 $ | Forums, contacts directs ✓ |
| Accès console cloud complet (session cookie) | session | 500–10 000 $ | Marketplaces, Telegram ✓ |
| Accès à un tenant Entra ID avec Global Admin | tenant | 5 000–100 000 $ | Forums d'élite ✓✓ |
| Accès à un cluster EKS/AKS/GKE (kubeconfig admin) | cluster | 2 000–30 000 $ | Contacts directs ✓ |

* * *

## 2. Évolution des attaques cloud 2019 → 2026

### 2.1 Cinq âges de l'attaque cloud

| Âge | Période | Paradigme dominant | Vecteur principal | Illustration |
| --- | --- | --- | --- | --- |
| **1. Buckets ouverts** | 2017–2019 | S3 publics, blobs ouverts | Scanning Internet, mauvaise configuration | Verizon, AWS buckets exposés † |
| **2. SSRF et métadonnées** | 2019–2021 | Vol de credentials via IMDSv1 | SSRF dans les applications web | Capital One (juillet 2019) ✓✓ |
| **3. Escalade IAM et graphes** | 2022–2023 | BloodHound pour Azure AD, PMapper pour AWS | Outils de graphing des permissions | Lapsus$ (Entra ID), UNC5537 (Snowflake) ✓✓ |
| **4. Fédération et multi-cloud** | 2024–2025 | Pivot via OIDC/SAML entre clouds | Compromission de trusts inter-cloud | Salesloft Drift (2024), Commission EU (2026) ✓✓ |
| **5. Identités de workload et supply chain** | 2025–2026 | Vol de tokens OIDC, compromission de runners CI/CD | Attaques sur les pipelines MLOps/DevOps | TeamPCP (2026), Binance (2026) ✓✓ |

### 2.2 Chiffres clés 2026

- **Orbit Security 2026** : une identité cloud moyenne dispose de **3 000+ permissions effectives**, dont 15 % sont critiques ✓.
- **Wiz 2026** : 65 % des environnements cloud ont au moins un chemin d'escalade de privilèges vers un rôle admin ✓.
- **Microsoft IOCTA 2026** : 40 % des compromissions cloud impliquent une identité non-humaine ✓✓.
- **AWS** : plus de 100 combinaisons toxiques de permissions IAM documentées (source : Rhino Security Labs, mise à jour 2026) ✓.
- **Coût moyen d'une compromission cloud** (IBM 2026) : 5,17 M$ (vs 4,88 M$ tous secteurs confondus) ✓.

* * *

## 3. Anatomie technique des primitives d'attaque par cloud

### 3.1 AWS : les primitives critiques

**Escalade de privilèges IAM** : une identité disposant de certaines permissions peut s'élever à `AdministratorAccess` via des chaînes spécifiques.

| Permission toxique | Chaîne d'escalade | Impact |
| --- | --- | --- |
| `iam:CreateAccessKey` sur un autre user | Créer une clé permanente pour un admin | Contrôle total du compte |
| `iam:PutUserPolicy` / `iam:AttachUserPolicy` | S'attacher `AdministratorAccess` | Contrôle total |
| `iam:CreateLoginProfile` | Créer un mot de passe de console pour un admin | Accès console |
| `sts:AssumeRole` vers un rôle admin | Assumer un rôle avec privilèges élevés | Accès temporaire admin |
| `iam:PassRole` + `lambda:CreateFunction` | Passer un rôle admin à une Lambda malveillante | Exécution de code avec privilèges élevés |
| `lambda:InvokeFunction` + `lambda:UpdateFunctionCode` | Modifier et invoquer une Lambda existante | Exécution de code arbitraire |
| `iam:PassRole` + `ec2:RunInstances` | Lancer une EC2 avec un rôle admin | Accès aux credentials via IMDS |
| `glue:CreateDevEndpoint` | Créer un endpoint Glue avec un rôle admin | Accès SSH avec privilèges élevés |
| `cloudformation:CreateStack` + `iam:PassRole` | Déployer une stack avec un rôle admin | Exécution de code via ressources créées |
| `sts:AssumeRoleWithWebIdentity` (avec fédération mal configurée) | Obtenir des credentials via un provider OIDC externe | Accès temporaire |

🟡 **Lecture** : la combinaison `iam:PassRole` + une permission de création de ressource compute (Lambda, EC2, ECS, Glue) est systématiquement toxique. C'est la primitive d'escalade la plus fréquemment exploitée.

**Attaque sur IMDS (Instance Metadata Service)** :
- **IMDSv1** (HTTP, sans token) : vulnérable aux SSRF. Un attaquant qui contrôle une application web peut récupérer les credentials du rôle IAM attaché à l'instance via `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>`.
- **IMDSv2** (session-oriented, token requis) : nécessite un header `X-aws-ec2-metadata-token` obtenu via PUT. Résiste aux SSRF simples, mais reste vulnérable si l'attaquant dispose d'un accès shell sur l'instance.
- **Défense** : désactiver IMDSv1 globalement via SCP (Service Control Policy), imposer IMDSv2 sur toutes les instances.

### 3.2 Azure / Entra ID : les primitives critiques

**Escalade Entra ID (ex-Azure AD)** :

| Permission toxique | Chaîne d'escalade | Impact |
| --- | --- | --- |
| `Directory Writers` + `Role Assignment` | S'attribuer Global Administrator | Contrôle total du tenant |
| `Privileged Role Administrator` | Attribuer des rôles à soi-même ou à d'autres | Contrôle total |
| `Application Administrator` | Créer des applications avec secrets, s'attribuer des rôles via app roles | Pivot vers les ressources Azure |
| `Cloud Application Administrator` | Ajouter des secrets aux applications existantes | Vol de credentials d'applications |
| `Authentication Administrator` | Réinitialiser les mots de passe des admins (sauf Global Admin) | Prise de contrôle de comptes |
| `User.Read.All` + `Group.Read.All` | Enumérer tous les utilisateurs et groupes | Reconnaissance complète |
| `Policy.ReadWrite.Authorization` | Modifier les politiques d'authentification (ex: désactiver MFA) | Affaiblissement des défenses |
| `Administrative Unit scoped roles` | Attribuer des rôles dans une unité administrative | Escalade ciblée |

**Attaque sur Managed Identities** :
- Les Managed Identities (System-Assigned ou User-Assigned) sont des identités non-humaines gérées par Azure, avec des credentials tournant automatiquement.
- **Vecteur d'attaque** : si une application est compromise (SSRF, RCE), l'attaquant peut interroger le metadata server (`http://169.254.169.254/metadata/identity/oauth2/token`) pour obtenir un token OAuth valide pour l'identité managée.
- **Défense** : limiter les permissions des Managed Identities au strict nécessaire, auditer régulièrement les affectations RBAC.

**Attaque sur la fédération (cross-tenant)** :
- Azure B2B collaboration permet à des utilisateurs externes d'accéder à un tenant.
- **Vecteur** : compromission d'un tenant partenaire → pivot vers le tenant cible via la relation de confiance.
- **Défense** : restreindre les invitations B2B, imposer le MFA pour les utilisateurs externes, auditer les relations de confiance cross-tenant.

### 3.3 GCP : les primitives critiques

**Escalade IAM GCP** :

| Permission toxique | Chaîne d'escalade | Impact |
| --- | --- | --- |
| `resourcemanager.projects.setIamPolicy` | S'attribuer le rôle Owner | Contrôle total du projet |
| `iam.serviceAccounts.setIamPolicy` | S'attribuer `iam.serviceAccountTokenCreator` sur un SA privilégié | Génération de tokens pour ce SA |
| `iam.serviceAccountKeys.create` | Créer une clé pour un SA privilégié | Accès persistant |
| `iam.serviceAccountTokenCreator` + `iam.serviceAccounts.getAccessToken` | Générer un token OAuth pour un SA | Accès temporaire |
| `compute.instances.setMetadata` | Ajouter une clé SSH aux métadonnées d'une instance | Accès SSH |
| `compute.instances.setIamPolicy` | S'attribuer des permissions sur une instance | Escalade ciblée |
| `cloudfunctions.functions.create` + `iam.serviceAccounts.actAs` | Déployer une fonction avec un SA privilégié | Exécution de code avec privilèges |
| `deploymentmanager.deployments.create` | Déployer des ressources avec des SA privilégiés | Escalade via infrastructure |

**Workload Identity Federation** :
- Mécanisme permettant à des workloads externes (AWS, on-prem, autres clouds) d'accéder à GCP sans clé de service account.
- **Vecteur d'attaque** : compromission du provider d'identité externe (ex: AWS OIDC) → pivot vers GCP.
- **Défense** : restreindre les audiences et les sujets autorisés, auditer les pools de fédération.

* * *

## 4. Anatomie d'une chaîne d'attaque cloud complète

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Accès Initial                                                │
│     • Clé API volée (Infostealer, fuite GitHub)                  │
│     • SSRF → vol de credentials IMDS                             │
│     • Phishing → compromission d'un compte humain                │
│     • Supply chain → runner CI/CD compromis                      │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Reconnaissance (Enumeration)                                │
│     • whoami / sts:GetCallerIdentity                             │
│     • Lister les rôles, policies, users, groupes                 │
│     • Cartographier les relations de confiance                   │
│     • Outils : aws-enum, ROADtools, gcloud iam, BloodHound      │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Escalade de Privilèges (Privilege Escalation)               │
│     • Identifier les chemins critiques (PMapper, BloodHound)     │
│     • Exploiter les permissions toxiques                         │
│     • Chaîner les primitives pour atteindre un rôle admin        │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Pivot et Mouvement Latéral                                  │
│     • Pivot inter-cloud via fédération (OIDC, SAML)              │
│     • Accès aux données sensibles (S3, Blob, SQL)                │
│     • Déploiement de ressources compute (cryptojacking, C2)      │
│     • Mouvement vers d'autres comptes / projets / tenants        │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. Persistance                                                   │
│     • Création de clés API secondaires                           │
│     • Backdoor IAM (nouvel utilisateur, rôle, federation)        │
│     • Lambda / Function C2 (invocation périodique)               │
│     • Modification des politiques de logging (désactivation)     │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  6. Exfiltration / Impact                                       │
│     • Vol de données (S3, Blob, SQL)                             │
│     • Destruction de ressources (wiper)                          │
│     • Cryptojacking (minage sur instances GPU)                   │
│     • Extorsion (double extorsion : chiffrement + exfiltration)  │
└─────────────────────────────────────────────────────────────────┘
```

* * *

## 5. Techniques de persistance cloud

### 5.1 AWS

| Technique | Mécanisme | Détection |
| --- | --- | --- |
| **Backdoor IAM User** | Création d'un utilisateur IAM avec clé d'accès et profil de console | Alerte sur `CreateUser` + `CreateAccessKey` + `CreateLoginProfile` |
| **Backdoor Role** | Création d'un rôle avec trust policy vers un compte attaquant | Alerte sur `CreateRole` avec `Principal` externe |
| **Lambda C2** | Lambda invoquée périodiquement via EventBridge, exécutant du code C2 | Alerte sur `CreateFunction` + `CreateRule` + invocation depuis IP inconnue |
| **API Gateway WebSocket C2** | API Gateway WebSocket servant de canal C2 bidirectionnel | Alerte sur `CreateApi` + déploiement vers IP inconnue |
| **CloudFront Function C2** | CloudFront Function exécutant du code malveillant au edge | Alerte sur `CreateFunction` + association à une distribution |
| **Désactivation de CloudTrail** | Arrêt du logging pour masquer les activités | Alerte sur `StopLogging` + `DeleteTrail` |
| **Modification de SCP** | Affaiblissement des Service Control Policies | Alerte sur `PutResourcePolicy` sur une OU |

### 5.2 Azure / Entra ID

| Technique | Mécanisme | Détection |
| --- | --- | --- |
| **Backdoor App Registration** | Création d'une application avec secret et permissions élevées | Alerte sur `Add application` + `Add credentials` |
| **Backdoor Service Principal** | Ajout d'un SP avec rôle élevé dans le tenant | Alerte sur `Add service principal` + `Add role assignment` |
| **Federation Backdoor** | Ajout d'un provider OIDC/SAML de confiance vers un tenant attaquant | Alerte sur `Add trusted external tenant` |
| **Conditional Access Backdoor** | Modification des politiques CA pour exclure l'attaquant | Alerte sur `Update conditional access policy` |
| **Authentication Methods Backdoor** | Ajout d'une méthode d'authentification forte à un compte compromis | Alerte sur `Register security info` |
| **PowerShell / Graph API C2** | Exécution de commandes via Microsoft Graph API | Alerte sur appels Graph anormaux (volume, fréquence, IP) |
| **Désactivation de l'audit** | Arrêt des logs de connexion ou d'audit | Alerte sur `Disable diagnostic settings` |

### 5.3 GCP

| Technique | Mécanisme | Détection |
| --- | --- | --- |
| **Backdoor Service Account** | Création d'un SA avec rôle Owner/Editor | Alerte sur `serviceAccounts.create` + `setIamPolicy` |
| **Backdoor Key** | Création d'une clé de service account pour un SA privilégié | Alerte sur `serviceAccountKeys.create` |
| **Cloud Function C2** | Cloud Function invoquée périodiquement via Cloud Scheduler | Alerte sur `functions.create` + `cloudscheduler.jobs.create` |
| **Pub/Sub C2** | Topics Pub/Sub servant de canal C2 | Alerte sur `topics.create` + abonnements suspects |
| **Workload Identity Backdoor** | Ajout d'un pool de fédération vers un provider attaquant | Alerte sur `workloadIdentityPools.create` |
| **Désactivation de Cloud Audit Logs** | Arrêt des logs d'audit | Alerte sur `logSinks.delete` + `update` |

🟡 **Lecture** : la persistance cloud repose massivement sur la **création de nouvelles identités** (users, roles, service accounts, keys) et sur **l'affaiblissement des contrôles de logging**. La détection de ces primitives est la première ligne de défense.

* * *

## 6. Études de cas

### 6.1 Capital One (juillet 2019) ✓✓
- **Mécanisme** : SSRF sur un WAF mal configuré → accès au metadata server IMDSv1 → vol des credentials d'un rôle IAM → accès à 100+ buckets S3 contenant des données de 106 M de clients.
- **Chaîne d'attaque** : SSRF → IMDSv1 → rôle IAM trop permissif (`s3:GetObject` sur tous les buckets) → exfiltration massive.
- **Leçon** : IMDSv1 est une faille critique. Le rôle IAM attaché à l'instance WAF n'aurait jamais dû avoir accès aux buckets de données clients. **Segmentation IAM** et **IMDSv2 obligatoire** sont les défenses clés.

### 6.2 Lapsus$ (2022) ✓✓
- **Mécanisme** : Compromission de comptes humains (phishing, achat de sessions sur Telegram) → élévation de privilèges dans Entra ID → accès aux repositories de code source (Okta, Nvidia, Microsoft, Samsung, Uber).
- **Chaîne d'attaque** : Session volée → Global Admin Entra ID → accès aux systèmes internes → exfiltration de code.
- **Leçon** : les identités humaines restent un vecteur majeur. Le MFA résistant au phishing (FIDO2) et la surveillance des sessions (token binding, anomaly detection) sont indispensables.

### 6.3 UNC5537 / Snowflake (avril-juin 2024) ✓✓
- **Mécanisme** : Identifiants volés via des Infostealers (certains anciens) → comptes sans MFA → accès à des instances Snowflake de clients (Ticketmaster, Santander, AT&T).
- **Chaîne d'attaque** : Infostealer → credentials valides → accès Snowflake → exfiltration de données → extorsion.
- **Leçon** : le MFA obligatoire et la rotation des credentials sont critiques. Les credentials volés peuvent rester valides pendant des années si non détectés.

### 6.4 Salesloft Drift (octobre 2024) ✓
- **Mécanisme** : Compromission d'une application SaaS (Salesloft Drift) → accès aux tokens OAuth de clients → pivot vers les tenants Entra ID et AWS des clients.
- **Chaîne d'attaque** : Supply chain SaaS → tokens OAuth volés → accès aux environnements cloud clients → exfiltration.
- **Leçon** : les intégrations SaaS sont une surface d'attaque critique. La gestion des tokens OAuth (durée de vie limitée, scopes minimaux, révocation rapide) est indispensable.

### 6.5 Commission européenne (mars 2026) ✓✓
- **Mécanisme** : Compromission de la chaîne d'approvisionnement via un paquet Python malveillant (LiteLLM, TeamPCP) → accès aux runners CI/CD → vol de secrets cloud → pivot vers les environnements de production.
- **Chaîne d'attaque** : Supply chain logicielle → runner CI/CD → secrets cloud → accès production.
- **Leçon** : les pipelines CI/CD sont des cibles de choix. L'épinglage des dépendances par empreinte, l'audit des workflows, et la gestion stricte des secrets sont indispensables.

### 6.6 Binance (février 2026) ✓
- **Mécanisme** : Ingénieur compromis via un installateur d'outil IA falsifié → accès aux clés API cloud → pivot vers les environnements de production → exfiltration de données sensibles.
- **Chaîne d'attaque** : Ingénierie sociale → poste de travail → clés API → cloud → exfiltration.
- **Leçon** : la compromission d'un seul poste de travail peut mener au contrôle total du cloud. L'isolation des postes sensibles, la gestion des secrets (coffres-forts), et la surveillance des accès cloud sont critiques.

* * *

## 7. Marché et chaîne de valeur

### 7.1 Acteurs

| Rôle | Fonction | Exemples 2026 |
| --- | --- | --- |
| **Collecteurs de credentials** | Opèrent des Infostealers, scrapent GitHub, achètent des sessions | Vidar 2.0, Lumma, StealC ✓ |
| **Courtiers d'accès cloud (IAB)** | Valident les accès, cartographient les permissions, revendent | Forums d'élite, Telegram ✓✓ |
| **Exploitants** | Utilisent les accès pour exfiltrer, extorquer, espionner | Ransomware groups, APT ✓ |
| **Outils de graphing** | Fournissent des outils pour cartographier les permissions | BloodHound, PMapper, Cartography ✓ |
| **Services de blanchiment** | Convertissent les profits en monnaie propre | Mixers, ponts, OTC ✓ |

### 7.2 Dynamique des prix

- **Loi de Gresham cloud** : les clés API basiques (lecture seule) inondent le marché à bas prix ; les accès avec chemin d'élévation vers admin atteignent des prix d'enchères très élevés.
- **Garantie de remplacement** : les IAB offrent un remplacement si l'accès est révoqué dans les 24-72h.
- **Vente avec preuve** : les accès sont vendus avec des captures d'écran prouvant les privilèges (résultat de `aws sts get-caller-identity`, liste des buckets, etc.).

* * *

## 8. Ingénierie de détection (SOC / Cloud Security)

### 8.1 Télémétrie à collecter

| Source | Événements clés |
| --- | --- |
| **AWS CloudTrail** | `AssumeRole`, `CreateAccessKey`, `PutUserPolicy`, `CreateUser`, `StopLogging`, appels depuis IP inconnues |
| **Azure Activity Log / Entra ID Sign-in Logs** | `Add credentials`, `Add role assignment`, `Update conditional access policy`, connexions depuis IP inconnues, MFA bypass |
| **GCP Cloud Audit Logs** | `serviceAccounts.create`, `setIamPolicy`, `serviceAccountKeys.create`, appels depuis IP inconnues |
| **VPC Flow Logs / NSG Flow Logs** | Connexions vers IP inconnues, trafic sortant inhabituel |
| **Endpoint (EDR)** | Exécution d'outils d'enumération cloud (aws-cli, az cli, gcloud, Pacu, ROADtools) |
| **Cloud Security Posture Management (CSPM)** | Mauvaises configurations (buckets publics, IMDSv1, rôles sur-privilégiés) |

### 8.2 Logique de détection

1. **Détection d'énumération** : alerte si une identité exécute plus de X appels d'API d'énumération (`ListUsers`, `ListRoles`, `GetCallerIdentity`) dans une fenêtre de temps courte.
2. **Détection d'escalade** : alerte critique sur toute tentative d'attribution de rôle admin (`AdministratorAccess`, `Global Administrator`, `Owner`) à une identité non approuvée.
3. **Détection de persistance** : alerte sur toute création d'identité (user, role, service account, key) suivie d'une connexion depuis une IP inconnue.
4. **Détection d'exfiltration** : alerte sur tout téléchargement massif de données (S3 `GetObject`, Blob `GetBlob`, SQL `SELECT`) vers une destination externe.
5. **Détection de désactivation de logs** : alerte critique sur toute tentative d'arrêt ou de modification des logs d'audit.
6. **Détection d'anomalie géographique** : alerte sur toute connexion depuis un pays ou un ASN inhabituel (Impossible Travel).
7. **Détection de toxic combinations** : utilisation d'outils comme PMapper, BloodHound, ou Cartography pour identifier et surveiller les chemins d'escalade critiques.

🟡 **Principe** : la détection cloud repose sur l'analyse des **logs d'API** (CloudTrail, Activity Log, Audit Logs) et sur la **corrélation des événements** (énumération → escalade → persistance → exfiltration). Un seul événement peut être légitime ; une chaîne d'événements est suspecte.

### 8.3 Outils de détection et d'audit

| Outil | Fonction | Licence |
| --- | --- | --- |
| **ScoutSuite** | Audit multi-cloud des configurations | Open-source (Apache 2.0) ✓ |
| **Prowler** | Audit multi-cloud des configurations (AWS, Azure, GCP) | Open-source (Apache 2.0) ✓ |
| **CloudSploit** | Audit des configurations cloud | Open-source (BSD) ✓ |
| **PMapper** | Cartographie des chemins d'escalade IAM AWS | Open-source ✓ |
| **BloodHound** | Cartographie des chemins d'escalade Entra ID / AD | Open-source (v4) / Commercial (v5) ✓✓ |
| **Cartography** | Cartographie multi-cloud des relations d'identité | Open-source (Apache 2.0) ✓ |
| **CloudMapper** | Visualisation des environnements AWS | Open-source (BSD) ✓ |
| **ROADtools** | Framework d'audit et d'exploitation Entra ID | Open-source ✓ |
| **Pacu** | Framework d'exploitation AWS (à utiliser uniquement en red team autorisé) | Open-source ✓ |
| **Wiz / Orca / Prisma Cloud** | CSPM commerciaux avec détection de menaces | Commercial ✓ |

* * *

## 9. Méthodologie d'investigation

### 9.1 Phases

1. **Détection** : alerte sur un événement suspect (énumération, escalade, connexion anormale).
2. **Préservation** : activation de la rétention complète des logs (CloudTrail, Activity Log, Audit Logs), capture des snapshots des ressources compromises.
3. **Analyse des logs** : reconstruction de la chaîne d'attaque (qui, quoi, quand, où, comment).
4. **Cartographie de l'impact** : quelles ressources ont été compromises ? Quelles données ont été exfiltrées ?
5. **Confinement** : révocation des credentials compromis, suppression des identités backdoor, rotation des secrets.
6. **Éradication** : suppression des ressources malveillantes (Lambda, Functions, instances), correction des configurations.
7. **Retour d'expérience** : mise à jour des politiques IAM, renforcement des contrôles, amélioration de la détection.

### 9.2 Questions directrices

- Quelle est l'identité initiale compromise ? (humaine, service, workload)
- Quel est le chemin d'escalade emprunté ? (quelles permissions ont été exploitées ?)
- Y a-t-il eu pivot vers d'autres clouds ou d'autres comptes/tenants ?
- Quelles données ont été exfiltrées ? (volume, type, sensibilité)
- Des identités backdoor ont-elles été créées ? (users, roles, keys, federation)
- Les logs d'audit ont-ils été désactivés ou modifiés ?
- Quelles ressources malveillantes ont été déployées ? (Lambda, Functions, instances)

* * *

## 10. Défense : architecture et maturité

### 10.1 Principes d'architecture

- **Moindre privilège** : aucune identité (humaine ou non-humaine) ne doit disposer de permissions supérieures à ce qui est strictement nécessaire.
- **Zéro confiance** : aucune confiance implicite ; vérification continue de l'identité, de l'appareil et du contexte.
- **Segmentation** : isolation des environnements (production, développement, test), des comptes, des projets, des tenants.
- **Gestion des secrets** : aucune clé statique ; utilisation de credentials à courte durée de vie (STS tokens, managed identities, workload identity).
- **Logging complet** : activation de tous les logs d'audit, rétention longue (1 an minimum), protection contre la modification.
- **Défense en profondeur** : MFA résistant au phishing, Conditional Access, SCP, policies RBAC, CSPM, détection de menaces cloud.

### 10.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- MFA obligatoire sur tous les comptes humains.
- Désactivation d'IMDSv1, imposition d'IMDSv2.
- Audit initial des configurations avec ScoutSuite / Prowler.
- Interdiction des clés d'accès statiques pour les workloads (utilisation de managed identities).

**Niveau 2 : Détection structurée**
- Cartographie des chemins d'escalade avec PMapper / BloodHound / Cartography.
- Détection des toxic combinations et surveillance des permissions critiques.
- CSPM en continu avec alertes sur les mauvaises configurations.
- Intégration des logs cloud dans un SIEM avec règles de détection d'énumération, escalade, persistance.

**Niveau 3 : Capacité proactive et résiliente**
- Rotation automatique des credentials (clés API, secrets, certificats).
- Détection de menaces cloud (Cloud Detection and Response - CDR) avec Wiz, Orca, ou Microsoft Defender for Cloud.
- Exercices réguliers de simulation d'attaque cloud (Red Teaming, tabletop exercises).
- Participation à des initiatives de partage d'informations (ISAC, consortiums sectoriels).

### 10.3 Test express en huit questions

1. Le MFA est-il obligatoire pour **tous** les comptes humains, sans exception ?
2. IMDSv1 est-il désactivé globalement via une SCP (AWS) ou une policy (Azure/GCP) ?
3. Avez-vous cartographié les chemins d'escalade de privilèges avec PMapper / BloodHound / Cartography ?
4. Les identités non-humaines (service accounts, managed identities) sont-elles auditées régulièrement ?
5. Les logs d'audit (CloudTrail, Activity Log, Audit Logs) sont-ils activés, protégés et rétentionnés au moins 1 an ?
6. Avez-vous des règles de détection pour l'énumération, l'escalade, la persistance et l'exfiltration ?
7. Les clés d'accès statiques sont-elles interdites pour les workloads (utilisation de managed identities) ?
8. Effectuez-vous des exercices réguliers de simulation d'attaque cloud (Red Teaming) ?

* * *

## 11. Annexes opérationnelles

### 11.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **CSPM (Cloud Security Posture Management)** | Outil de détection continue des mauvaises configurations cloud. |
| **CDR (Cloud Detection and Response)** | Outil de détection et de réponse aux menaces cloud. |
| **IMDS (Instance Metadata Service)** | Service de métadonnées accessible depuis les instances cloud, fournissant des informations sur l'instance et ses credentials. |
| **Managed Identity** | Identité gérée par le fournisseur cloud, avec credentials tournant automatiquement. |
| **SCP (Service Control Policy)** | Policy AWS appliquée au niveau de l'organisation ou de l'OU, limitant les permissions des comptes membres. |
| **Toxic Combination** | Combinaison de permissions IAM permettant une escalade de privilèges. |
| **Workload Identity** | Identité associée à un workload (pod Kubernetes, fonction, instance), permettant un accès granulaire aux ressources cloud. |
| **Graph d'attaque** | Représentation graphique des relations d'identité et des chemins d'escalade (BloodHound, PMapper, Cartography). |

### 11.2 Points à vérifier avant diffusion externe

01. **Cadre légal** : l'utilisation d'outils d'exploitation (Pacu, ROADtools) doit être strictement encadrée par des autorisations de red teaming.
02. **Ne pas interagir** : il est strictement interdit de tenter d'exploiter des chemins d'escalade dans des environnements de production sans autorisation explicite.
03. **Marquage TLP** : ce document est TLP:CLEAR. Les IoC spécifiques (clés API compromises, adresses IP d'attaquants) découverts lors d'incidents réels doivent être traités en TLP:AMBER ou TLP:RED.

### 11.3 Références et standards (décembre 2026)

- **MITRE ATT&CK Cloud Matrix** : https://attack.mitre.org/matrices/enterprise/cloud/
- **AWS Well-Architected Security Pillar** : https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/
- **Azure Security Benchmark** : https://learn.microsoft.com/en-us/security/benchmark/azure/
- **GCP Security Foundations** : https://cloud.google.com/architecture/security-foundations
- **Rhino Security Labs** : recherches sur les escalades de privilèges IAM (2022-2026)
- **SpecterOps** : BloodHound et recherches sur les chemins d'escalade Entra ID
- **NIST SP 800-207** : Zero Trust Architecture
- **CIS Benchmarks** : benchmarks de sécurité pour AWS, Azure, GCP

---

*Ce dossier est une carte de référence technique : datée, structurée et explicite sur les chemins d'attaque cloud. L'objectif est de fournir aux équipes de sécurité (CISO, Cloud Security Architects, SOC, DFIR) une compréhension claire des risques pesant sur les environnements cloud pour mieux les protéger.*
