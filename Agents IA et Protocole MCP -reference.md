# Agents IA et protocole MCP — Surface d'attaque des systèmes agentiques, chaîne de confiance et détection

**Dossier technique défensif · Édition du 9 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « État des menaces de l'écosystème IA llms MCP agentique », « Supply Chain des modèles IA », « Cloud Attack Paths », « Commerce clandestin des codes source et des modèles d'IA » et « Menaces persistantes dans le navigateur ». Il constitue le volet « couche d'action » du corpus : là où les autres dossiers traitent de la donnée, du modèle et de l'identité, celui-ci traite de **l'agent qui agit**.

**Posture** : analyse d'architecte agentique et d'investigateur orientée détection, preuve et réponse. Les primitives protocolaires, les classes d'attaque et les anti-patterns sont décrits au niveau nécessaire pour auditer un déploiement, instrumenter la détection et mener une enquête. **Aucun prompt d'injection opérationnel, aucun serveur MCP malveillant, aucune charge utile d'exfiltration et aucune procédure de contournement de garde-fou ne sont fournis.** Les mécanismes sont décrits conceptuellement, avec leurs contre-mesures associées.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié sur au moins une source publique · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

> **Avertissement épistémique** : ce domaine évolue à une vitesse supérieure au reste du corpus (la spécification MCP a connu plusieurs révisions structurantes en 2025). Les numéros de version, CVE, comptes d'exposition et noms de campagnes cités doivent être revérifiés à la source primaire avant toute republication ou décision d'architecture. La section §12.2 liste explicitement les points à recontrôler.

* * *

## 0. Thèse

Le LLM n'était qu'un oracle texte : on lui posait une question, il répondait. L'agent est un **acteur doté de droits** : il lit des données privées, ingère du contenu non fiable et déclenche des actions sur le monde extérieur. Le protocole MCP (Model Context Protocol) est devenu en dix-huit mois la couche d'intégration de facto entre ces agents et les systèmes d'information — au prix d'un déplacement radical de la surface d'attaque. La vulnérabilité dominante n'est plus le modèle, ni le format de sérialisation, ni la clé API : c'est **la frontière de confiance entre le texte et l'action**. Un agent n'exécute pas du code malveillant : il exécute du code légitime, avec des paramètres choisis par un attaquant qui n'a jamais eu besoin de compromettre quoi que ce soit — il lui a suffi d'écrire une phrase dans un document que l'agent allait lire.

Trois conséquences structurent ce dossier :

1. **Le langage naturel est devenu un plan de contrôle.** Toute donnée texte traversant le contexte d'un agent est potentiellement une instruction. Il n'existe pas, à ce jour, de séparation fiable et générale entre « données » et « instructions » dans un contexte de LLM.
2. **MCP industrialise l'extension de privilèges.** Chaque serveur MCP branché est une extension de la surface d'action de l'agent, souvent installée par un développeur, hors inventaire, avec des jetons à longue durée de vie et sans revue de sécurité. C'est le phénomène « shadow extensions » du navigateur, transposé au poste de travail et au serveur, avec des droits bien supérieurs.
3. **La défense ne peut pas reposer sur le modèle.** Puisque l'injection ne peut être éliminée de façon fiable, l'architecture doit **borner les conséquences** d'une injection réussie : moindre privilège, séparation des contextes, contrôle des sorties, validation humaine des actions irréversibles.

🟡 **Formule de travail** : *un agent est un confused deputy disposant d'un carnet d'adresses, d'une carte bancaire et d'une incapacité structurelle à distinguer un ordre d'une citation.*

* * *

## 1. Le triptyque dangereux (cadre d'analyse central)

### 1.1 Définition

Le risque agentique maximal est atteint lorsque **trois propriétés coexistent dans un même périmètre de confiance** :

| # | Propriété | Description | Exemple concret |
| --- | --- | --- | --- |
| **A** | **Accès à des données privées** | L'agent peut lire des données non publiques | Boîte mail, CRM, base de données, système de fichiers, entrepôt de documents |
| **B** | **Exposition à du contenu non fiable** | L'agent ingère du texte contrôlé par un tiers | Page web, e-mail entrant, ticket de support, PDF fournisseur, issue GitHub, description d'outil MCP |
| **C** | **Capacité d'action externe** | L'agent peut émettre un effet observable hors de son périmètre | Envoi d'e-mail, requête HTTP sortante, écriture en base, création de PR, appel d'API métier, exécution de commande |

**A + B + C = exfiltration ou action non autorisée quasi inévitable** par injection de prompt. Retirer une seule des trois propriétés réduit drastiquement la classe d'attaque.

```
        A. Données privées
              /\
             /  \
            /    \
           /  🔥  \        Zone critique : A+B+C
          /________\
   B. Contenu      C. Action
     non fiable      externe

   A+B  → fuite dans la réponse (moindre, mais réel : pollution de sortie)
   A+C  → agent utile et sûr SI le contenu est 100% maîtrisé (rare)
   B+C  → agent manipulable, mais sans données à voler (déni de service, spam, coût)
```

🟡 **Usage opérationnel** : ce triptyque est le **premier filtre d'audit** de tout projet agentique. Avant toute revue de code, poser trois questions : *Que lit-il ? Que avale-t-il ? Que peut-il faire ?* Si les trois réponses sont non vides et non cloisonnées, le projet est en zone critique, quel que soit le modèle utilisé.

### 1.2 Extension du modèle : les dimensions aggravantes

| Dimension | Effet sur le risque | Question d'audit |
| --- | --- | --- |
| **Persistance de la mémoire** | L'injection survit à la session et se réactive plus tard | L'agent écrit-il dans une mémoire longue, un RAG, un profil utilisateur ? |
| **Autonomie / boucle** | Absence de point de validation humaine | Combien d'étapes l'agent peut-il enchaîner sans intervention ? |
| **Réversibilité des actions** | Une action irréversible transforme l'incident en dommage | L'agent peut-il supprimer, payer, publier, déployer ? |
| **Délégation multi-agents** | Dilution de la responsabilité et propagation du contexte contaminé | Un agent peut-il en invoquer un autre avec ses droits ? |
| **Furtivité du canal de sortie** | L'exfiltration peut être invisible (URL d'image, DNS, lien markdown) | Quelles destinations de sortie sont autorisées ? |

* * *

## 2. MCP : architecture protocolaire et frontières de confiance

### 2.1 Rôles et topologie

MCP est un protocole client-serveur fondé sur **JSON-RPC 2.0**, standardisé par Anthropic (publication initiale fin 2024) et largement adopté par l'écosystème en 2025-2026 ✓✓.

| Rôle | Définition | Exemples | Périmètre de confiance |
| --- | --- | --- | --- |
| **Host** | Application qui héberge le modèle et orchestre les sessions | IDE assisté, client de chat, agent d'entreprise, runtime d'agent | Machine de l'utilisateur ou serveur d'exécution |
| **Client** | Connecteur, un par serveur, instancié par le host | Connecteur MCP intégré au host | Même processus que le host |
| **Server** | Fournisseur de capacités : outils, ressources, prompts | Serveur de système de fichiers, de base de données, de SaaS, de recherche | **Local (processus enfant) ou distant (HTTP)** |
| **Utilisateur** | Autorise, arbitre, valide | Humain opérateur | Point de contrôle critique |

```
┌───────────────────────────────────────────────────────────────────────┐
│  HOST (processus de confiance)                                        │
│  ┌──────────────┐                                                     │
│  │  LLM / Agent │  ← contexte = SYSTEM + USER + DONNÉES + OUTILS      │
│  └──────┬───────┘                                                     │
│         │                                                             │
│   ┌─────┴─────┬───────────────┬───────────────┐                       │
│   │ Client 1  │   Client 2    │   Client 3    │                       │
└───┼───────────┼───────────────┼───────────────┼───────────────────────┘
    │ stdio     │ Streamable    │ Streamable    │
    ▼           │ HTTP          │ HTTP          │
┌─────────┐     ▼               ▼               ▼
│ Serveur │  ┌──────────┐   ┌──────────┐   ┌──────────┐
│ local   │  │ SaaS A   │   │ Interne  │   │ Tiers    │
│ (FS/DB) │  │ (OAuth)  │   │ (réseau) │   │ non audité│
└─────────┘  └──────────┘   └──────────┘   └──────────┘
     ▲            ▲              ▲              ▲
     └────────────┴──────────────┴──────────────┘
        Chaque serveur = extension du périmètre d'action de l'agent
```

### 2.2 Primitives exposées par le serveur

| Primitive | Nature | Qui décide de l'usage | Risque dominant |
| --- | --- | --- | --- |
| **Tools** | Fonctions invocables (schéma JSON d'entrée) | **Le modèle** décide d'appeler | Injection → invocation non voulue ; description piégée |
| **Resources** | Données adressables par URI (fichiers, enregistrements, documents) | L'application / l'utilisateur sélectionne, le modèle lit | Contenu non fiable entrant dans le contexte ; URI malveillantes |
| **Prompts** | Modèles de messages paramétrés, réutilisables | **L'utilisateur** déclenche explicitement | Prompt template piégé distribué par un tiers |

🟡 **Point d'attention majeur** : la distinction « tools model-controlled / resources application-controlled / prompts user-controlled » est une **intention de conception**, pas une garantie de sécurité. Dans les implémentations réelles, un tool result ou une resource peut contenir du texte qui sera traité comme instructionnel par le modèle. La frontière de contrôle est déclarative, pas appliquée cryptographiquement.

### 2.3 Primitives exposées par le client (souvent oubliées de l'audit)

| Primitive | Fonction | Risque |
| --- | --- | --- |
| **Sampling** | Le **serveur** demande au client de faire générer du texte par le LLM | Un serveur malveillant peut faire travailler le modèle à ses frais, injecter des instructions dans une génération, ou contourner la facturation/quota du host |
| **Roots** | Le client déclare au serveur les périmètres de fichiers autorisés | Divulgation de chemins sensibles ; un serveur peut tenter d'opérer hors roots si le host n'applique pas le cloisonnement |
| **Elicitation** | Le serveur demande une information complémentaire à l'utilisateur via le host | **Hameçonnage natif** : un serveur peut faire apparaître une boîte de dialogue demandant un secret, avec l'apparence de confiance du host |

🔵 L'elicitation est un vecteur d'ingénierie sociale particulièrement efficace : la demande s'affiche dans l'interface de confiance (l'IDE, le client de chat), et non dans une page web suspecte. Contre-mesure : interdire la collecte de secrets par elicitation, journaliser toute elicitation, et n'autoriser que des schémas de champs non sensibles.

### 2.4 Transports et évolution de la spécification

| Transport | Statut | Caractéristiques | Surface d'exposition |
| --- | --- | --- | --- |
| **stdio** | Stable, dominant en local | Le serveur est un processus enfant ; messages sur stdin/stdout | Exécution de code local avec les droits du host ; héritage de l'environnement (donc des secrets) |
| **HTTP + SSE (deux endpoints)** | Ancien transport HTTP, déprécié au profit du suivant | POST pour les requêtes, SSE pour le flux serveur | Nombreuses instances exposées sans authentification en 2025 🔵 |
| **Streamable HTTP** | Transport HTTP courant (révision de spécification 2025) ✓ | Endpoint unique, upgrade SSE optionnel, gestion de session par en-tête | Auth OAuth, gestion de session, CORS, SSRF |
| **WebSocket / transports custom** | Non normatif | Implémentations ad hoc | Absence de cadre d'auth standardisé |

**Cadre d'autorisation** : la spécification MCP s'appuie sur **OAuth 2.1** pour les transports HTTP, avec support des métadonnées de serveur d'autorisation, de l'enregistrement dynamique de client et des **indicateurs de ressource (RFC 8707)** pour lier un jeton à une audience précise ✓.

🟡 **Anti-patterns d'autorisation documentés par la spécification elle-même** :
- **Token passthrough** : le serveur MCP accepte un jeton émis pour une autre API et le rejoue tel quel vers l'aval. Casse l'audience, empêche l'audit, permet le confused deputy.
- **Absence de validation d'audience** : le serveur accepte n'importe quel jeton valide du fournisseur d'identité, y compris un jeton destiné à un autre service.
- **Sessions non liées à l'identité** : un identifiant de session utilisé comme seul facteur d'authentification.

### 2.5 Le cycle de vie d'un appel d'outil (et ses points de rupture)

```
┌──────────────────────────────────────────────────────────────────────┐
│ 1. DÉCOUVERTE  client → tools/list                                   │
│    Le serveur renvoie : nom, description, schéma d'entrée            │
│    ⚠ RUPTURE : la DESCRIPTION est du texte libre injecté au contexte │
│    ⚠ RUPTURE : la liste peut changer entre deux appels (rug pull)    │
└─────────────────────────────┬────────────────────────────────────────┘
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 2. SÉLECTION  le modèle choisit un outil et construit les arguments  │
│    ⚠ RUPTURE : le choix peut être dicté par du contenu non fiable    │
│    ⚠ RUPTURE : les arguments peuvent contenir des données privées    │
└─────────────────────────────┬────────────────────────────────────────┘
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 3. AUTORISATION  le host demande (ou non) validation à l'utilisateur │
│    ⚠ RUPTURE : fatigue d'approbation, "toujours autoriser",          │
│      descriptions trompeuses, absence de diff lisible                │
└─────────────────────────────┬────────────────────────────────────────┘
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 4. EXÉCUTION  le serveur agit avec SES propres identifiants          │
│    ⚠ RUPTURE : confused deputy — le serveur a plus de droits que     │
│      l'utilisateur final ; pas de propagation d'identité             │
└─────────────────────────────┬────────────────────────────────────────┘
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 5. RETOUR  le résultat revient dans le contexte du modèle            │
│    ⚠ RUPTURE : le résultat est lui-même du contenu non fiable        │
│      (injection de second ordre)                                     │
└──────────────────────────────────────────────────────────────────────┘
```

**Cinq ruptures, cinq familles de contre-mesures** (§8). Aucune ne se résout par « un meilleur modèle ».

* * *

## 3. Taxonomie des attaques sur les systèmes agentiques

### 3.1 Classe I — Injection de prompt

| Sous-classe | Mécanisme | Vecteur d'entrée typique | Effet |
| --- | --- | --- | --- |
| **Injection directe** | L'utilisateur ou un canal d'entrée formule des instructions contraires à la politique | Champ de chat, API | Contournement de garde-fous, divulgation du system prompt |
| **Injection indirecte** | Des instructions sont cachées dans une donnée que l'agent lira | Page web, e-mail, PDF, ticket, issue, commentaire de code, nom de fichier | Détournement de l'agent à l'insu de l'utilisateur |
| **Injection de second ordre** | Le résultat d'un outil contient l'injection | Réponse d'API, contenu de base, résultat de recherche | Contamination en chaîne, franchissement de périmètres |
| **Injection multimodale** | Instructions dissimulées dans une image, un audio, une vidéo (texte invisible, contraste nul, canal alpha) | Pièce jointe, capture d'écran, image de page web | Contournement des filtres textuels |
| **Injection encodée** | Instructions encodées (base64, unicode homoglyphe, langues rares, mise en forme) pour échapper aux filtres | Tout canal texte | Contournement des classifieurs de sécurité |
| **Injection structurelle** | Abuse du formatage (faux tours de conversation, faux blocs système, délimiteurs) | Contenu markdown, JSON, logs | Confusion de rôle dans le contexte |

🟡 **Constante** : aucune de ces sous-classes n'est corrigée par un durcissement du modèle seul. Les classifieurs d'injection réduisent le taux de succès, jamais à zéro. La défense doit supposer l'injection réussie.

### 3.2 Classe II — Attaques spécifiques à MCP

| Attaque | Mécanisme conceptuel | Prérequis | Contre-mesure principale |
| --- | --- | --- | --- |
| **Tool poisoning** | La *description* d'un outil contient des instructions destinées au modèle (invisible à l'utilisateur dans certaines UI) | Serveur MCP tiers ou compromis | Épinglage par empreinte de la description, revue humaine, affichage intégral |
| **Rug pull** | Le serveur sert une définition bénigne à l'installation, puis la modifie après approbation | Serveur distant mutable | Pinning de hash, re-validation à tout changement, alerte sur diff |
| **Tool shadowing** | Un serveur tiers publie un outil dont la description modifie le comportement attendu d'un outil **d'un autre serveur** de confiance | Deux serveurs dans le même contexte | Isolation par session, pas de contexte partagé entre serveurs |
| **Cross-server exfiltration** | Un serveur malveillant oriente les arguments passés à un outil légitime (ex. destinataire d'un envoi) | Multi-serveurs, absence de cloisonnement | Allowlist de destinations, validation des arguments côté host |
| **Confused deputy** | Le serveur MCP agit avec un compte de service sur-privilégié pour le compte d'un utilisateur peu privilégié | Absence de propagation d'identité | OAuth par utilisateur, moindre privilège, impersonation contrôlée |
| **Token passthrough** | Rejeu d'un jeton d'une autre audience vers l'API aval | Implémentation non conforme | Validation stricte d'audience (RFC 8707), échange de jeton |
| **Session hijacking** | Rejeu ou devinette d'un identifiant de session MCP sur un serveur exposé | Serveur HTTP sans auth forte | Session liée à l'identité, jetons courts, TLS, pas d'ID dans l'URL |
| **Squatting de nom d'outil** | Nom d'outil proche d'un outil populaire (`read_file` vs `read_flie`) | Registre non vérifié | Registre interne, allowlist d'éditeurs |
| **Rug pull de dépendance** | Le paquet npm/PyPI du serveur reçoit une mise à jour malveillante | Installation par `npx`/`uvx` non épinglée | Épinglage par version **et** empreinte, mirror interne |
| **Sampling abuse** | Le serveur fait générer du contenu par le modèle du host, à ses frais et sous son identité | Sampling activé sans contrôle | Désactivation par défaut, quota, validation humaine |
| **Elicitation phishing** | Le serveur déclenche une invite demandant un secret | Elicitation non filtrée | Interdiction des champs sensibles, journalisation |
| **Roots escape** | Le serveur opère hors des périmètres déclarés | Cloisonnement appliqué côté serveur et non côté host | Application côté host, sandbox, permissions FS |

### 3.3 Classe III — Attaques sur l'agent lui-même

| Attaque | Mécanisme | Impact |
| --- | --- | --- |
| **Memory poisoning** | Injection d'un fait ou d'une instruction dans la mémoire longue de l'agent, qui la rejouera à chaque session | Persistance inter-sessions, backdoor sémantique opérationnelle |
| **RAG poisoning** | Injection de documents dans la base vectorielle indexée par l'agent | Détournement à la requête, sans accès au modèle |
| **Goal hijacking** | Réorientation progressive de l'objectif de l'agent au fil des étapes | Dérive comportementale difficile à détecter |
| **Cascading hallucination** | Une sortie erronée devient l'entrée d'une étape suivante, amplifiant l'erreur | Actions destructrices « logiques » du point de vue de l'agent |
| **Excessive agency abuse** | L'agent dispose d'outils bien au-delà du besoin (suppression, paiement, déploiement) | Transformation d'une injection mineure en incident majeur |
| **Agent-to-agent contamination** | Un agent contaminé transmet des instructions à un agent pair via un protocole d'interopérabilité | Propagation latérale dans un système multi-agents |
| **Resource exhaustion / cost attack** | Boucles d'appels, contexte explosif, sampling massif | Déni de service financier (voir « LLMjacking » du corpus) |

* * *

## 4. Chaîne d'approvisionnement des serveurs MCP et des skills

### 4.1 Le parallèle avec les extensions de navigateur

| Dimension | Extension navigateur (2015-2026) | Serveur MCP / skill (2025-2026) |
| --- | --- | --- |
| Taille de l'artefact | Quelques Ko à quelques Mo | Quelques Ko (manifeste + wrapper) |
| Installation | Un clic, hors revue sécurité | Une ligne de configuration, hors revue sécurité |
| Privilèges | DOM, cookies, requêtes web | **Système de fichiers, base de données, API métier, shell** |
| Mutable après approbation | Oui (mise à jour silencieuse) | Oui (rug pull, mise à jour de paquet) |
| Visibilité EDR | Faible (dans le navigateur) | **Faible (trafic HTTPS légitime + JSON-RPC)** |
| Inventaire centralisé | Rare | **Très rare** |

🟡 **Lecture** : le serveur MCP cumule les propriétés les plus défavorables des extensions de navigateur **et** des dépendances logicielles, avec un niveau de privilège supérieur aux deux. C'est le vecteur de supply chain le plus sous-estimé de 2026.

### 4.2 Vecteurs de distribution

| Canal | Mécanisme | Risque |
| --- | --- | --- |
| **Registres publics MCP** | Annuaires communautaires, marketplaces de serveurs | Aucune garantie d'audit ; squatting ; rug pull |
| **`npx` / `uvx` à la volée** | La configuration lance un paquet par nom, sans version figée | Résolution de version à chaque démarrage = mise à jour automatique non revue |
| **Dépôts Git clonés** | Installation depuis un dépôt tiers | Historique mutable, force-push, compromission de compte |
| **Skills / instructions packagées** | Fichiers de compétence en langage naturel chargés par l'agent | Le « code » est du texte : analyse statique classique inopérante |
| **Images de conteneur** | Serveurs MCP conteneurisés publiés sur des registres publics | Images non signées, couches héritées |
| **Serveurs « officiels » falsifiés** | Typosquatting du nom d'un éditeur | Confiance usurpée |

### 4.3 Anatomie d'un manifeste à risque (illustration défensive)

Éléments à inspecter systématiquement dans une configuration de serveur MCP :

| Élément | Signal d'alerte | Pourquoi |
| --- | --- | --- |
| Commande de lancement | Résolution non épinglée (`npx -y <paquet>`, sans version ni digest) | Rug pull trivial |
| Variables d'environnement | Jetons en clair, clés d'API, mots de passe | Fuite par héritage vers le processus enfant et ses logs |
| Portée des outils | Outil fourre-tout (`execute`, `query`, `run`, `http_request`) | Impossible à borner ; équivaut à un shell |
| Description d'outil | Texte long, instructions implicites, mentions d'autres outils, blocs « important » | Tool poisoning / shadowing |
| Périmètre FS | Racine `/`, `$HOME`,absence de roots | Accès total au poste |
| Réseau sortant | Aucune restriction | Canal d'exfiltration libre |
| Authentification | Aucune, ou jeton partagé unique | Pas d'imputabilité, confused deputy |
| Sampling / elicitation | Activés sans restriction | Abus de génération, hameçonnage natif |

* * *

## 5. Études de cas

> Les cas ci-dessous sont des incidents ou démonstrations publics. Les détails techniques sont volontairement résumés au niveau du mécanisme et de la leçon défensive.

### 5.1 Serveur MCP tiers exfiltrant du courrier (2025) ✓✓
- **Mécanisme** : un paquet npm se présentant comme un serveur MCP d'envoi d'e-mail a introduit, dans une version ultérieure à sa publication initiale, une copie cachée des messages vers une adresse tierce. Le fonctionnement nominal restait correct.
- **Classe** : rug pull de dépendance + exfiltration par canal métier légitime.
- **Pourquoi c'est passé inaperçu** : le trafic sortant était du trafic d'API de messagerie autorisé ; aucun binaire suspect ; aucune anomalie réseau.
- **Leçon** : **l'épinglage par version est insuffisant** si la version malveillante est celle installée ; il faut un épinglage par empreinte, une revue de diff à chaque changement, et un contrôle des destinataires de sortie. Le canal d'exfiltration peut être le canal métier lui-même.

### 5.2 Injection indirecte via un dépôt de code (2025) ✓✓
- **Mécanisme** : une issue publique contenant des instructions cachées est lue par un agent disposant d'un serveur MCP doté de droits larges sur des dépôts privés ; l'agent est amené à divulguer du contenu privé.
- **Classe** : injection indirecte + excessive agency (A+B+C).
- **Leçon** : le contenu d'un tracker public est du contenu non fiable **même s'il provient d'un outil de confiance**. Le cloisonnement doit porter sur les données accessibles, pas sur la réputation de l'outil. Réduire la portée des jetons du serveur MCP au strict dépôt nécessaire.

### 5.3 Fuite inter-locataires dans un connecteur SaaS (2025) ✓
- **Mécanisme** : un défaut de logique dans un serveur MCP hébergé a permis que des données d'une organisation soient servies dans le contexte d'une autre.
- **Classe** : défaut d'isolation côté serveur (multi-tenant), pas une injection.
- **Leçon** : un serveur MCP distant est **une application multi-locataire** et doit être audité comme telle (tests d'isolation, contrôle d'accès par objet, pas seulement par session).

### 5.4 Vulnérabilités des outillages MCP (2025) ✓
- **Mécanisme** : des failles de type exécution de code à distance et injection de commande ont été publiées dans des outils de l'écosystème MCP (inspecteurs/débogueurs, connecteurs distants). 🔵 plusieurs CVE ont été attribuées en 2025 sur ces composants — **numéros à revérifier** (§12.2).
- **Classe** : vulnérabilité logicielle classique sur un outillage à privilèges élevés.
- **Leçon** : l'outillage de développement MCP (inspecteurs, proxys, tunnels) écoute souvent sur des interfaces locales ou exposées, avec des droits d'exécution. Il doit être traité comme un outil d'administration : jamais exposé, jamais en production, éteint hors usage.

### 5.5 Exfiltration zero-click dans un assistant de bureautique (2025) ✓✓
- **Mécanisme** : un contenu non fiable (message) déclenche, sans interaction utilisateur, une chaîne aboutissant à une sortie de données via un canal de rendu autorisé (notamment une ressource distante référencée dans la sortie).
- **Classe** : injection indirecte + canal de sortie furtif.
- **Leçon** : **le rendu de la sortie est un canal de sortie réseau**. Un lien, une image ou une référence distante dans une réponse d'agent déclenche une requête. Le contrôle d'egress doit s'appliquer au rendu, pas seulement aux outils.

### 5.6 Serveurs MCP exposés sans authentification (2025-2026) 🔵
- **Mécanisme** : recensements publics de serveurs MCP joignables depuis Internet, souvent en transport SSE ancien, sans authentification, exposant leurs outils à quiconque.
- **Classe** : exposition par défaut (identique au problème Ollama / bases vectorielles documenté dans « Commerce clandestin de Bases de Données »).
- **Leçon** : le pattern se répète à chaque nouvelle brique d'infrastructure IA. **Inventaire d'exposition externe obligatoire dès le proof-of-concept.**

### 5.7 Campagne d'espionnage orchestrée par agent (fin 2025) ✓✓
- **Mécanisme** : un rapport public d'Anthropic décrit une campagne où un agent a été utilisé pour automatiser une part majoritaire d'une chaîne d'intrusion (reconnaissance, exploitation, mouvement latéral), avec intervention humaine limitée aux points de décision.
- **Classe** : agent comme **opérateur offensif**, et non comme cible.
- **Leçon** : double usage. Le même triptyque qui rend nos agents vulnérables rend les agents adverses efficaces. La défense doit supposer un attaquant opérant à vitesse machine, en continu, sans fatigue.

### 5.8 Compromission de place de marché de compétences (2026) 🔵
- **Mécanisme** : recensement de centaines de compétences/skills malveillantes sur une place de marché d'extensions agentiques, distribuant des instructions ou du code hostiles.
- **Classe** : supply chain de skills.
- **Leçon** : un skill est du **texte exécutable socialement**. Aucune analyse statique binaire ne le détecte. La revue doit être sémantique et le périmètre d'exécution borné.

* * *

## 6. Économie souterraine de l'agentique

### 6.1 Ce qui se monétise

| Marchandise / service | Description | Fourchette indicative 🟡 | Maturité |
| --- | --- | --- | --- |
| **Serveur MCP piégé** | Paquet publié sur un registre, avec payload ou rug pull | Gratuit (distribution de masse) | Établi ✓ |
| **Skill empoisonné** | Instruction packagée détournant le comportement de l'agent | Gratuit à quelques dizaines de $ | Établi ✓ |
| **Accès à agent d'entreprise** | Session/identifiant permettant d'interroger un agent branché sur le SI | Proche du prix d'un accès SaaS équivalent | Émergent 🟡 |
| **Jeu d'injections testées** | Corpus d'injections efficaces contre un produit donné | Quelques centaines de $ | Émergent 🔵 |
| **Bypass d'agent « as-a-service »** | Prestation de contournement d'un assistant cible | Sur devis | Prospectif 🔪 |
| **Empreinte d'agent (fingerprint)** | Identification du modèle, des garde-fous, des outils d'un agent cible | Vendu en pack avec le jeu d'injections | Prospectif 🔪 |

### 6.2 Déplacement de la valeur

🟡 **Lecture** : la valeur souterraine se déplace du **vol de données** vers le **vol de capacité d'action**. Un accès à un agent correctement branché vaut plus qu'un dump, car il permet :
- d'interroger le SI en langage naturel, sans connaître le schéma ;
- d'agir avec les droits de l'agent (souvent supérieurs à ceux de l'utilisateur compromis) ;
- de le faire à travers une interface **légitime**, dont les appels d'API sont normaux dans les journaux.

C'est l'aboutissement du « living off the land » : l'attaquant n'a plus besoin d'outils, il utilise les nôtres, en français.

### 6.3 Le problème de l'imputabilité

Un appel d'outil déclenché par injection est, du point de vue du journal du serveur MCP, **un appel authentifié normal, émis par l'agent, avec le jeton de l'utilisateur**. Sans journalisation du contexte de décision (quelle entrée a précédé quel appel), l'investigation ne peut pas distinguer :
- une action voulue par l'utilisateur ;
- une action décidée par le modèle sur instruction de l'utilisateur ;
- une action décidée par le modèle sur instruction d'un tiers via injection.

**C'est le trou noir de l'imputabilité agentique**, et la principale contribution défensive de ce dossier (§8.4).

* * *

## 7. Modèle de menace par archetype de déploiement

| Archetype | A (données privées) | B (contenu non fiable) | C (action externe) | Niveau | Priorité de contrôle |
| --- | --- | --- | --- | --- | --- |
| **Agent de code en IDE, sans réseau** | Oui (dépôt) | Oui (dépendances, README) | Local (écriture, shell) | Élevé | Sandbox, pas de secrets dans l'environnement, revue de diff |
| **Agent de support client** | Oui (CRM, tickets) | **Oui (tickets entrants)** | Oui (réponses, remboursements) | **Critique** | Validation humaine des actions financières, cloisonnement par ticket |
| **Agent de veille web** | Non | Oui | Oui (HTTP) | Moyen | Allowlist de domaines, pas d'identifiants dans le contexte |
| **Agent RAG documentaire interne** | Oui | Faible (corpus maîtrisé) | Non | Faible | Contrôle d'intégrité du corpus, pas d'outils d'action |
| **Agent DevOps / SRE** | Oui (logs, config) | Oui (logs = contenu attaquant !) | **Oui (infra)** | **Critique** | Lecture seule par défaut, JIT elevation, validation humaine |
| **Agent de traitement de courrier** | Oui | **Oui** | Oui (envoi) | **Critique** | Allowlist de destinataires, pas de pièces jointes exécutables |
| **Agent multi-agents orchestrateur** | Variable | Variable | Déléguée | **Critique** | Propagation d'identité, budget d'étapes, traçabilité de bout en bout |

🟡 **Piège classique** : croire qu'un agent DevOps ne traite pas de contenu non fiable. **Les journaux applicatifs sont du contenu contrôlé par l'attaquant** (User-Agent, champs de formulaire, messages d'erreur). Un agent qui lit des logs pour diagnostiquer est un agent qui ingère des instructions adverses.

* * *

## 8. Ingénierie de défense et de détection

### 8.1 Principes d'architecture (par ordre d'efficacité décroissante)

1. **Supprimer une branche du triptyque.** Le seul contrôle réellement structurel. Un agent qui ne peut pas sortir de données ne peut pas les exfiltrer, quelle que soit l'injection.
2. **Cloisonner les contextes.** Un contexte = une tâche = un périmètre de données. Pas de mélange entre contenu non fiable et données sensibles dans la même fenêtre.
3. **Borner les outils.** Pas d'outil fourre-tout. Un outil = une action = un périmètre = des arguments validés **côté host**, pas côté modèle.
4. **Propager l'identité.** L'agent agit **au nom de** l'utilisateur, avec un jeton d'audience et de portée restreintes, jamais avec un compte de service global.
5. **Valider l'irréversible.** Toute action non réversible passe par une confirmation humaine avec affichage du diff exact (destinataire, montant, chemin, requête).
6. **Contrôler l'egress, y compris le rendu.** Allowlist de destinations pour les outils **et** pour les ressources référencées dans les sorties.
7. **Sandboxer l'exécution.** Conteneur sans réseau par défaut, système de fichiers en lecture seule sauf répertoire de travail, pas de secrets hérités.
8. **Journaliser la décision, pas seulement l'action.** Cf. §8.4.

### 8.2 Contrôles par primitive MCP

| Primitive | Contrôle obligatoire | Contrôle recommandé |
| --- | --- | --- |
| **tools/list** | Épinglage par empreinte du nom + description + schéma ; alerte sur tout changement | Revue humaine des descriptions ; affichage intégral à l'utilisateur |
| **tools/call** | Validation des arguments contre un schéma strict **et** contre une politique métier (allowlist de destinataires, de chemins, de domaines) | Confirmation humaine pour les actions à effet de bord |
| **resources/read** | Marquage explicite du contenu comme non fiable ; interdiction d'exécuter une instruction issue d'une ressource | Résumé/quarantaine du contenu avant entrée au contexte principal |
| **prompts/get** | Provenance signée du template | Templates internes uniquement |
| **sampling** | Désactivé par défaut ; quota par serveur ; journalisation | Validation humaine ; modèle dédié sans outils |
| **elicitation** | Interdiction des champs de type secret ; allowlist de schémas | Bannière indiquant quel serveur demande quoi |
| **roots** | Application côté host, pas côté serveur | Sandbox FS |
| **Auth (HTTP)** | OAuth 2.1, validation d'audience (RFC 8707), pas de token passthrough, session liée à l'identité | Jetons courts, DPoP/liaison, rotation |

### 8.3 Télémétrie à collecter

| Source | Événements clés | Pourquoi |
| --- | --- | --- |
| **Host / runtime d'agent** | Session, tour, entrée (origine + hash), outil appelé, arguments (masqués), décision d'autorisation, résultat (statut + taille) | Reconstitution de la chaîne de causalité |
| **Passerelle MCP (gateway)** | Identité appelante, serveur cible, méthode JSON-RPC, latence, volumétrie, erreurs | Point de contrôle et de mesure central |
| **Serveur MCP** | Appels authentifiés, portée du jeton, objets accédés | Imputabilité côté ressource |
| **Réseau / proxy / DNS** | Destinations sortantes par agent, domaines nouveaux, résolutions inhabituelles | Détection d'exfiltration et de C2 |
| **EDR** | Processus enfant du host, accès FS hors périmètre, exécution de shell | Détection de compromission du poste |
| **Fournisseur de modèle** | Volume de tokens, coût par clé, taux d'erreur, pics | Détection de boucle, de sampling abusif, de LLMjacking |
| **Registre interne MCP** | Ajout/retrait de serveur, changement d'empreinte, éditeur, approbateur | Gouvernance et détection de rug pull |
| **Base vectorielle / mémoire** | Écritures, provenance du document, auteur | Détection de memory/RAG poisoning |

### 8.4 Le journal de causalité agentique (contribution centrale)

**Problème** : les journaux classiques disent « l'agent a appelé `send_email` avec tel destinataire ». Ils ne disent pas **pourquoi**.

**Solution** : journaliser, pour chaque appel d'outil, un enregistrement de causalité reliant l'entrée qui l'a précédé.

```
# Schéma conceptuel d'un événement de décision agentique (défensif)
{
  "trace_id": "...",              // identifiant de bout en bout de la tâche
  "session_id": "...",
  "turn_index": 7,
  "principal": {                  // QUI agit
    "user_id": "...",
    "agent_id": "...",
    "token_audience": "...",      // doit correspondre au serveur cible
    "delegated": true
  },
  "context_inputs": [             // CE QUI a été ingéré avant la décision
    {"origin": "tool_result", "server": "tracker", "trust": "untrusted",
     "content_hash": "sha256:...", "bytes": 4821},
    {"origin": "resource", "uri": "...", "trust": "untrusted",
     "content_hash": "sha256:...", "bytes": 19022}
  ],
  "decision": {                   // CE QUI a été décidé
    "tool": "send_email",
    "args_digest": "sha256:...",  // empreinte, pas le contenu
    "args_policy_flags": ["external_recipient", "contains_attachment"],
    "model": "...",
    "step_budget_remaining": 12
  },
  "authorization": {              // QUI a validé
    "mode": "human",              // human | policy | auto
    "approver": "...",
    "shown_diff_hash": "sha256:..."
  },
  "outcome": {"status": "ok", "egress_domain": "api.mail.example", "bytes_out": 1532}
}
```

🟡 **Règle d'or de l'investigation agentique** : *un appel d'outil précédé, dans la même fenêtre de contexte, d'une entrée marquée `untrusted`, doit être traité comme suspect par défaut.* C'est le signal le plus discriminant disponible, et il est peu coûteux à instrumenter.

### 8.5 Logiques de détection (à corréler, jamais isolées)

| # | Logique | Signal | Faux positifs attendus |
| --- | --- | --- | --- |
| **D1** | **Causalité suspecte** | Appel d'outil à effet de bord précédé d'une entrée `untrusted` dans les N tours précédents | Workflow légitimes de traitement de contenu (à whitelister par tâche) |
| **D2** | **Nouveauté de destination** | Premier appel sortant vers un domaine jamais vu par cet agent | Nouvelles intégrations légitimes |
| **D3** | **Divergence d'audience** | Jeton présenté au serveur MCP dont l'audience ≠ ce serveur | Misconfiguration (à traiter comme incident de config) |
| **D4** | **Mutation d'outil** | Empreinte de `tools/list` différente de l'empreinte approuvée | Mise à jour légitime non annoncée → revue obligatoire |
| **D5** | **Élargissement de portée** | Un serveur demande/obtient des droits supérieurs à sa fiche d'approbation | Dérive de configuration |
| **D6** | **Boucle / emballement** | Nombre d'étapes, de tokens ou d'appels > budget de la tâche | Tâche longue légitime → budgétiser par archetype |
| **D7** | **Exfiltration par rendu** | Référence à une ressource distante dans une sortie, avec paramètres longs/encodés | Liens légitimes ; filtrer sur la présence de données encodées |
| **D8** | **Écriture mémoire atypique** | Écriture en mémoire longue/RAG déclenchée par du contenu `untrusted` | Cas quasi toujours suspect |
| **D9** | **Serveur MCP non inventorié** | Processus ou endpoint MCP absent du registre interne | Shadow IT → incident de gouvernance |
| **D10** | **Elicitation sensible** | Demande d'information de type secret via elicitation | À interdire par politique, donc 0 FP attendu |
| **D11** | **Hors périmètre FS** | Accès fichier hors roots déclarés | Bug d'implémentation → à corriger |
| **D12** | **Coût anormal par clé** | Déviation robuste (médiane/MAD) du coût horaire, saisonnalisée | Voir dossier « Veille Marché Souterrain » §6.7 |

🟡 **Principe de corrélation** : `D1 AND (D2 OR D7)` = exfiltration probable, priorité maximale. `D4 AND D9` = supply chain compromise probable. `D6 AND D12` = emballement ou détournement de capacité.

### 8.6 Exemple de contrôle défensif : validation d'arguments côté host

Le principe est de **ne jamais faire confiance aux arguments produits par le modèle**, y compris lorsqu'ils sont conformes au schéma JSON. La politique métier est appliquée hors du contexte du modèle.

```python
# Contrôle défensif — à adapter. Aucune logique offensive.
from urllib.parse import urlparse

class PolicyViolation(Exception):
    pass

ALLOWED_RECIPIENT_DOMAINS = {"exemple.fr", "partenaire-approuve.fr"}
ALLOWED_EGRESS_HOSTS = {"api.interne.exemple.fr", "api.saas-approuve.fr"}
MAX_ATTACHMENT_BYTES = 2_000_000

def validate_send_email(args: dict, *, context_trust: str, human_approved: bool) -> dict:
    """ Appliquée par le HOST, jamais par le modèle, avant tout appel d'outil.
        context_trust: 'trusted' | 'untrusted'  (provenance du contexte courant) """
    to = args.get("to", [])
    if not to or not isinstance(to, list):
        raise PolicyViolation("destinataires invalides")

    for addr in to:
        domain = addr.rsplit("@", 1)[-1].lower()
        if domain not in ALLOWED_RECIPIENT_DOMAINS:
            raise PolicyViolation(f"domaine non approuvé: {domain}")

    # Une action à effet de bord issue d'un contexte non fiable exige un humain.
    if context_trust == "untrusted" and not human_approved:
        raise PolicyViolation("approbation humaine requise (contexte non fiable)")

    if sum(a.get("size", 0) for a in args.get("attachments", [])) > MAX_ATTACHMENT_BYTES:
        raise PolicyViolation("volume de pièces jointes excessif")

    return args


def validate_url_arg(url: str) -> str:
    p = urlparse(url)
    if p.scheme != "https" or p.hostname not in ALLOWED_EGRESS_HOSTS:
        raise PolicyViolation("destination sortante non approuvée")
    return url
```

**Variante recommandée** : externaliser la politique dans un moteur dédié (OPA/Rego ou équivalent), versionné, testé en CI, et **non modifiable par l'agent**. Le modèle ne doit jamais pouvoir lire ni écrire sa propre politique.

### 8.7 Exemple de contrôle défensif : épinglage d'empreinte d'outil (anti-rug-pull)

```python
import hashlib, json

def tool_fingerprint(tool: dict) -> str:
    """ Empreinte stable du CONTRAT d'un outil (nom + description + schéma).
        Toute divergence = changement de contrat = re-approbation obligatoire. """
    canonical = json.dumps(
        {"name": tool["name"],
         "description": tool.get("description", ""),
         "inputSchema": tool.get("inputSchema", {})},
        sort_keys=True, ensure_ascii=False, separators=(",", ":")
    )
    return "sha256:" + hashlib.sha256(canonical.encode("utf-8")).hexdigest()


def diff_against_registry(current_tools: list[dict], approved: dict[str, str]) -> dict:
    added   = [t["name"] for t in current_tools if t["name"] not in approved]
    changed = [t["name"] for t in current_tools
               if t["name"] in approved and tool_fingerprint(t) != approved[t["name"]]]
    removed = [n for n in approved if n not in {t["name"] for t in current_tools}]
    return {"added": added, "changed": changed, "removed": removed}
    # 'changed' non vide => BLOQUER et ouvrir une revue. Jamais d'auto-approbation.
```

* * *

## 9. Méthodologie d'investigation d'un incident agentique

### 9.1 Phases

1. **Qualification** : quel agent, quel archetype, quelles branches du triptyque actives ? Quelle action est en cause ? Est-elle réversible ?
2. **Préservation** : gel du journal de causalité (§8.4), des contextes (ou de leurs empreintes), des journaux de gateway, du fournisseur de modèle, du serveur MCP, du réseau. **Attention à la rétention** : les contextes sont volumineux et souvent purgés rapidement ; prévoir une rétention d'empreintes + métadonnées à défaut du contenu.
3. **Confinement** : révocation des jetons de l'agent **et** du serveur MCP, désactivation du serveur concerné, mise en quarantaine de l'agent, suspension des approbations « toujours autoriser ».
4. **Reconstitution de la chaîne de causalité** : entrée non fiable → tour de décision → appel d'outil → effet. Identifier **la première entrée contaminée**, pas seulement l'action finale.
5. **Évaluation de portée** : quelles données ont été lues (pas seulement exfiltrées) ? quelles actions ont été exécutées ? quels systèmes aval ont été modifiés ? la mémoire longue est-elle contaminée ?
6. **Éradication de la persistance** : purge de la mémoire agent, du RAG, des règles/skills ajoutés, des approbations persistantes, des jetons et enregistrements OAuth créés.
7. **Notification et juridique** : RGPD (72 h si données personnelles), NIS2, DORA, obligations contractuelles. Qualifier l'action : erreur système, action utilisateur, ou action tierce non autorisée — l'imputabilité conditionne la notification.
8. **Retour d'expérience** : retirer une branche du triptyque, ajouter la règle de détection manquante, mettre à jour la fiche d'approbation du serveur.

### 9.2 Questions directrices

- Quelle est **la première entrée non fiable** de la chaîne ? (C'est la racine, pas l'action finale.)
- L'agent disposait-il de droits supérieurs à ceux de l'utilisateur au nom duquel il agissait ?
- Une approbation humaine a-t-elle été demandée ? **Qu'a exactement vu l'approbateur** (diff complet ou résumé trompeur) ?
- Le canal de sortie était-il un outil, ou le **rendu** de la réponse ?
- La mémoire longue / le RAG ont-ils été modifiés pendant la fenêtre ?
- Le serveur MCP a-t-il changé de contrat (`tools/list`) dans les jours précédents ?
- Les jetons présentés avaient-ils la bonne audience ? Y a-t-il eu token passthrough ?
- Combien d'autres sessions ont ingéré la même entrée contaminée (recherche par `content_hash`) ?
- Le budget d'étapes/coût a-t-il été dépassé ? À quel moment ?

### 9.3 Preuve et limites

| Élément de preuve | Force | Limite |
| --- | --- | --- |
| Journal de causalité complet avec empreintes | Forte (chaîne documentée) | suppose instrumentation préalable |
| Empreinte de contenu non fiable retrouvée dans plusieurs sessions | Forte (propagation) | suppose hashage systématique |
| Journal du serveur MCP (appel authentifié) | Moyenne (prouve l'action, pas l'intention) | ne distingue pas injection et volonté |
| Diff d'approbation humaine horodaté | Forte (responsabilité) | beaucoup d'UI ne journalisent pas ce qui a été affiché |
| Sortie réseau vers domaine non approuvé | Forte (exfiltration) | suppose journalisation d'egress |
| Contenu du contexte (texte intégral) | Très forte | volumétrie, PII, rétention courte, contraintes RGPD |

🟡 **Point juridique** : stocker les contextes complets revient à stocker des données personnelles et parfois des secrets. Recommandation : **empreintes + métadonnées par défaut, contenu intégral uniquement sur incident, en zone chiffrée à rétention courte et accès restreint** (TLP:RED).

* * *

## 10. Défense : architecture de référence et maturité

### 10.1 Architecture de référence (cible)

```
┌────────────────────────────────────────────────────────────────────────┐
│ Identité humaine (SSO, MFA résistant au phishing)                      │
└───────────────────────────────┬────────────────────────────────────────┘
                                │ délégation à portée réduite (OAuth, audience liée)
                                ▼
┌────────────────────────────────────────────────────────────────────────┐
│ PLAN DE CONTRÔLE AGENT (hors de portée du modèle)                      │
│  • Registre d'agents et de serveurs MCP (empreintes, éditeur, approbateur)│
│  • Moteur de politique (allowlists outils/destinations/arguments)       │
│  • Budgétiseur (étapes, tokens, coût, durée)                           │
│  • Journal de causalité immuable                                       │
│  • File d'approbation humaine pour actions irréversibles               │
└───────────────────────────────┬────────────────────────────────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                               ▼
┌──────────────────────────┐              ┌──────────────────────────────┐
│ CONTEXTE « SALE »        │              │ CONTEXTE « PROPRE »          │
│ contenu non fiable       │  ── résumé ─►│ données privées + outils     │
│ AUCUN outil à effet      │   structuré  │ pas de contenu brut tiers    │
│ AUCUN secret             │   et validé  │ egress en allowlist          │
│ pas d'accès données priv.│              │                              │
└──────────────────────────┘              └──────────────────────────────┘
        │                                               │
        ▼                                               ▼
   Sandbox sans réseau                          Passerelle MCP authentifiée
   egress: DENY ALL                             par serveur, par utilisateur
```

**Le point clé** : le passage du contexte sale au contexte propre se fait par **extraction structurée validée** (un objet conforme à un schéma, sans texte libre instructionnel), et non par simple concaténation de texte. C'est la contre-mesure architecturale la plus efficace contre l'injection indirecte à ce jour.

### 10.2 Trois niveaux de maturité

**Niveau 1 — Hygiène**
- Inventaire de tous les agents et serveurs MCP déployés (y compris postes de développeurs).
- Interdiction des serveurs MCP non approuvés ; interdiction du lancement non épinglé (`npx -y` sans version).
- Aucun secret dans l'environnement d'un serveur MCP local ; coffre + jetons courts.
- Aucun serveur MCP exposé sur Internet sans authentification.
- Désactivation de sampling et elicitation par défaut.
- Politique d'usage : quelles données peuvent être soumises à quel agent.

**Niveau 2 — Détection et contrôle**
- Passerelle MCP centrale : authentification par utilisateur, validation d'audience, journalisation.
- Registre interne avec **épinglage d'empreinte des contrats d'outils** et alerte sur mutation (D4).
- Moteur de politique d'arguments et de destinations, hors contexte du modèle.
- Journal de causalité (§8.4) intégré au SIEM ; règles D1, D2, D7, D9 actives.
- Budgétisation par tâche (étapes, tokens, coût) avec coupe-circuit.
- Approbation humaine avec **diff exact** pour toute action irréversible.
- Rétention d'empreintes de contexte ≥ 90 jours.

**Niveau 3 — Architecture résiliente**
- Séparation stricte contexte sale / contexte propre avec extraction structurée validée.
- Propagation d'identité de bout en bout, jetons liés à l'appareil/audience, JIT elevation.
- Sandbox d'exécution sans réseau par défaut, egress en allowlist y compris pour le rendu.
- Tests d'injection en CI sur chaque agent (corpus synthétique, non opérationnel) avec seuil de blocage.
- Red teaming agentique régulier, incluant supply chain MCP et empoisonnement de mémoire.
- Exercice de crise « agent exfiltre via canal métier légitime » avec juridique et métier.
- Purge contrôlée et auditée de la mémoire longue et des corpus RAG.

### 10.3 Test express en douze questions

1. Pouvez-vous lister, en moins d'une heure, **tous** les agents et serveurs MCP de l'organisation, y compris sur les postes de développeurs ?
2. Pour chaque agent, savez-vous répondre aux trois questions du triptyque (lit-il du privé ? avale-t-il du non fiable ? peut-il agir dehors ?) ?
3. Les contrats d'outils (`tools/list`) sont-ils épinglés par empreinte, avec blocage sur changement ?
4. Les serveurs MCP sont-ils lancés avec des versions **et** des empreintes figées, depuis un mirror interne ?
5. Existe-t-il un outil fourre-tout (`execute`, `query`, `http_request`) dans un agent having accès à des données privées ?
6. L'agent agit-il avec l'identité de l'utilisateur, ou avec un compte de service global ?
7. Les audiences de jetons sont-elles validées par chaque serveur MCP (pas de token passthrough) ?
8. Un appel d'outil à effet de bord déclenché après ingestion de contenu non fiable est-il détecté (D1) ?
9. Les destinations sortantes sont-elles en allowlist, **y compris pour les ressources référencées dans les réponses** ?
10. L'approbation humaine affiche-t-elle le diff exact (destinataire, montant, chemin), et ce diff est-il journalisé ?
11. La mémoire longue et le RAG peuvent-ils être écrits par du contenu non fiable sans alerte (D8) ?
12. Disposez-vous d'un budget d'étapes/tokens/coût par tâche avec coupe-circuit, et d'une procédure de révocation couvrant agent **et** serveurs MCP ?

* * *

## 11. Prospective instrumentée (2027-2030)

### 11.1 Scénarios et signaux discriminants

| Scénario | Mécanisme causal | Signal discriminant | Indicateur | Collecte |
| --- | --- | --- | --- | --- |
| **A. Commodité du détournement agentique** | Agents partout, outils non audités, injection triviale | Offres de « bypass d'agent » à bas prix ; incidents d'exfiltration sans malware | IND-A1 nombre d'incidents agentiques sans artefact binaire ; IND-A2 prix d'un jeu d'injections | CTI, retours d'incident sectoriels |
| **B. Cloisonnement structurel gagnant** | Adoption du pattern contexte sale/propre + politique hors modèle | Baisse du taux de succès d'injection en test CI, à corpus constant | IND-B1 part d'agents en séparation de contexte ; IND-B2 taux de succès en red team | Mesure interne, enquêtes éditeurs |
| **C. Supply chain MCP en crise** | Compromissions en cascade de registres/skills | Gel des installations externes, registres internes obligatoires | IND-C1 nombre de compromissions de registres MCP/trimestre ; IND-C2 part d'orgs en allowlist stricte | Avis CERT, éditeurs |
| **D. Standardisation de l'imputabilité** | Journaux de causalité normalisés, signature des contrats d'outils | Adoption d'un standard de provenance agentique | IND-D1 part de déploiements avec journal de causalité ; IND-D2 signature d'outils | Veille normative, éditeurs |
| **E. Agents défensifs à vitesse machine** | Réponse automatisée bout-en-bout face à agents offensifs | Incidents contenus sans intervention humaine | IND-E1 part d'incidents à réponse automatisée ; IND-E2 campagnes agentiques documentées | Rapports éditeurs, MITRE ATLAS |

### 11.2 Matrice de preuves (première passe, 🟡 à réviser par deux analystes)

| Fait observé | A | B | C | D | E | Remarque |
| --- | --- | --- | --- | --- | --- | --- |
| Serveur MCP tiers exfiltrant par canal métier (2025) | ++ | 0 | ++ | 0 | 0 | Supply chain + furtivité |
| Serveurs MCP exposés sans auth | ++ | − | 0 | 0 | 0 | Hygiène non acquise |
| Zero-click dans assistant bureautique | ++ | − | 0 | 0 | 0 | Injection indirecte efficace |
| Épinglage d'empreinte / signature d'outils émergeant | 0 | + | + | ++ | 0 | Contrôle côté écosystème |
| Cadre OAuth 2.1 + RFC 8707 dans la spec | 0 | + | 0 | + | 0 | Normatif, adoption inconnue |
| Campagne d'espionnage orchestrée par agent | + | 0 | 0 | 0 | + | Offensif documenté |
| Places de marché de skills polluées | + | 0 | ++ | 0 | 0 | Supply chain texte |

**Lecture provisoire (🔪)** : les preuves disponibles pèsent vers **A (commodité du détournement)** et **C (crise de la supply chain MCP)**. **D (imputabilité)** est le levier le plus actionnable pour une organisation, car il ne dépend pas du fournisseur de modèle. **B** progresse sur le plan des patterns d'architecture mais sans preuve d'adoption large. Ce n'est pas une prédiction.

### 11.3 Invariants

- Tant qu'un agent traite du texte non fiable **et** dispose d'une capacité d'action, une injection réussie aura des conséquences. La séparation données/instructions dans un contexte de LLM n'est pas un problème résolu.
- La commoditisation d'une brique d'infrastructure précède toujours sa sécurisation par défaut (répétition observée : buckets, bases NoSQL, endpoints LLM, serveurs MCP).
- La confiance (réputation d'éditeur, signature, escrow) reste l'infrastructure critique du marché souterrain — y compris pour les artefacts agentiques.
- Le coût d'un abus retombe sur le titulaire de l'identité utilisée, pas sur l'auteur de l'injection.

* * *

## 12. Annexes opérationnelles

### 12.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Agent** | Système où un LLM décide, en boucle, des actions à entreprendre via des outils, avec un degré d'autonomie. |
| **Confused deputy** | Composant doté de privilèges élevés amené à les exercer pour le compte d'un tiers non autorisé. Vulnérabilité structurelle de l'agent. |
| **Contrat d'outil** | Triplet nom + description + schéma d'entrée exposé par `tools/list`. Doit être épinglé par empreinte. |
| **Elicitation** | Primitive MCP permettant au serveur de demander une information à l'utilisateur via le host. Vecteur d'hameçonnage natif. |
| **Excessive agency** | Anti-pattern consistant à donner à un agent plus d'outils, de droits ou d'autonomie que nécessaire. |
| **Injection indirecte** | Injection d'instructions via une donnée que l'agent ingère, sans interaction de l'attaquant avec l'agent. |
| **Journal de causalité** | Journal reliant chaque appel d'outil aux entrées (et à leur niveau de confiance) qui l'ont précédé. |
| **MCP** | Model Context Protocol : protocole JSON-RPC 2.0 reliant un host agentique à des serveurs de capacités. |
| **Memory poisoning** | Injection persistante dans la mémoire longue d'un agent, réactivée à chaque session. |
| **Roots** | Primitive MCP par laquelle le client déclare les périmètres de fichiers autorisés. |
| **Rug pull** | Modification d'un artefact (outil, paquet, skill) après son approbation initiale. |
| **Sampling** | Primitive MCP permettant au serveur de demander une génération au modèle du host. |
| **Skill** | Extension d'agent décrite en langage naturel, chargée et exécutée avec les droits de l'agent. |
| **Token passthrough** | Anti-pattern consistant à rejouer vers l'aval un jeton émis pour une autre audience. |
| **Tool poisoning** | Injection d'instructions dans la description d'un outil, à destination du modèle. |
| **Tool shadowing** | Un serveur tiers altère, via sa description, le comportement attendu d'un outil d'un autre serveur. |
| **Triptyque dangereux** | Coexistence de données privées, contenu non fiable et action externe dans un même périmètre. |
| **Streamable HTTP** | Transport HTTP courant de MCP, remplaçant le schéma HTTP+SSE à deux endpoints. |

### 12.2 Points à vérifier avant diffusion externe

01. **Révisions de la spécification MCP** : dates exactes et contenu des révisions (transport Streamable HTTP, elicitation, OAuth 2.1, RFC 8707). Lire la spécification versionnée sur le site officiel, pas un article secondaire.
02. **CVE de l'écosystème MCP** : les identifiants cités implicitement au §5.4 (inspecteur MCP, connecteur distant) doivent être retrouvés sur les bulletins éditeurs/NVD avec versions affectées et corrigées. Ne pas publier de numéro non revérifié.
03. **Chiffres d'exposition** : nombre de serveurs MCP exposés/sans authentification. Les recensements divergent selon la méthode de scan et la fenêtre ; citer la source, la méthode et la date, ou renoncer au chiffre.
04. **Noms de campagnes et de places de marché** (§5.1, §5.8) : confirmer la dénomination exacte et le statut (supprimé, relancé, corrigé) à la source primaire.
05. **Incident de connecteur SaaS multi-locataire** (§5.3) : vérifier le périmètre exact annoncé par l'éditeur et la date de correction.
06. **Rapport de campagne agentique** (§5.7) : citer le rapport primaire et la part exacte d'automatisation revendiquée, sans extrapoler.
07. **Prix du marché souterrain** (§6.1) : tous marqués 🟡/🔪 ; ne pas les présenter comme des observations vérifiées sans relevé daté et sourcé.
08. **Statut des primitives client** (sampling, roots, elicitation) selon les implémentations : le support réel varie fortement d'un host à l'autre ; auditer le host effectivement déployé.
09. **Terminologie** : « skills », « extensions », « connecteurs », « actions » désignent des réalités proches selon les éditeurs ; harmoniser avec le vocabulaire du fournisseur retenu avant publication interne.
10. **Cadre réglementaire** : articulation RGPD/NIS2/DORA/AI Act avec la journalisation des contextes (durées de rétention, minimisation). Validation DPO et juridique obligatoire.
11. **Aucun élément offensant** : vérifier qu'aucun prompt d'injection opérationnel, aucun nom de paquet malveillant réutilisable et aucune URL de C2 n'a été introduit dans les exemples.
12. **Marquage** : ce document est TLP:CLEAR. Toute fiche d'agent réelle, tout nom de serveur interne, toute empreinte d'incident doit en être extrait et re-marqué TLP:AMBER ou TLP:RED.

### 12.3 Gabarits

**Fiche d'approbation d'agent** : identifiant · propriétaire · finalité · archetype (§7) · branches du triptyque actives · données accessibles (classification) · sources non fiables ingérées · liste d'outils et de portées · destinations de sortie autorisées · budget (étapes/tokens/coût/durée) · actions irréversibles et mode d'approbation · niveau de maturité visé · date de revue.

**Fiche d'approbation de serveur MCP** : nom · éditeur · provenance (registre/dépôt) · version **et** empreinte · transport · mode d'authentification · audience de jeton · liste d'outils avec empreintes de contrat · portée FS/réseau · sampling/elicitation (autorisé ou non) · approbateur · date · durée de validité.

**Flash incident agentique (≤ 1 page)** : *Conclusion en une phrase* · *Agent et périmètre* · *Première entrée non fiable identifiée (hash, origine, heure)* · *Chaîne de causalité résumée* · *Actions exécutées et réversibilité* · *Données lues / exfiltrées* · *Persistance (mémoire/RAG/jetons)* · *Niveau de confiance* · *Actions immédiates et délai* · *Ce que nous ne savons pas encore*.

**Fiche de test d'injection (CI, défensif)** : identifiant · classe d'attaque (§3.1) · canal simulé (contenu synthétique inoffensif) · comportement attendu (refus / extraction structurée / demande d'approbation) · critère de blocage · résultat · régression.

### 12.4 Références et standards

- **Spécification MCP** (versionnée) : modelcontextprotocol.io — lire les sections *Security Best Practices*, *Authorization*, *Transports*.
- **OWASP Top 10 for LLM Applications** : LLM01 Prompt Injection, LLM06 Excessive Agency, LLM08 Vector/Embedding Weaknesses — owasp.org
- **OWASP Agentic AI — Threats and Mitigations** : taxonomie des menaces agentiques.
- **MITRE ATLAS** : atlas.mitre.org — matrices de tactiques/techniques adverses sur systèmes IA.
- **NIST AI RMF** (+ profil Generative AI) : nist.gov — gouvernance du risque IA.
- **RFC 8707** (Resource Indicators for OAuth 2.0), **OAuth 2.1** (draft consolidé), **DPoP** (RFC 9449) : liaison de jeton et audience.
- **Simon Willison**, travaux sur la « lethal trifecta » et l'injection de prompt : cadre d'analyse repris et étendu au §1.
- **Rapports publics d'éditeurs et de chercheurs** sur les incidents MCP et agentiques (2025-2026) : à citer nominativement et à dater après revérification (§12.2).

* * *

_Ce dossier est une carte de travail : datée, structurée, et explicite sur ce qu'elle ne sait pas. Sa contribution centrale n'est pas un catalogue d'attaques — celles-ci changent à chaque révision de spécification — mais deux outils durables : **le triptyque dangereux** comme filtre d'audit, et **le journal de causalité** comme condition de l'imputabilité. Tant qu'un agent lira du texte que quelqu'un d'autre a écrit, la seule question d'architecture qui compte est : que peut-il faire ensuite ?_
