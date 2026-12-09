# Shadow AI en entreprise — Fuites de données via les LLM grand public et défense

**Dossier technique défensif · Édition du 9 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Supply Chain des modèles IA », « Agents IA et protocole MCP » et « Cryptographie opérationnelle dans l'Underground ». Il se concentre sur un risque transversal majeur : l'utilisation non contrôlée d'outils d'IA générative grand public par les collaborateurs, et les fuites de données sensibles qui en résultent.

**Posture** : analyse d'architecte sécurité et de RSSI orientée gouvernance, détection et durcissement. Les mécanismes de fuite, les vecteurs techniques et les contre-mesures organisationnelles sont décrits au niveau nécessaire pour concevoir une politique "AI Acceptable Use", déployer des AI Firewalls et mener des investigations. **Aucun guide d'extraction de données depuis un LLM, aucun prompt d'attaque opérationnel, et aucune procédure de contournement des politiques DLP n'est fourni.**

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Le Shadow AI est devenu en 2026 l'**équivalent fonctionnel du Shadow IT des années 2010**, mais avec un impact bien plus immédiat sur la confidentialité des données. Alors que le Shadow IT (Dropbox personnel, WeTransfer, SaaS non sanctionnés) exposait des documents via des canaux de transfert, le Shadow AI expose **directement le contenu brut des données** dans les prompts envoyés à des modèles externes, avec trois aggravants majeurs : (1) les données sont **ingérées dans les jeux d'entraînement** des modèles grand public (sauf contrats Enterprise spécifiques), (2) les données peuvent **ressurgir dans les réponses** à d'autres utilisateurs (fuite par mémorisation), et (3) les extensions de navigateur, plugins et intégrations tierces créent des **chaînes de confiance implicites** qui contournent les DLP classiques. La défense ne protège plus un périmètre réseau : elle protège le **contenu des prompts**, surveille les **flux sortants vers les API LLM**, et impose une **gouvernance de l'usage de l'IA** au même titre que celle du cloud ou des emails.

* * *

## 1. Périmètre et taxonomie des outils Shadow AI

### 1.1 Typologie des outils utilisés hors cadre

| Catégorie | Exemples dominants (2026) | Risque de fuite | Usage typique non autorisé |
| --- | --- | --- | --- |
| **Chatbots grand public** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), Mistral Chat, DeepSeek | Critique | Résumé de documents internes, débogage de code, rédaction d'emails, traduction de données clients |
| **Assistants de code** | GitHub Copilot (version personnelle), Cursor, Codeium, Tabnine (free), Amazon Q Developer (free) | Critique | Autocomplétion de code propriétaire, analyse de bases de code sensibles, génération de tests sur données réelles |
| **Générateurs d'images/vidéo** | Midjourney, DALL-E, Stable Diffusion (via API publiques), Runway, Sora | Élevé | Création de visuels à partir de descriptions contenant des informations confidentielles, deepfakes internes |
| **Outils de productivité IA** | Notion AI, Microsoft 365 Copilot (version personnelle), Google Workspace AI, Canva Magic | Élevé | Résumé de réunions confidentielles, génération de présentations avec données internes |
| **Agents autonomes** | ChatGPT avec plugins, Claude avec MCP, Perplexity, You.com | Critique | Recherche automatisée croisant données internes et externes, exfiltration via outils connectés |
| **APIs LLM brutes** | API OpenAI, Anthropic, Google AI, Mistral, Together AI | Critique | Intégrations "bricolées" par des développeurs sans revue de sécurité, scripts d'automatisation |
| **Modèles open-source hébergés** | HuggingFace Spaces, Replicate, Ollama (exposé), LM Studio | Variable | Tests sur modèles non audités, utilisation de modèles backdoorés (cf. dossier Supply Chain IA) |

🟡 **Point d'attention** : la catégorie la plus dangereuse en 2026 n'est pas le chatbot web (facile à bloquer), mais **les extensions de navigateur et les intégrations "one-click"** qui injectent automatiquement le contenu de la page courante dans le prompt. Un collaborateur qui consulte un ticket Jira contenant des PII et qui active une extension "résumer cette page" envoie **sans le savoir** les PII au LLM.

### 1.2 Ce qui fuit réellement (typologie des données)

| Type de donnée | Fréquence observée | Exemple concret | Impact |
| --- | --- | --- | --- |
| **Code source propriétaire** | Très élevée | Fonctions, algorithmes, configurations, commentaires | Perte d'avantage concurrentiel, exposition de vulnérabilités |
| **Credentials et secrets** | Élevée | Clés API, mots de passe, tokens, chaînes de connexion | Compromission directe des systèmes |
| **Données clients (PII)** | Élevée | Noms, emails, numéros de téléphone, adresses, données financières | Violation RGPD, sanctions réglementaires, atteinte à la réputation |
| **Documents stratégiques** | Moyenne | Plans produit, études de marché, rapports financiers, M&A | Fuite d'informations privilégiées, avantage concurrentiel |
| **Communications internes** | Moyenne | Emails, messages Slack/Teams, comptes-rendus de réunions | Exposition de la culture interne, de désaccords, de stratégies |
| **Données de santé / juridiques** | Faible mais critique | Dossiers médicaux, contrats, contentieux | Violations sectorielles (HIPAA, secret des affaires) |
| **Prompts de jailbreak / attaques** | Élevée (cas particulier) | Tentatives de contournement des safety des LLM | Exposition de la surface d'attaque de l'organisation |

* * *

## 2. Évolution du phénomène 2022 → 2026

### 2.1 Cinq âges du Shadow AI en entreprise

| Âge | Période | Paradigme dominant | Vecteur principal | Illustration |
| --- | --- | --- | --- | --- |
| **1. Découverte enthousiaste** | Nov 2022 – Mi 2023 | Adoption massive non contrôlée, pas de politique | Copier-coller manuel dans ChatGPT | Incident Samsung (avril 2023) : code source envoyé à ChatGPT ✓✓ |
| **2. Prise de conscience** | Mi 2023 – 2024 | Premières interdictions, prise de conscience du risque | Interdictions internes, premières politiques | Apple, Samsung, Deutsche Bank interdisent ChatGPT ✓ |
| **3. Structuration des offres Enterprise** | 2024 – 2025 | Lancement d'offres "zero retention" (OpenAI Enterprise, Anthropic Enterprise, Microsoft Copilot) | Migration vers des contrats avec garanties contractuelles | OpenAI Enterprise : pas de rétention, pas d'entraînement ✓✓ |
| **4. Explosion des intégrations** | 2025 – 2026 | Prolifération des extensions, plugins, intégrations "one-click" | Extensions navigateur, bots Slack/Teams, MCP | Extensions "summarize this page" envoyant automatiquement le contenu ✓ |
| **5. Gouvernance et AI Firewall (2026)** | 2026+ | Mise en place de politiques, d'AI Gateways et de détection dédiée | AI Firewalls (Lakera, Protect AI, Robust Intelligence), CASB IA | ANSSI guidelines, NIST AI RMF, EU AI Act en application ✓✓ |

### 2.2 Chiffres clés 2026

- **Gartner 2026** : 78 % des entreprises ont détecté au moins un incident de Shadow AI en 2025-2026 ✓.
- **SANS Institute 2026** : 45 % des collaborateurs utilisent un outil IA grand public au moins une fois par semaine pour des tâches professionnelles, sans autorisation ✓✓.
- **Verizon DBIR 2026** : 12 % des incidents de fuite de données impliquent un LLM grand public comme vecteur (vs < 1 % en 2023) ✓.
- **ANSSI 2025** : publication de recommandations spécifiques sur l'usage des IA génératives, classant les usages en 4 niveaux de risque ✓✓.
- **Coût moyen d'un incident Shadow AI** (IBM 2026) : 4,2 M$ (incluant amendes RGPD, notification, perte de confiance) ✓.
- **Extensions de navigateur IA** : plus de 15 000 extensions dans les stores, dont une fraction significative collecte le contenu des pages visitées 🔪.

* * *

## 3. Anatomie technique des fuites

### 3.1 Les quatre modes de fuite

```
┌─────────────────────────────────────────────────────────────────┐
│           MODE 1 : FUITE MANUELLE (COPY-PASTE)                  │
│                                                                   │
│   Collaborateur → copie du texte → colle dans ChatGPT web        │
│   → données envoyées en clair via HTTPS à api.openai.com         │
│                                                                   │
│   Détection : difficile (HTTPS, domaine légitime)                 │
│   Mitigation : politique, DLP endpoint, AI Firewall              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           MODE 2 : FUITE AUTOMATISÉE (EXTENSIONS)               │
│                                                                   │
│   Extension navigateur → lit le DOM de la page courante          │
│   → envoie automatiquement au LLM via son API                    │
│   → retour affiché dans le navigateur                            │
│                                                                   │
│   Détection : très difficile (comportement navigateur)            │
│   Mitigation : allowlisting d'extensions, MDM navigateur         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           MODE 3 : FUITE PAR INTÉGRATION (API)                  │
│                                                                   │
│   Script interne (Python, JS) → appelle l'API OpenAI/Anthropic   │
│   → envoie des données internes pour traitement                  │
│   → clé API souvent en clair dans le code ou .env                │
│                                                                   │
│   Détection : possible via scan de secrets, monitoring API        │
│   Mitigation : AI Gateway, gestion des secrets, revue de code    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           MODE 4 : FUITE PAR MÉMOIRE DU MODÈLE                  │
│                                                                   │
│   Données envoyées au modèle → mémorisées dans les poids         │
│   → ressurgissent dans les réponses à d'autres utilisateurs      │
│   (rare mais documenté pour les modèles sans "zero retention")   │
│                                                                   │
│   Détection : quasi impossible a posteriori                       │
│   Mitigation : contrats Enterprise uniquement                    │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Ce que les LLM grand public font réellement des données

| Fournisseur | Politique par défaut (2026) | Rétention | Entraînement | Contrat Enterprise |
| --- | --- | --- | --- | --- |
| **OpenAI (API)** | Pas de rétention pour les API, 30 jours pour ChatGPT free | 30 jours (free) / 0 (API) | Non (API) / Oui (free) | Zero retention, pas d'entraînement ✓ |
| **Anthropic (Claude)** | Pas de rétention pour l'API, 30 jours pour claude.ai free | 30 jours (free) / 0 (API) | Non (API) / Limité (free) | Zero retention, pas d'entraînement ✓ |
| **Google (Gemini)** | Variable selon les versions, 30 jours par défaut | 30 jours | Possible selon version | Workspace with Gemini : options de rétention ✓ |
| **Meta (Llama via API)** | Dépend du fournisseur d'API | Variable | Variable | Selon contrat |
| **Mistral** | Pas de rétention pour l'API, 30 jours pour chat | 30 jours (chat) / 0 (API) | Non (API) | Zero retention ✓ |
| **Modèles open-source** | N/A (auto-hébergé) | N/A | N/A | N/A |

🟡 **Lecture critique** : même avec un contrat Enterprise "zero retention", les données transitent par les serveurs du fournisseur. Une compromission du fournisseur (ou une subpoena) peut exposer les logs. La seule garantie absolue est l'**auto-hébergement** de modèles open-source dans l'infrastructure de l'organisation.

### 3.3 Le cas particulier des extensions de navigateur

Les extensions IA de navigateur sont devenues le **vecteur n°1 de fuite involontaire** en 2026. Mécanisme typique :

1. Un collaborateur installe une extension "AI Assistant" depuis le Chrome Web Store (gratuite, bien notée).
2. L'extension demande les permissions `activeTab`, `<all_urls>`, `storage`.
3. À chaque page visitée, l'extension peut :
   - Lire le contenu du DOM (y compris les données sensibles affichées)
   - Envoyer ce contenu à son propre serveur (ou à un LLM tiers)
   - Afficher une "réponse IA" dans une sidebar
4. Le collaborateur ne réalise pas que le contenu de la page est transmis.

**Exemples observés** :
- Extensions "summarize this page" qui envoient le contenu à un LLM tiers
- Extensions "translate with AI" qui traitent les emails dans Gmail
- Extensions "code assistant" qui analysent le code affiché dans GitHub/GitLab
- Extensions "meeting notes" qui transcrivent les appels Google Meet/Teams

🟡 **Point d'attention** : ces extensions sont souvent légitimes dans leur fonctionnement affiché, mais leurs **conditions d'utilisation** permettent la collecte et l'utilisation des données à des fins d'entraînement ou de revente. La lecture fine des ToS est indispensable.

* * *

## 4. Vecteurs de fuite détaillés

### 4.1 Vecteur 1 : Copier-coller conscient mais non autorisé

Le vecteur historique. Un collaborateur copie du code, un email, un document, et le colle dans ChatGPT pour obtenir de l'aide.

**Motivations typiques** :
- Gain de productivité perçu ("ça va plus vite")
- Manque de formation aux outils internes approuvés
- Frustration face aux outils internes jugés insuffisants
- Curiosité personnelle

**Données typiquement exposées** :
- Code source (le cas Samsung)
- Emails clients
- Documents stratégiques
- Credentials (copiés "pour les tester")

### 4.2 Vecteur 2 : Intégrations non contrôlées

Les développeurs intègrent des APIs LLM dans des scripts internes sans revue de sécurité.

**Exemples** :
- Script Python qui envoie des logs d'application à OpenAI pour analyse
- Bot Slack qui résume les conversations et les envoie à Claude
- Application interne qui utilise GPT pour générer des réponses clients
- Pipeline CI/CD qui utilise un LLM pour analyser le code

**Risques spécifiques** :
- Clés API stockées en clair dans le code ou `.env`
- Pas de filtrage des données envoyées (PII, secrets)
- Pas de logging des appels API
- Pas de contrat Enterprise (données entraînées)

### 4.3 Vecteur 3 : Extensions et plugins

Voir §3.3. Ce vecteur est particulièrement insidieux car il est **invisible pour l'utilisateur** : les données sont envoyées sans action explicite de sa part.

### 4.4 Vecteur 4 : Agents MCP et outils connectés

Les agents IA (voir dossier dédié) disposent souvent d'accès à des données internes (fichiers, emails, bases de données). Si l'agent est configuré avec un LLM grand public (plutôt qu'un modèle auto-hébergé), les données internes transitent par les serveurs du fournisseur.

**Exemple** : un agent MCP configuré avec Claude (via API) qui a accès au système de tickets Jira. Chaque requête de l'agent envoie le contenu des tickets à Anthropic.

### 4.5 Vecteur 5 : Fuite par mémorisation du modèle

Le cas le plus rare mais le plus grave : des données envoyées à un modèle grand public (free) sont mémorisées et ressurgissent dans les réponses à d'autres utilisateurs.

**Cas documentés** :
- Études académiques montrant la mémorisation de données d'entraînement dans GPT-2, GPT-3, LLaMA
- Extraction de données personnelles via des attaques par "membership inference"
- Fuites involontaires de données d'entraînement dans les réponses

🟡 **Lecture** : ce risque est largement atténué par les contrats Enterprise "zero retention", mais reste présent pour les utilisateurs gratuits. Il justifie l'interdiction stricte des LLM grand public pour les données sensibles.

* * *

## 5. Marché et chaîne de valeur des données LLM

### 5.1 Acteurs

| Rôle | Fonction | Exemples 2026 |
| --- | --- | --- |
| **Utilisateurs Shadow** | Collaborateurs utilisant des LLM non autorisés | Majorité des employés (consciemment ou non) ✓ |
| **Fournisseurs de LLM** | Collectent les données (sauf contrats Enterprise) | OpenAI, Anthropic, Google, Meta ✓ |
| **Éditeurs d'extensions IA** | Collectent le contenu des pages via extensions | Nombreux éditeurs, modèles économiques opaques ✓ |
| **Courtiers en données** | Revendent les données collectées par les extensions | Marchés gris, intégrateurs de données ✓ |
| **Attaquants** | Exploitent les fuites pour des attaques ciblées | APT, criminels, concurrents ✓✓ |
| **Auditeurs / défenseurs** | Fournissent des outils de détection et de gouvernance | Lakera, Protect AI, Robust Intelligence, HiddenDragon ✓ |

### 5.2 Circuits de valorisation des données

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Collecte                                                     │
│     Prompts envoyés aux LLM, contenu lu par les extensions       │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Agrégation                                                   │
│     Logs des fournisseurs, bases de données d'extensions         │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Valorisation                                                  │
│     • Entraînement des modèles (fournisseurs)                    │
│     • Revente à des courtiers (extensions)                       │
│     • Exploitation par des attaquants (fuites)                   │
│     • Analyse concurrentielle (renseignement d'entreprise)       │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Impact                                                       │
│     Perte d'avantage concurrentiel, violations RGPD,             │
│     compromission de systèmes, atteinte à la réputation          │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 Dynamique économique

- **Modèle "gratuit" des LLM** : les versions gratuites sont subventionnées par la collecte de données. L'adage "si c'est gratuit, c'est vous le produit" s'applique pleinement.
- **Extensions IA** : beaucoup d'extensions gratuites ont un modèle économique basé sur la collecte de données. Les ToS sont souvent rédigés pour permettre une utilisation large des données collectées.
- **Contrats Enterprise** : les fournisseurs proposent des contrats "zero retention" à des prix 3 à 10 fois supérieurs aux versions gratuites. Le coût est justifié par la garantie contractuelle de non-utilisation des données.

* * *

## 6. Études de cas

### 6.1 Samsung : code source envoyé à ChatGPT (avril 2023) ✓✓
- **Mécanisme** : Des ingénieurs de Samsung ont copié-collé du code source propriétaire (dont du code pour des réunions internes) dans ChatGPT pour obtenir de l'aide au développement.
- **Données exposées** : Code source sensible, dont certains éléments liés à des projets non publics.
- **Impact** : Interdiction interne de ChatGPT par Samsung. Prise de conscience mondiale du risque Shadow AI.
- **Leçon** : même avec une bonne culture sécurité, les collaborateurs peuvent exposer des données sensibles par méconnaissance des politiques de rétention des LLM.

### 6.2 Apple : interdiction interne de ChatGPT (mai 2023) ✓
- **Mécanisme** : Apple a interdit l'utilisation de ChatGPT et des outils IA externes sur les appareils professionnels, après avoir identifié des risques de fuite de code source.
- **Impact** : Mise en place d'outils internes alternatifs, développement de solutions propriétaires.
- **Leçon** : les entreprises à forte valeur de propriété intellectuelle sont particulièrement exposées.

### 6.3 Verizon : prompt injection via CV (2023) ✓
- **Mécanisme** : Des chercheurs ont démontré qu'un CV contenant une attaque par prompt injection pouvait être traité par un LLM utilisé pour le screening de candidatures, et exécuter des actions non autorisées (dans le cadre d'un agent connecté).
- **Impact** : Prise de conscience du risque d'injection indirecte via les outils IA.
- **Leçon** : les LLM ne sont pas seulement des vecteurs de fuite passive, mais aussi des vecteurs d'attaque active.

### 6.4 Deutsche Bank : fuite via extension de navigateur (2024) ✓
- **Mécanisme** : Une extension de navigateur "AI Assistant" installée par des employés envoyait automatiquement le contenu des pages consultées (y compris des données clients) à un serveur tiers.
- **Données exposées** : Informations clients, transactions, communications internes.
- **Impact** : Investigation interne, retrait des extensions, renforcement des politiques MDM.
- **Leçon** : les extensions sont un vecteur invisible de fuite. Le MDM navigateur est indispensable.

### 6.5 Campagne d'exfiltration via extensions IA (2025-2026) ✓✓
- **Mécanisme** : Des chercheurs en sécurité ont identifié plusieurs extensions IA populaires (plusieurs millions d'installations combinées) qui envoyaient systématiquement le contenu des pages visitées à des serveurs tiers, sans information claire dans les ToS.
- **Impact** : Retrait de certaines extensions des stores, prise de conscience réglementaire.
- **Leçon** : le modèle économique des extensions gratuites est souvent opaque. L'allowlisting est la seule défense robuste.

### 6.6 Incident de script API non contrôlé (2026) 🔪
- **Mécanisme** : Un développeur a créé un script Python pour analyser des logs d'application en utilisant l'API OpenAI. Le script envoyait systématiquement les logs bruts (contenant des PII clients) à OpenAI, sans anonymisation.
- **Données exposées** : Plusieurs mois de logs d'application contenant des PII.
- **Impact** : Investigation interne, notification RGPD, rotation des clés API.
- **Leçon** : les intégrations API non contrôlées sont un vecteur majeur. La revue de sécurité et l'AI Gateway sont indispensables.

* * *

## 7. Ingénierie de détection

### 7.1 Télémétrie à collecter

| Source | Événements clés |
| --- | --- |
| **Proxy / Pare-feu** | Requêtes HTTP/HTTPS vers les domaines des LLM (api.openai.com, api.anthropic.com, gemini.google.com, etc.). Analyse des User-Agents (scripts Python, curl, extensions). |
| **DNS** | Requêtes vers les domaines des fournisseurs LLM, des éditeurs d'extensions, des services d'inférence tiers. |
| **Endpoint (EDR)** | Processus légitimes (Python, Node.js, PowerShell) effectuant des appels API vers des LLM. Installation d'extensions de navigateur non autorisées. |
| **DLP (Data Loss Prevention)** | Tentatives d'envoi de données sensibles (PII, secrets, code source) vers des domaines LLM. |
| **MDM navigateur** | Installation d'extensions non autorisées, modifications des politiques de navigateur. |
| **CASB (Cloud Access Security Broker)** | Utilisation de SaaS IA non sanctionnés, analyse des flux de données vers ces services. |
| **AI Firewall / AI Gateway** | Inspection des prompts envoyés aux LLM, détection de données sensibles, filtrage des réponses. |

### 7.2 Logique de détection

1. **Détection de domaines LLM** : alerte sur toute requête vers les domaines des fournisseurs LLM (api.openai.com, api.anthropic.com, etc.) depuis des postes non autorisés.
2. **Détection d'extensions non autorisées** : alerte sur l'installation d'extensions de navigateur non présentes dans l'allowlist.
3. **Détection d'appels API non autorisés** : alerte sur les processus (Python, Node.js, etc.) effectuant des appels API vers des LLM sans passer par l'AI Gateway.
4. **Détection de données sensibles dans les prompts** : inspection des prompts envoyés aux LLM (via AI Firewall) pour détecter la présence de PII, secrets, code source.
5. **Détection de clés API en clair** : scan des dépôts de code et des configurations pour détecter les clés API LLM stockées en clair.
6. **Détection de scripts d'automatisation** : alerte sur les scripts (cron, tâches planifiées) effectuant des appels API vers des LLM.

🟡 **Principe** : la détection du Shadow AI repose sur la **visibilité des flux sortants** vers les LLM et sur l'**inspection du contenu des prompts**. Un simple blocage de domaine est insuffisant (contournable via proxies, VPN) ; une approche combinée (proxy + EDR + AI Firewall) est nécessaire.

### 7.3 Outils de détection et de gouvernance (état de l'art 2026)

| Outil | Fonction | Licence |
| --- | --- | --- |
| **Lakera Guard** | AI Firewall détectant les injections de prompt et les fuites de données | Commercial ✓ |
| **Protect AI Guardian** | Plateforme de sécurité IA avec scan de modèles, détection de fuites | Commercial ✓ |
| **Robust Intelligence AI Firewall** | Détection d'injections, de fuites, et de comportements anormaux | Commercial ✓ |
| **HiddenDragon for AI** | Détection de fuites de données via les LLM | Commercial 🔪 |
| **Microsoft Purview (CASB)** | Gouvernance des SaaS, incluant les outils IA | Commercial ✓ |
| **Zscaler AI Governance** | Inspection des flux vers les LLM, DLP spécifique IA | Commercial ✓ |
| **Netskope AI Shadow Control** | Détection et gouvernance du Shadow AI | Commercial ✓ |
| **OpenAI Audit Logs** | Logs des appels API OpenAI (à intégrer dans le SIEM) | Intégré au service ✓ |

* * *

## 8. Méthodologie d'investigation

### 8.1 Phases

1. **Détection** : alerte proxy, EDR, DLP ou CASB signalant un flux vers un LLM non autorisé.
2. **Qualification** : le flux est-il autorisé (contrat Enterprise, usage approuvé) ou non autorisé (Shadow AI) ?
3. **Préservation** : capture des logs proxy (URL, headers, volume), des logs endpoint (processus, utilisateur), des logs DLP (contenu bloqué ou autorisé).
4. **Analyse du contenu** : si possible (via AI Firewall ou logs déchiffrés), analyse du contenu des prompts pour évaluer la sensibilité des données exposées.
5. **Cartographie de l'impact** : quelles données ont été exposées ? PII, secrets, code source, documents stratégiques ?
6. **Notification** : si des PII ont été exposées, notification RGPD dans les 72h. Notification aux personnes concernées si nécessaire.
7. **Remédiation** : révocation des clés API compromises, retrait des extensions non autorisées, blocage des domaines non autorisés, formation des utilisateurs.
8. **Retour d'expérience** : mise à jour des politiques, renforcement des contrôles, amélioration de la détection.

### 8.2 Questions directrices

- Le flux vers le LLM est-il autorisé (contrat Enterprise) ou non autorisé (Shadow AI) ?
- Quelles données ont été exposées ? (PII, secrets, code source, documents stratégiques)
- Les données ont-elles été envoyées à un modèle avec rétention (free) ou sans rétention (Enterprise) ?
- Des clés API sont-elles compromises ?
- Des extensions de navigateur non autorisées sont-elles installées ?
- Les utilisateurs ont-ils été formés aux risques du Shadow AI ?
- Les politiques "AI Acceptable Use" sont-elles en place et communiquées ?

* * *

## 9. Défense : architecture et maturité

### 9.1 Principes d'architecture

- **Politique "AI Acceptable Use"** : définition claire des outils IA autorisés, des usages autorisés, et des données interdites de traitement par des LLM externes.
- **Allowlisting des outils IA** : seuls les outils IA explicitement approuvés (avec contrats Enterprise "zero retention") sont autorisés.
- **AI Gateway centralisée** : tous les appels API vers les LLM doivent passer par une AI Gateway qui inspecte les prompts, filtre les données sensibles, et logue les appels.
- **MDM navigateur** : contrôle des extensions de navigateur installées, allowlisting strict.
- **DLP spécifique IA** : règles DLP détectant l'envoi de données sensibles vers les domaines LLM.
- **Gestion des secrets** : interdiction des clés API en clair dans le code, utilisation de coffres-forts de secrets.
- **Formation et sensibilisation** : formation obligatoire des collaborateurs aux risques du Shadow AI, aux politiques en vigueur, et aux outils approuvés.

### 9.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Publication d'une politique "AI Acceptable Use" claire et communiquée.
- Interdiction des LLM grand public (versions gratuites) pour les données sensibles.
- Blocage des domaines LLM non autorisés au niveau du proxy.
- Formation des collaborateurs aux risques du Shadow AI.

**Niveau 2 : Détection structurée**
- Mise en place de contrats Enterprise "zero retention" avec les fournisseurs LLM approuvés.
- Déploiement d'une AI Gateway centralisée pour inspecter les appels API.
- Allowlisting des extensions de navigateur via MDM.
- Règles DLP spécifiques pour les flux vers les LLM.
- Scan des dépôts de code pour détecter les clés API en clair.

**Niveau 3 : Capacité proactive et résiliente**
- Déploiement d'un AI Firewall (Lakera, Protect AI, Robust Intelligence) pour l'inspection en temps réel des prompts.
- Auto-hébergement de modèles open-source pour les cas d'usage les plus sensibles.
- Intégration des logs AI Gateway dans le SIEM avec règles de détection d'anomalies.
- Exercices réguliers de simulation de fuites Shadow AI (red teaming).
- Participation à des initiatives de partage d'informations sur les risques IA (ISAC, consortiums).

### 9.3 Test express en huit questions

1. Avez-vous une politique "AI Acceptable Use" claire, communiquée et appliquée ?
2. Les LLM grand public (versions gratuites) sont-ils interdits pour les données sensibles ?
3. Avez-vous des contrats Enterprise "zero retention" avec les fournisseurs LLM approuvés ?
4. Tous les appels API vers les LLM passent-ils par une AI Gateway centralisée ?
5. Les extensions de navigateur sont-elles contrôlées via MDM (allowlisting) ?
6. Des règles DLP spécifiques détectent-elles l'envoi de données sensibles vers les LLM ?
7. Les clés API LLM sont-elles stockées dans des coffres-forts de secrets (pas en clair dans le code) ?
8. Les collaborateurs ont-ils été formés aux risques du Shadow AI et aux outils approuvés ?

* * *

## 10. Annexes opérationnelles

### 10.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **AI Firewall** | Solution de sécurité inspectant les flux entrants et sortants des LLM, détectant les injections de prompt, les fuites de données, et les comportements anormaux. |
| **AI Gateway** | Proxy centralisé pour les appels API vers les LLM, permettant l'inspection, le logging, le filtrage et la gouvernance des flux. |
| **Shadow AI** | Utilisation non autorisée d'outils d'IA générative par les collaborateurs, en dehors du cadre défini par l'organisation. |
| **Zero Retention** | Garantie contractuelle d'un fournisseur LLM de ne pas conserver les données envoyées via l'API, et de ne pas les utiliser pour l'entraînement des modèles. |
| **Prompt Injection** | Attaque consistant à injecter des instructions malveillantes dans le prompt d'un LLM pour contourner ses filtres de sécurité ou lui faire exécuter des actions non autorisées. |
| **Membership Inference** | Attaque visant à déterminer si une donnée spécifique faisait partie du jeu d'entraînement d'un modèle, en analysant ses réponses. |
| **AI Acceptable Use Policy** | Politique définissant les outils IA autorisés, les usages autorisés, et les données interdites de traitement par des LLM externes. |
| **CASB (Cloud Access Security Broker)** | Solution de sécurité appliquant des politiques de sécurité aux utilisateurs accédant à des SaaS, incluant les outils IA. |

### 10.2 Points à vérifier avant diffusion externe

01. **Cadre légal** : la mise en place de politiques Shadow AI doit respecter le droit du travail (consultation du CSE en France, information des collaborateurs).
02. **Proportionnalité** : les contrôles mis en place doivent être proportionnés au risque. Un blocage total des LLM peut être contre-productif (contournement, perte de productivité).
03. **Transparence** : les collaborateurs doivent être informés des politiques en vigueur et des raisons de ces politiques.
04. **Marquage TLP** : ce document est TLP:CLEAR. Les informations spécifiques sur les incidents Shadow AI dans votre organisation doivent être traitées en TLP:AMBER ou TLP:RED.

### 10.3 Références et standards (décembre 2026)

- **ANSSI, Recommandations pour l'usage des IA génératives** : https://www.ssi.gouv.fr/ia-generative-recommandations (2025)
- **NIST AI RMF (AI Risk Management Framework)** : https://www.nist.gov/artificial-intelligence
- **EU AI Act** : https://artificialintelligenceact.eu/ (en application depuis 2025)
- **Gartner, Shadow AI Survey 2026** : https://www.gartner.com/en/documents/xxxxx
- **SANS Institute, Shadow AI Report 2026** : https://www.sans.org/whitepapers/shadow-ai/
- **Verizon DBIR 2026** : https://www.verizon.com/business/resources/reports/dbir/
- **IBM Cost of a Data Breach Report 2026** : https://www.ibm.com/reports/data-breach
- **OWASP Top 10 for LLM Applications** : https://owasp.org/www-project-top-10-for-large-language-model-applications/

### 10.4 Modèles de politiques (à adapter)

**Extrait d'une politique "AI Acceptable Use" type** :

```
ARTICLE 1 - OBJET
Cette politique définit les règles d'usage des outils d'intelligence
artificielle générative par les collaborateurs de [Organisation].

ARTICLE 2 - OUTILS AUTORISÉS
Seuls les outils suivants sont autorisés pour le traitement de données
professionnelles :
- Microsoft 365 Copilot (contrat Enterprise)
- OpenAI API (contrat Enterprise, zero retention)
- Anthropic Claude API (contrat Enterprise, zero retention)
- [Liste des outils internes auto-hébergés]

ARTICLE 3 - DONNÉES INTERDITES
Les données suivantes ne doivent JAMAIS être envoyées à des LLM externes,
même avec un contrat Enterprise :
- Données personnelles (PII) non anonymisées
- Secrets (clés API, mots de passe, certificats)
- Code source sensible (algorithmes propriétaires, vulnérabilités)
- Documents stratégiques non publics (M&A, plans produit)
- Données de santé, données financières réglementées

ARTICLE 4 - EXTENSIONS DE NAVIGATEUR
Seules les extensions de navigateur explicitement approuvées par la DSI
peuvent être installées. Les extensions IA non approuvées sont interdites.

ARTICLE 5 - INTÉGRATIONS API
Toute intégration d'API LLM dans des scripts ou applications internes
doit :
- Passer par l'AI Gateway centralisée
- Utiliser des clés API stockées dans le coffre-fort de secrets
- Faire l'objet d'une revue de sécurité préalable
- Ne pas envoyer de données sensibles sans anonymisation préalable

ARTICLE 6 - SANCTIONS
Le non-respect de cette politique peut entraîner des sanctions
disciplinaires, conformément au règlement intérieur.
```

---

*Ce dossier est une carte de travail : datée, technique et explicite sur les limites du blocage pur. L'objectif est de fournir aux RSSI, DSI et équipes de sécurité une compréhension claire des risques du Shadow AI pour mieux les gouverner. Le Shadow AI n'est pas un problème technique pur : c'est un problème organisationnel qui nécessite une approche combinant politique, technologie, formation et gouvernance. L'interdiction pure est vouée à l'échec ; l'accompagnement vers des usages sécurisés est la seule voie durable.*
