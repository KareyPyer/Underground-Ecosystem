# Catalogue des services d'hébergement de fichiers et Pastebins Underground — Vecteurs, artefacts et investigation

**Dossier technique défensif · Édition du 9 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Écosystème des Forums et Canaux Underground », « Industrialisation de la menace » et « Cloud Attack Paths ». Il se concentre sur les infrastructures de stockage et de partage de texte/fichiers utilisées par les acteurs malveillants pour le staging, l'exfiltration et la commande et contrôle (C2).

**Posture** : analyse d'architecte réseau et d'investigateur DFIR/CTI orientée détection, preuve et réponse. Les services, leurs mécanismes d'abus et les artefacts laissés sont décrits pour concevoir des règles de filtrage, des politiques DLP et des méthodologies d'enquête. **Aucun guide d'upload de malware, aucun script d'automatisation d'abus, et aucune procédure de contournement des politiques d'hébergement n'est fourni.**

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Les acteurs malveillants ne construisent plus systématiquement leurs propres infrastructures d'hébergement. Par souci d'économie, de résilience et d'anonymat, ils abusent massivement de services légitimes (GitHub, Discord, Google Drive) ou de plateformes "tolérantes" (bulletproof hosting, pastebins éphémères). Cette stratégie du **"Living off the Land" appliqué à l'infrastructure** rend le blocage par liste noire (blacklisting) de domaines inefficace, car les URL changent constamment et les services légitimes ne peuvent être bloqués sans impact métier. La défense ne doit pas se concentrer sur la liste des domaines, mais sur le **comportement** (exfiltration de données vers ces plateformes, téléchargement de scripts depuis des URLs "raw", utilisation d'API de paste comme Dead Drop Resolvers pour le C2).

* * *

## 1. Périmètre et taxonomie des services d'hébergement

| Catégorie | Exemples typiques (2026) | Usage souterrain principal | Avantage pour l'attaquant |
| --- | --- | --- | --- |
| **Pastebins classiques** | Pastebin.com, JustPaste.it, ControlC | Dépôt de configs, logs d'infostealers, notes de rançon, scripts d'installation. | Anonymat partiel, facilité de partage, indexation par les moteurs de recherche (parfois). |
| **Pastebins éphémères / Zero-knowledge** | PrivateBin, Rentry.co, Hastebin (clones) | Stockage temporaire de credentials, coordination d'équipes, liens de téléchargement à usage unique. | Auto-destruction, chiffrement côté client, pas d'inscription requise. |
| **SaaS légitimes détournés** | GitHub Gists, Discord (Webhooks/CDN), Notion, Trello | Hébergement de payloads (scripts PS1/Bash), C2 via Dead Drop Resolvers, exfiltration de données. | Réputation de domaine élevée (contourne les filtres web), infrastructure robuste et gratuite. |
| **File Hosts "Tolérants"** | Catbox.moe, Gofile.io, anonymfile.com | Hébergement de binaires malveillants, dumps de bases de données, outils d'attaque. | Politique de modération laxiste, pas d'inscription, liens directs téléchargeables. |
| **Stockage Cloud grand public** | Mega.nz, Google Drive, Dropbox, WeTransfer | Partage de gros volumes de données volées (fullz, bases de données) via des canaux Telegram. | Chiffrement de bout en bout (Mega), bande passante élevée, familiarité des utilisateurs. |
| **Stockage décentralisé** | IPFS, Freenet, ZeroNet | Hébergement de dumps massifs résistants aux demandes de suppression (DMCA/takedown). | Impossibilité technique de retrait centralisé, résilience absolue. |

🟡 **Point d'attention** : la frontière entre ces catégories est poreuse. Un attaquant peut utiliser un GitHub Gist pour héberger un script PowerShell, qui lui-même télécharge un binaire depuis Catbox.moe, et configure une exfiltration des données volées vers un webhook Discord.

* * *

## 2. Évolution des vecteurs d'abus (2015 → 2026)

### 2.1 Cinq âges de l'hébergement souterrain

| Âge | Période | Paradigme dominant | Vecteur principal | Illustration |
| --- | --- | --- | --- | --- |
| **1. L'ère du Paste classique** | 2015–2018 | Dépôt de texte brut, configs, petits scripts. | Pastebin.com, Hastebin. | Scripts d'installation de botnets collés sur Pastebin † |
| **2. Détournement des SaaS** | 2019–2021 | Utilisation d'infrastructures à haute réputation pour éviter les blocages. | GitHub Raw, Pastebin alternatives, webhooks Discord. | Campagnes utilisant des Gists GitHub pour héberger des loaders ✓ |
| **3. Montée du "Zero-Knowledge"** | 2022–2023 | Besoin de confidentialité accrue pour les échanges opérationnels. | Instances PrivateBin auto-hébergées ou publiques, Rentry. | Coordination d'attaques RaaS via des liens PrivateBin à destruction unique ✓ |
| **4. File Hosts tolérants et éphémères** | 2024–2025 | Hébergement de binaires et de dumps sans trace. | Gofile, Catbox, clones d'AnonFiles. | Distribution de kits d'exploitation via des liens à durée de vie courte ✓✓ |
| **5. Hybridation et API C2 (2026)** | 2026+ | Les pastebins ne servent plus seulement au stockage, mais au contrôle. | Dead Drop Resolvers (DDR) via API de paste, exfiltration via SaaS légitimes. | Malwares lisant leurs commandes dans des fichiers Notion ou des Gists GitHub 🔪 |

* * *

## 3. Anatomie technique des vecteurs d'abus

### 3.1 Le "Dead Drop Resolver" (DDR) via Pastebin
Technique classique mais toujours très efficace. Le malware ne contient pas l'adresse IP du C2. Il contient l'URL d'un paste (ex: `https://pastebin.com/raw/xyz`). 
- **Mécanisme** : Le malware interroge périodiquement cette URL. Le contenu du paste (une IP, un domaine, ou une commande JSON) est téléchargé et exécuté.
- **Avantage** : Si le paste est supprimé ou modifié, l'attaquant peut changer l'infrastructure C2 sans mettre à jour le malware sur les machines victimes.

### 3.2 L'exfiltration via Webhooks (Discord, Slack, Teams)
- **Mécanisme** : Le malware ou le script d'exfiltration envoie une requête HTTP POST contenant les données volées (cookies, clés, extraits de fichiers) directement à l'URL d'un webhook.
- **Avantage** : Les domaines `discord.com` ou `slack.com` sont rarement bloqués par les proxies d'entreprise, et le trafic HTTPS est chiffré, rendant l'inspection DLP complexe sans déchiffrement SSL ou analyse comportementale endpoint.

### 3.3 Le "Staging" éphémère
- **Mécanisme** : Un attaquant télécharge un payload sur un service comme `transfer.sh` ou `file.io` (qui supprime le fichier après 1 téléchargement ou 24h). L'URL est envoyée à la victime.
- **Avantage** : Réduit la fenêtre d'opportunité pour les analystes en sécurité de capturer et d'analyser le fichier malveillant.

### 3.4 L'abus des "Raw" URLs
- **Mécanisme** : Utilisation de `raw.githubusercontent.com` ou `cdn.discordapp.com` pour servir des scripts d'installation (PowerShell `IEX (New-Object Net.WebClient).DownloadString(...)`).
- **Avantage** : Ces domaines bénéficient d'une réputation de confiance élevée (whitelistés par défaut dans de nombreuses organisations).

* * *

## 4. Catalogue des services et indicateurs défensifs

### 4.1 Pastebins et gestionnaires de texte

| Service | Caractéristiques | Usage malveillant typique | Indicateurs de détection (Réseau/Proxy) |
| --- | --- | --- | --- |
| **Pastebin.com** | Le plus connu, modéré, mais contournable. | Notes de rançon, configs rapides, scripts obfusqués. | `pastebin.com/raw/`, `pastebin.com/raw.php?i=` |
| **Rentry.co** | Markdown, URL personnalisable, pas de compte requis. | Instructions de déchiffrement, coordonnées de contact, liens de téléchargement. | `rentry.co/`, `rentry.co/raw/` |
| **PrivateBin** | Open-source, chiffrement côté client, auto-destruction. | Échange de credentials, coordination d'équipes, stockage de C2. | Détection difficile (HTTPS). Surveiller les instances connues ou les patterns de trafic vers des domaines suspects hébergeant PrivateBin. |
| **JustPaste.it / ControlC** | Anciens, peu modérés, supportent les images. | Dumps de logs, captures d'écran de données volées. | `justpaste.it/`, `controlc.com/` |

### 4.2 File Hosts tolérants et éphémères

| Service | Caractéristiques | Usage malveillant typique | Indicateurs de détection (Réseau/Proxy) |
| --- | --- | --- | --- |
| **Catbox.moe** | Très tolérant, pas de compte, liens directs stables. | Hébergement de binaires malveillants, outils de hacking, samples pour analyse. | `files.catbox.moe/` |
| **Gofile.io** | Anonyme, pas de limite de taille stricte, auto-delete après inactivité. | Dumps de données, archives de malwares. | `gofile.io/d/`, `gofile.io/download/` |
| **Transfer.sh** | En ligne de commande, éphémère (14 jours ou 1 download). | Staging de payloads, exfiltration rapide de petits fichiers. | `transfer.sh/` |
| **File.io** | Éphémère (1 download uniquement). | Distribution de malware à cible unique, preuves d'exfiltration. | `file.io/` |
| **AnonFiles (et clones)** | Anonymat, mais les domaines changent souvent suite aux saisies. | Hébergement de gros fichiers illégaux ou malveillants. | Surveillance des nouveaux domaines via flux CTI (ex: `anonfiles.ws`, etc.). |

### 4.3 SaaS légitimes massivement détournés

| Service | Caractéristiques | Usage malveillant typique | Indicateurs de détection (Réseau/Proxy) |
| --- | --- | --- | --- |
| **GitHub (Gists / Raw)** | Hébergement de code, haute réputation. | Scripts PowerShell/Bash malveillants, configurations C2, DDR. | `raw.githubusercontent.com/`, `gist.githubusercontent.com/` |
| **Discord** | Messagerie, mais avec CDN et Webhooks publics. | C2 (via webhooks), exfiltration de données, hébergement de petits binaires via le CDN. | `discord.com/api/webhooks/`, `cdn.discordapp.com/attachments/` |
| **Mega.nz** | Chiffrement de bout en bout, liens partagés. | Vente ou partage de grosses fuites de données (databases, fullz) sur Telegram. | `mega.nz/file/`, `mega.nz/folder/` |
| **Notion / Trello** | Outils de productivité, pages publiques possibles. | Stockage de documentation d'attaque, C2 via API (lecture de pages publiques). | `notion.so/`, `api.notion.com/` (requêtes inhabituelles) |

🟡 **Lecture** : bloquer purement et simplement `github.com` ou `discord.com` est souvent impossible pour des raisons métier. La défense doit se baser sur le **contexte** (qui télécharge quoi, et vers où les données sortent) plutôt que sur le domaine seul.

* * *

## 5. Ingénierie de détection (SOC / CTI)

### 5.1 Télémétrie à collecter

| Source | Signaux / Artefacts clés |
| --- | --- |
| **Proxy / Pare-feu** | Requêtes HTTP/HTTPS vers des domaines de paste ou de file hosting. Analyse des User-Agents (ex: `curl`, `python-requests`, `powershell` au lieu d'un navigateur). |
| **DLP (Data Loss Prevention)** | Tentatives d'upload de fichiers contenant des motifs sensibles (PII, numéros de carte, clés API) vers des domaines non sanctionnés. |
| **Endpoint (EDR)** | Processus légitimes (`powershell.exe`, `certutil.exe`, `curl.exe`, `wget`) effectuant des téléchargements réseau vers des URLs de paste. |
| **DNS** | Requêtes vers des domaines de file hosting éphémères ou des instances PrivateBin non répertoriées. |
| **CTI (Threat Intel)** | Flux de données surveillant les pastebins pour détecter des mentions du nom de l'organisation, de ses employés ou de ses clients. |

### 5.2 Logique de détection (Règles Sigma)

**Détection de téléchargement de script via GitHub Raw :**
```yaml
title: Download of Script from GitHub Raw
id: d4e5f6a7-b8c9-0123-defg-234567890123
status: stable
level: medium
logsource:
    category: process_creation
    product: windows
detection:
    selection:
        ParentImage|endswith:
            - '\powershell.exe'
            - '\cmd.exe'
            - '\wscript.exe'
        CommandLine|contains:
            - 'raw.githubusercontent.com'
            - 'gist.githubusercontent.com'
            - 'wget '
            - 'curl '
            - 'DownloadString'
            - 'DownloadFile'
    condition: selection
tags:
    - attack.command_and_control
    - attack.t1105
```

**Détection d'exfiltration via Webhook Discord :**
```yaml
title: Potential Data Exfiltration via Discord Webhook
id: e5f6a7b8-c9d0-1234-efgh-345678901234
status: experimental
level: high
logsource:
    category: network_connection
    product: windows # ou proxy logs
detection:
    selection:
        DestinationHostname|contains: 'discord.com'
        DestinationPort: 443
        # Idéalement, corréler avec un processus suspect ou un volume de données sortant élevé
    condition: selection
tags:
    - attack.exfiltration
    - attack.t1567
```

* * *

## 6. Méthodologie d'investigation

### 6.1 Phases

1. **Détection** : Alerte DLP, EDR ou CTI signalant une interaction avec un service de paste/file hosting.
2. **Préservation** : 
   - **Urgence** : Si le lien est éphémère (ex: PrivateBin à lecture unique, file.io), le récupérer **immédiatement**.
   - **Méthode** : Utiliser `curl` ou `wget` depuis une machine isolée (sandbox) pour capturer le contenu brut. Calculer le hachage (SHA-256) du fichier ou du texte récupéré.
   - **Preuve** : Faire une capture d'écran de la page, mais ne pas s'y fier comme preuve unique (le contenu peut être modifié dynamiquement via JS).
3. **Analyse du contenu** :
   - Si c'est un script : analyse statique (désobfuscation) et dynamique (sandbox).
   - Si c'est un binaire : analyse malware standard.
   - Si c'est du texte (log, config) : recherche d'indicateurs de compromission (IoC) internes (noms de serveurs, comptes utilisateurs).
4. **Enrichissement CTI** : Vérifier si l'URL ou le hachage du fichier est connu dans des bases comme VirusTotal, URLhaus, ou PhishTank.
5. **Réponse** : Bloquer le domaine spécifique (si possible sans impact métier), révoquer les credentials potentiellement exposés, isoler les machines ayant téléchargé le contenu.

### 6.2 Questions directrices

- Le service utilisé est-il éphémère ? (Si oui, la préservation est la priorité absolue).
- Le téléchargement a-t-il été initié par un utilisateur (clic dans un email) ou par un processus automatisé (script, malware) ?
- Le contenu hébergé contient-il des informations sensibles de notre organisation ?
- L'URL a-t-elle été partagée publiquement (indexée par Google) ou partagée via un canal privé (Telegram, email) ?

* * *

## 7. Défense : architecture et maturité

### 7.1 Principes d'architecture

- **Contrôle d'accès au Web (WAF/Proxy)** : Mettre en place des politiques de filtrage granulaires. Au lieu de bloquer `github.com`, bloquer ou alerter sur `raw.githubusercontent.com` pour les postes non-développeurs.
- **DLP (Data Loss Prevention)** : Configurer des règles pour empêcher l'upload de données sensibles vers des domaines non sanctionnés (SaaS non approuvés).
- **Gestion des SaaS (CASB)** : Maintenir un registre des applications SaaS autorisées. Surveiller l'usage des webhooks dans les plateformes de collaboration (Discord, Slack, Teams).
- **Surveillance CTI proactive** : Utiliser des outils de scraping de pastebins pour rechercher préventivement les noms de domaine, adresses email ou noms de projets de l'organisation.

### 7.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Blocage des catégories "Hébergement de fichiers anonymes" et "Pastebins" pour les utilisateurs standards via le proxy d'entreprise.
- Sensibilisation des utilisateurs aux risques des liens de téléchargement externes.

**Niveau 2 : Détection structurée**
- Mise en place de règles EDR/Sigma pour détecter les téléchargements de scripts via `curl`, `wget` ou PowerShell depuis des sources non fiables.
- Surveillance des webhooks sortants vers des services de messagerie externes.
- Mise en place d'un flux CTI surveillant les pastebins publics pour des mentions de l'organisation.

**Niveau 3 : Capacité proactive et résiliente**
- Déploiement de solutions CASB/DLP avancées capables d'inspecter le contenu chiffré (via déchiffrement SSL ou agents endpoint) pour détecter l'exfiltration vers des SaaS légitimes.
- Automatisation de la réponse : si un script est téléchargé depuis un paste inconnu, l'exécution est bloquée et l'endpoint est mis en quarantaine.
- Chasse aux menaces (Threat Hunting) régulière sur les logs proxy pour identifier l'utilisation de nouveaux services de file hosting éphémères.

### 7.3 Test express en huit questions

1. Votre proxy d'entreprise bloque-t-il ou alerte-t-il sur l'accès aux catégories "Pastebin" et "File Hosting anonyme" ?
2. Avez-vous des règles pour détecter les téléchargements de scripts (`powershell`, `curl`, `wget`) depuis des domaines comme `raw.githubusercontent.com` ou `cdn.discordapp.com` ?
3. Votre solution DLP est-elle configurée pour alerter en cas d'upload de données sensibles vers des services de stockage non approuvés ?
4. Surveillez-vous l'utilisation des webhooks sortants vers des plateformes comme Discord ou Slack ?
5. Avez-vous un processus documenté pour capturer et analyser rapidement un lien de paste éphémère (ex: PrivateBin) avant qu'il ne disparaisse ?
6. Effectuez-vous une veille CTI proactive pour détecter si des données de votre organisation sont publiées sur des pastebins publics ?
7. Les développeurs et administrateurs ont-ils des règles d'accès web différenciées (plus permissives mais surveillées) par rapport aux utilisateurs standards ?
8. Votre politique de sécurité interdit-elle l'installation ou l'utilisation de services de transfert de fichiers personnels (WeTransfer, Dropbox personnel) pour des données professionnelles ?

* * *

## 8. Annexes opérationnelles

### 8.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Dead Drop Resolver (DDR)** | Technique où un malware utilise un emplacement de stockage tiers (comme un paste ou un profil social) pour récupérer des instructions ou des adresses C2, rendant le malware plus résilient. |
| **Ephemeral Hosting** | Service d'hébergement qui supprime automatiquement les fichiers après un certain temps ou après un nombre limité de téléchargements. |
| **Living off the Land (LotL)** | Utilisation d'outils, de services ou d'infrastructures légitimes et de confiance pour mener des activités malveillantes, afin d'éviter la détection. |
| **Raw URL** | URL pointant directement vers le contenu brut d'un fichier (sans l'interface web HTML), souvent utilisée pour l'exécution directe de scripts. |
| **Zero-Knowledge Pastebin** | Service de paste où le chiffrement et le déchiffrement se font côté client. Le serveur ne peut pas lire le contenu, rendant la modération et l'inspection par les défenseurs impossibles. |

### 8.2 Points à vérifier avant diffusion externe

01. **Manipulation des échantillons** : Ne jamais télécharger ou exécuter du contenu provenant de ces services sur une machine de production ou d'analyse non isolée. Utiliser une sandbox dédiée.
02. **Faux positifs** : Le blocage ou la surveillance de services comme GitHub ou Discord doit être finement ajusté pour ne pas entraver les opérations commerciales légitimes.
03. **Marquage TLP** : Ce document est TLP:CLEAR. Les URL spécifiques, les hashs de fichiers ou les noms d'organisation découverts lors d'investigations réelles doivent être traités en TLP:AMBER ou TLP:RED.
04. **Légalité du scraping** : La collecte automatisée de données sur des pastebins publics à des fins de veille CTI doit respecter les conditions d'utilisation des services et les réglementations locales (ex: RGPD pour les données personnelles).

### 8.3 Outils de veille et d'investigation (Open Source)

- **URLhaus** : Base de données de malwares distribués via des URLs (incluant de nombreux pastes et file hosts).
- **PasteMonitor / Pastego** : Outils open-source pour surveiller les pastebins à la recherche de mots-clés spécifiques.
- **CyberChef** : Pour le décodage et la désobfuscation rapide des scripts récupérés sur les pastes.
- **Any.Run / Hybrid Analysis** : Sandboxes en ligne pour l'analyse dynamique sécurisée des fichiers téléchargés depuis ces services.

---

*Ce dossier est une carte de référence opérationnelle : datée, pratique et explicite sur les limites du blocage par domaine. L'objectif est de fournir aux équipes de sécurité (SOC, CTI, Réseau) une compréhension claire de la façon dont l'infrastructure légitime est détournée, afin de mieux détecter les comportements anormaux plutôt que de simplement chasser les noms de domaine.*
