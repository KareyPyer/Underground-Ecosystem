# Surface d'attaque Kubernetes — Pods malveillants, RBAC et compromission de clusters

**Dossier technique défensif · Édition du 9 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Cloud Attack Paths », « Supply Chain des modèles IA » et « Industrialisation de la menace ». Il se concentre sur les vecteurs d'attaque spécifiques aux environnements orchestrés par conteneurs, en particulier Kubernetes (K8s), et les mécanismes de persistance ou d'escalade au sein de ces clusters.

**Posture** : analyse d'architecte Cloud Native et d'investigateur DFIR orientée détection, preuve et durcissement. Les primitives d'attaque, les configurations à risque et les mécanismes de persistance sont décrits au niveau nécessaire pour concevoir des défenses, auditer les clusters et mener une enquête. **Aucun manifeste d'exploitation, aucun script d'évasion de conteneur, et aucune procédure de prise de contrôle de cluster n'est fourni.**

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Kubernetes n'est pas simplement un outil de déploiement : c'est un **système d'exploitation distribué** avec une surface d'attaque massive et complexe. En 2026, la compromission d'un cluster ne repose plus sur l'exploitation de vulnérabilités zero-day du moteur lui-même (devenues rares grâce aux mises à jour rapides), mais sur **l'abus de configurations légitimes** (RBAC trop permissif, pods privilégiés, montage de sockets hôte) et la **supply chain des images**. Une fois qu'un attaquant obtient l'exécution de code dans un pod mal configuré, le pivot vertical (vers le nœud hôte) et horizontal (vers le plan de contrôle ou d'autres namespaces) est souvent trivial. La défense ne protège plus un périmètre réseau : elle applique le **Zero Trust au niveau du workload**, durcit les identités (Service Accounts) et surveille le comportement runtime via l'observabilité eBPF.

* * *

## 1. Périmètre et taxonomie des actifs Kubernetes

### 1.1 Typologie des cibles au sein d'un cluster

| Composant | Rôle | Risque si compromis | Exemples de vecteurs 2026 |
| --- | --- | --- | --- |
| **Workloads (Pods/Deployments)** | Exécution des applications métier | Point d'entrée initial, pivot vers l'hôte ou le réseau | Images de base compromises, variables d'environnement avec secrets, pods privilégiés |
| **Identités (Service Accounts)** | Identité des pods pour communiquer avec l'API Server | Escalade de privilèges, accès aux secrets, mouvement latéral | Montage automatique du token `default`, rôles `cluster-admin` attribués par erreur |
| **Stockage (Secrets, ConfigMaps, Volumes)** | Gestion des configurations et données sensibles | Vol de credentials, exfiltration de données | Montage de `hostPath` (`/etc`, `/var/run`), secrets en clair dans les variables d'environnement |
| **Réseau (Services, Ingress, NetworkPolicies)** | Communication inter-pods et externe | Exposition de services internes, sniffing, pivot | Absence de NetworkPolicies, Ingress sans authentification, services de type `NodePort` exposés |
| **Plan de contrôle (API Server, etcd, Kubelet)** | Cerveau et état du cluster | Contrôle total du cluster, destruction, persistance | etcd non chiffré ou sans authentification, API Server exposé sur Internet, webhooks d'admission malveillants |
| **Registres et Supply Chain** | Stockage des images et charts Helm | Distribution de malware à l'échelle du cluster | Images non signées, dépendances Helm compromises, typosquatting sur Docker Hub / GHCR |

🟡 **Point d'attention** : le service account `default` est la cible n°1 des attaques post-exploitation. Par défaut dans de nombreuses configurations legacy, il est monté automatiquement dans chaque pod et peut parfois disposer de permissions dangereuses s'il a été lié à un rôle trop permissif au niveau du cluster.

* * *

## 2. Évolution des attaques Kubernetes (2018 → 2026)

### 2.1 Cinq âges de la menace Cloud Native

| Âge | Période | Paradigme dominant | Vecteur principal | Illustration |
| --- | --- | --- | --- | --- |
| **1. Le Far West** | 2018–2020 | Dashboards K8s exposés sans authentification, API Server ouvert | Scanning de masse (Shodan), accès direct à l'API | Dashboards publics, mining massif sur clusters non sécurisés † |
| **2. Prise de conscience RBAC** | 2020–2022 | Durcissement de l'API, mais erreurs de configuration massives | Abus de Service Accounts, pods avec `privileged: true` | Campagnes TeamTNT ciblant les configurations faibles ✓ |
| **3. Supply Chain & Registres** | 2022–2024 | Focus sur les images et les dépendances | Images de base compromises, charts Helm malveillants, typosquatting | Attaques sur les registres publics, dépendances npm/Python dans les images ✓✓ |
| **4. Évasion et persistance avancée** | 2024–2025 | Techniques d'évasion de conteneur sophistiquées | Abus de `sys_ptrace`, montage de `/proc`, eBPF malveillant | Campagne Blackrota, utilisation de rootkits container-aware ✓✓ |
| **5. Défense Runtime et eBPF (2026)** | 2026+ | Détection comportementale fine, Zero Trust workload | Détection d'anomalies système, signature d'images (Cosign), PSA | Adoption massive de Falco/Tetragon, Pod Security Admission obligatoire ✓ |

### 2.2 Chiffres clés 2026

- **MITRE ATT&CK for Kubernetes** : plus de 40 techniques spécifiques documentées, en croissance constante ✓.
- **Wiz / Sysdig 2026** : 30 % des clusters de production exécutent au moins un pod avec des privilèges élevés (`privileged`, `hostNetwork`, ou `hostPID`) ✓✓.
- **Cryptojacking** : reste la motivation n°1 (60 % des incidents K8s), mais l'exfiltration de secrets cloud (pour pivoter vers AWS/Azure/GCP) est en hausse de 45 % ✓.
- **Images non signées** : plus de 80 % des déploiements en 2026 n'utilisent pas de vérification de signature d'image (Cosign/Notary) en production ✓.

* * *

## 3. Anatomie technique des vecteurs d'attaque

### 3.1 Vecteur 1 : Évasion de conteneur et accès à l'hôte (Node)

Un conteneur n'est qu'un processus isolé par des namespaces et des cgroups. Si ces protections sont affaiblies, l'évasion vers le nœud hôte (Node) est possible.

| Configuration à risque | Mécanisme d'abus | Impact |
| --- | --- | --- |
| `privileged: true` | Le conteneur a tous les capabilités Linux et ignore les restrictions de sécurité. | Contrôle total du nœud hôte, montage de n'importe quel système de fichiers. |
| `hostPID: true` ou `hostNetwork: true` | Le conteneur partage l'espace de processus ou le réseau de l'hôte. | Capacité de tuer des processus hôte (ex: `kubelet`), sniffing du trafic réseau du nœud. |
| Montage de `hostPath` (ex: `/`, `/etc`, `/var/run`) | Le conteneur a accès en lecture/écriture aux fichiers de l'hôte. | Vol de `/etc/shadow`, modification des crontabs, accès au socket Docker/containerd (`/var/run/docker.sock`). |
| Capabilités dangereuses (ex: `SYS_ADMIN`, `SYS_PTRACE`) | Permet d'attacher des débogueurs ou de monter des systèmes de fichiers. | Évasion via des outils comme `gdb` ou exploitation de vulnérabilités du noyau. |

🟡 **Lecture** : le montage de `/var/run/docker.sock` ou `/run/containerd/containerd.sock` est l'équivalent d'une clé root. Un attaquant peut simplement lancer un nouveau conteneur privilégié depuis l'intérieur du conteneur compromis.

### 3.2 Vecteur 2 : Abus de RBAC et de Service Accounts

Le contrôle d'accès basé sur les rôles (RBAC) est la pierre angulaire de la sécurité K8s, mais il est souvent mal configuré.

- **Vol de token de Service Account** : Par défaut, un token est monté dans `/var/run/secrets/kubernetes.io/serviceaccount/token`. Si le pod est compromis, ce token est volé.
- **Escalade via `cluster-admin`** : Si le Service Account compromis est lié (via `ClusterRoleBinding`) au rôle `cluster-admin`, l'attaquant peut créer des pods privilégiés, lire tous les secrets du cluster, ou modifier les configurations du plan de contrôle.
- **Abus de `SubjectAccessReview`** : L'attaquant utilise l'API pour tester quelles actions il est autorisé à effectuer, cartographiant ainsi les chemins d'escalade de manière automatisée (outils comme `Peirates` ou `CDK`).

### 3.3 Vecteur 3 : Compromission du Plan de Contrôle

Le plan de contrôle est la cible ultime. Sa compromission signifie le contrôle total du cluster.

- **etcd non sécurisé** : etcd stocke tout l'état du cluster, y compris les secrets (souvent en base64, donc en clair si `EncryptionConfiguration` n'est pas activé). Un accès réseau à etcd (port 2379) sans authentification mène à une compromission totale.
- **API Server exposé** : Si l'API Server est accessible depuis Internet sans authentification forte (mTLS, OIDC), il est vulnérable au brute-force ou à l'exploitation de tokens volés.
- **Admission Webhooks malveillants** : Un webhook dynamique compromis peut intercepter et modifier les requêtes de création de pods à la volée (ex: injecter un sidecar malveillant ou modifier l'image tirée).

### 3.4 Vecteur 4 : Supply Chain des images et Helm

- **Images compromises** : Une image de base (ex: `node:18`) est compromise sur le registre public. Le cluster la tire et l'exécute.
- **Helm Charts malveillants** : Un chart Helm populaire contient une dépendance vers un dépôt externe non vérifié, téléchargeant un payload au moment de l'installation (`helm install`).
- **Typosquatting** : Déploiement d'une image nommée `kube-proxy-officiel` au lieu de `kube-proxy`.

* * *

## 4. Marché et chaîne de valeur

### 4.1 Acteurs

| Rôle | Fonction | Exemples 2026 |
| --- | --- | --- |
| **Scanners automatisés** | Botnets cherchant des API K8s ou des dashboards exposés | TeamTNT, Kinsing, Mozi (adapté) ✓ |
| **Opérateurs de Cryptojacking** | Exploitent les ressources CPU/GPU des clusters | Groupes ciblant les environnements cloud et les clusters de recherche ✓✓ |
| **APT (Advanced Persistent Threats)** | Espionnage industriel, sabotage, pivot vers le cloud | Blackrota, TeamTNT (évolution), groupes étatiques ciblant les infrastructures critiques ✓✓ |
| **Fournisseurs d'outils d'audit** | Développement d'outils de post-exploitation K8s | CDK (Cloud Native Deployment Kit), Peirates, KubeHunter ✓ |

### 4.2 Modèles de monétisation

1. **Cryptojacking** : Utilisation des ressources du cluster (surtout les nœuds avec GPU ou CPU haute performance) pour miner des cryptomonnaies (Monero, ou détournement de cycles d'inférence IA).
2. **Pivot Cloud** : Le cluster K8s est utilisé comme tremplin. Les secrets AWS/GCP/Azure volés dans les pods sont utilisés pour compromettre l'infrastructure cloud sous-jacente, bien plus lucrative.
3. **Ransomware de données K8s** : Chiffrement des Persistent Volumes (PV) ou menaces de suppression des namespaces de production si une rançon n'est pas payée.
4. **Vente d'accès** : Un IAB (Initial Access Broker) vend l'accès à un cluster de production d'une entreprise du Fortune 500 sur des forums underground.

* * *

## 5. Études de cas

### 5.1 TeamTNT et l'automatisation du mining K8s (2020-2024) ✓✓
- **Mécanisme** : TeamTNT a développé des scripts bash sophistiqués qui, une fois exécutés dans un pod, désactivent les journaux d'audit, tuent les processus de sécurité concurrents, et déploient des mineurs de cryptomonnaie. Ils ciblent spécifiquement les configurations avec `docker.sock` monté ou des permissions RBAC faibles.
- **Leçon** : L'automatisation de la post-exploitation K8s est mature. La détection doit se faire au niveau du comportement système (exécution de scripts de minage, modification de crontab), pas seulement de la signature du fichier.

### 5.2 Campagne Blackrota (2022-2025) ✓✓
- **Mécanisme** : Un groupe d'attaquants a ciblé des clusters Kubernetes mal configurés pour y déployer des mineurs. Ils utilisaient des techniques d'évasion avancées, comme l'exécution de payloads en mémoire et l'abus de ressources système légitimes pour masquer leur activité.
- **Leçon** : Les attaquants adaptent leurs techniques aux spécificités de l'orchestration, rendant les EDR traditionnels (conçus pour les VM) moins efficaces sans agents spécifiques ou sans télémétrie eBPF.

### 5.3 Compromission de la supply chain Helm (Hypothèse prospective 2026 basée sur des tendances) 🔪
- **Mécanisme** : Des chercheurs ont démontré la faisabilité d'injecter des dépendances malveillantes dans des charts Helm open-source populaires hébergés sur des dépôts publics. Lors du déploiement, le chart téléchargeait une image backdoorée depuis un registre contrôlé par l'attaquant.
- **Leçon** : La confiance dans les dépôts Helm publics est un risque. L'utilisation de registres internes (Harbor, Artifactory) avec scan et signature des images est impérative.

* * *

## 6. Ingénierie de détection (SOC / Cloud Native Security)

La détection dans Kubernetes nécessite une approche à plusieurs couches : audit du plan de contrôle, analyse des configurations et surveillance runtime.

### 6.1 Télémétrie à collecter

| Source | Événements clés |
| --- | --- |
| **API Server Audit Logs** | Création de pods privilégiés, création de `ClusterRoleBinding` vers `cluster-admin`, lectures massives de secrets, connexions depuis des IP inhabituelles. |
| **Kubelet Logs** | Démarrage de conteneurs, échecs d'authentification, téléchargement d'images depuis des registres non approuvés. |
| **Runtime / eBPF (Falco, Tetragon)** | Exécution de shells (`/bin/sh`, `/bin/bash`) dans des conteneurs, montage de systèmes de fichiers sensibles (`/etc`, `/var/run`), modifications de binaires système, connexions réseau sortantes inhabituelles depuis un pod. |
| **Réseau (Cilium/Hubble, Calico)** | Flux réseau inter-pods anormaux (ex: un pod frontend qui tente de communiquer directement avec etcd), connexions vers des IP de mining pools ou des C2 connus. |
| **Registre d'images** | Alertes de vulnérabilités (CVE) dans les images déployées, absence de signature Cosign/Notary. |

### 6.2 Logique de détection (Règles Sigma / Falco)

1. **Détection de pod privilégié** : Alerte critique sur toute création de pod avec `securityContext.privileged: true` ou montage de `/var/run/docker.sock`.
2. **Détection d'évasion** : Alerte si un processus dans un conteneur tente d'accéder à des périphériques sensibles (`/dev/mem`, `/dev/kmem`) ou d'exécuter des outils de contournement (`nsenter`, `chroot`).
3. **Détection d'abus de Service Account** : Alerte si un pod utilise le token du service account `default` pour effectuer des actions d'écriture (POST, PUT, DELETE) sur l'API Server.
4. **Détection de mouvement latéral** : Alerte si un pod d'un namespace `frontend` tente de scanner ou de communiquer avec le namespace `kube-system`.
5. **Détection de cryptojacking** : Alerte sur l'exécution de processus connus de minage (`xmrig`, `kdevtmpfsi`) ou sur une consommation CPU/GPU anormalement élevée et soutenue sur un nœud spécifique.

🟡 **Principe** : La détection statique (scan d'image) est nécessaire mais insuffisante. La détection runtime (eBPF) est indispensable pour capturer les comportements d'évasion et d'exécution qui contournent les contrôles de configuration.

* * *

## 7. Méthodologie d'investigation

### 7.1 Phases

1. **Détection et Triage** : Identification de l'anomalie (alerte Falco, pic de CPU, log d'audit suspect).
2. **Préservation** : **Ne pas supprimer immédiatement le pod compromis.** Isoler le nœud (cordon sanitaire réseau), capturer les logs du pod (`kubectl logs`), l'état du pod (`kubectl get pod -o yaml`), et si possible, un dump de la mémoire ou du système de fichiers du conteneur pour analyse forensique.
3. **Analyse de la configuration** : Examiner le manifeste du pod pour identifier les vecteurs d'entrée (RBAC, volumes montés, variables d'environnement).
4. **Cartographie de l'impact** : Utiliser les logs d'audit de l'API Server pour déterminer quelles autres ressources ont été consultées ou modifiées par le Service Account compromis.
5. **Confinement** : Révoquer le token du Service Account, supprimer le pod malveillant, appliquer des NetworkPolicies pour bloquer les communications C2.
6. **Éradication et Remédiation** : Corriger la configuration RBAC, supprimer les images compromises du registre, patcher les vulnérabilités, et renforcer les politiques de sécurité (PSA).

### 7.2 Questions directrices

- Le pod compromis disposait-il de privilèges élevés (`privileged`, `hostPath`) ?
- Quel Service Account le pod utilisait-il, et quelles étaient ses permissions RBAC ?
- L'image du pod provenait-elle d'un registre de confiance et était-elle signée ?
- Des secrets (cloud, bases de données) étaient-ils accessibles depuis ce pod ?
- L'attaquant a-t-il tenté de communiquer avec l'API Server ou d'autres pods du cluster ?

* * *

## 8. Défense : architecture et maturité

### 8.1 Principes d'architecture

- **Pod Security Admission (PSA)** : Remplacer les anciennes Pod Security Policies (PSP) par PSA pour appliquer des standards de sécurité (Privileged, Baseline, Restricted) au niveau du namespace.
- **Moindre privilège RBAC** : Ne jamais lier le service account `default` à des rôles puissants. Créer des service accounts dédiés avec des permissions minimales pour chaque application.
- **Signature et vérification des images** : Utiliser des outils comme Cosign (Sigstore) ou Notary pour signer les images et configurer des Admission Controllers (ex: Kyverno, OPA Gatekeeper) pour rejeter les images non signées.
- **Isolation réseau** : Appliquer des NetworkPolicies par défaut (Default Deny) et n'autoriser que le trafic strictement nécessaire entre les pods.
- **Chiffrement des secrets** : Activer le chiffrement des secrets au repos dans etcd (`EncryptionConfiguration`).

### 8.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Désactivation de l'authentification anonyme sur l'API Server.
- Utilisation de RBAC (désactivation de ABAC).
- Scan des images pour les CVE avant le déploiement.
- Interdiction des pods `privileged` sauf justification exceptionnelle et documentée.

**Niveau 2 : Détection structurée**
- Activation et centralisation des logs d'audit de l'API Server.
- Déploiement d'une solution de détection runtime basée sur eBPF (Falco, Tetragon).
- Mise en place de NetworkPolicies pour segmenter le trafic.
- Utilisation de l'outil `kube-bench` pour auditer régulièrement la conformité aux CIS Benchmarks.

**Niveau 3 : Capacité proactive et résiliente**
- Mise en œuvre de l'admission contrôlée (Kyverno/OPA) pour empêcher le déploiement de configurations non conformes (shift-left).
- Signature cryptographique de toutes les images et charts Helm (Supply Chain Security).
- Chiffrement des secrets dans etcd.
- Exercices réguliers de Red Teaming spécifique à Kubernetes (utilisation d'outils comme `cdk` ou `peirates` dans un environnement de pré-production).

### 8.3 Test express en huit questions

1. L'authentification anonyme est-elle désactivée sur votre API Server ?
2. Utilisez-vous Pod Security Admission (PSA) pour restreindre les pods privilégiés au niveau des namespaces ?
3. Le service account `default` est-il explicitement privé de permissions dangereuses (pas de `ClusterRoleBinding`) ?
4. Les images déployées en production sont-elles scannées pour les vulnérabilités et vérifiées par signature (Cosign) ?
5. Avez-vous activé les logs d'audit de l'API Server et les ingérez-vous dans votre SIEM ?
6. Une solution de détection runtime (ex: Falco, Tetragon) est-elle déployée sur vos nœuds de calcul ?
7. Les NetworkPolicies sont-elles utilisées pour isoler les namespaces critiques (ex: `kube-system`) du reste du cluster ?
8. Les secrets sensibles sont-ils chiffrés au repos dans etcd ?

* * *

## 9. Annexes opérationnelles

### 9.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **eBPF (Extended Berkeley Packet Filter)** | Technologie du noyau Linux permettant d'exécuter des programmes sandboxés de manière sûre et efficace, utilisée pour l'observabilité et la sécurité runtime (ex: Falco, Tetragon). |
| **etcd** | Base de données clé-valeur distribuée qui stocke l'état de configuration du cluster Kubernetes. Cible de choix en raison des secrets qu'elle contient. |
| **NetworkPolicy** | Ressource Kubernetes spécifiant comment les groupes de pods sont autorisés à communiquer entre eux et avec d'autres points de terminaison réseau. |
| **Pod Security Admission (PSA)** | Contrôleur d'admission intégré à Kubernetes qui applique les standards de sécurité des pods (Privileged, Baseline, Restricted) au niveau du namespace. |
| **RBAC (Role-Based Access Control)** | Mécanisme de régulation de l'accès aux ressources du cluster en fonction des rôles des utilisateurs ou des service accounts. |
| **Service Account** | Type de compte d'utilisateur géré par l'API Kubernetes, destiné à être utilisé par les processus s'exécutant dans des pods pour s'authentifier auprès de l'API Server. |
| **Supply Chain Attack (K8s)** | Compromission d'un élément de la chaîne de construction ou de déploiement (image de base, chart Helm, dépendance) pour infecter le cluster lors du déploiement. |

### 9.2 Points à vérifier avant diffusion externe

01. **Manipulation des preuves** : Lors d'une investigation, la suppression immédiate d'un pod malveillant peut détruire des preuves volatiles. Privilégier l'isolation (cordon sanitaire) avant l'éradication.
02. **Faux positifs** : Les outils de détection runtime (eBPF) peuvent générer du bruit. Un calibrage fin des règles est nécessaire pour s'adapter aux spécificités des applications métier.
03. **Marquage TLP** : Ce document est TLP:CLEAR. Les indicateurs de compromission (IoC) spécifiques (hachages d'images malveillantes, adresses IP de C2, noms de domaines de mining) découverts lors d'incidents réels doivent être traités en TLP:AMBER ou TLP:RED.

### 9.3 Références et standards (décembre 2026)

- **MITRE ATT&CK for Kubernetes** : https://attack.mitre.org/matrices/enterprise/containers/kubernetes/
- **CIS Benchmarks for Kubernetes** : https://www.cisecurity.org/benchmark/kubernetes
- **Kubernetes Pod Security Standards** : https://kubernetes.io/docs/concepts/security/pod-security-standards/
- **Falco (Cloud Native Runtime Security)** : https://falco.org/
- **KubeHunter** : Outil de test d'intrusion pour clusters Kubernetes (Aqua Security)
- **Peirates / CDK** : Outils open-source de post-exploitation Kubernetes (à utiliser uniquement en Red Teaming autorisé)
- **Sigstore / Cosign** : Standards de signature et de vérification d'artefacts logiciels

---

*Ce dossier est une carte de référence technique : datée, structurée et explicite sur les vecteurs d'attaque spécifiques aux environnements orchestrés. L'objectif est de fournir aux équipes de sécurité (Cloud Security, SRE, SOC, DFIR) une compréhension claire des risques pesant sur les clusters Kubernetes pour mieux les protéger, de la supply chain jusqu'au runtime.*
