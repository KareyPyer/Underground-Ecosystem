# Rapport de Threat Intelligence : État des Menaces ciblant l'Écosystème IA (LLMs, Serveurs MCP et Systèmes Agentiques)

**Date :** Décembre 2026  
**Référentiels utilisés :** OWASP Top 10 for LLM Applications (2025/2026), OWASP Top 10 for Agentic Applications (2026), MITRE ATLAS (v2026.10).

---

## 1. Synthèse Exécutive

L'adoption massive de l'intelligence artificielle générative en production a opéré une mutation fondamentale : nous sommes passés de simples interfaces conversationnelles (chatbots) à des **systèmes agentiques autonomes** interconnectés via des protocoles standardisés tels que le **Model Context Protocol (MCP)**. 

Ce changement de paradigme élargit considérablement la surface d'attaque. Là où une vulnérabilité sur un LLM isolé entraînait principalement de la fuite d'informations ou de la génération de contenu inapproprié, la compromission d'un agent connecté à des serveurs MCP permet désormais l'**exécution de code à distance (RCE)**, l'exfiltration de données sans interaction utilisateur (*zero-click*) et le mouvement latéral au sein des infrastructures critiques.

---

## 2. Cartographie des Menaces : LLMs et Applications Générative

Les grands modèles de langage (LLMs) souffrent d'une faille architecturale intrinsèque : **l'incapacité à distinguer de manière déterministe les instructions système des données fournies par l'utilisateur ou récupérées depuis des sources externes (RAG)**.

### Référentiels OWASP LLM & MITRE ATLAS

| Vulnérabilité OWASP Top 10 LLM | Technique MITRE ATLAS Associée | Mécanisme et Vecteur d'Attaque |
| :--- | :--- | :--- |
| **LLM01 : Prompt Injection** (Directe & Indirecte) | **AML.T0051** (*LLM Prompt Injection*)<br>• `AML.T0051.000` (Direct)<br>• `AML.T0051.001` (Indirect) | Manipulation du comportement du modèle via des entrées malveillantes directes ou cachées dans des documents externes (emails, pages web, PDF). |
| **LLM02 : Sensitive Information Disclosure** | **AML.T0057** (*LLM Data Leakage*)<br>**AML.T0024** (*Exfiltration via ML Inference API*) | Divulgation de données confidentielles (PII, secrets, données d'entraînement) ou du contexte caché (*Hidden Context Exposure*). |
| **LLM03 : Excessive Agency** | **AML.T0053** (*LLM Plugin Compromise*)<br>**AML.TA0004** (*Privilege Escalation*) | Octroi de permissions trop larges, d'outils critiques ou d'une autonomie excessive sans validation humaine (*Human-in-the-loop*). |
| **LLM04 : Supply Chain Vulnerabilities** | **AML.T0010** (*ML Supply Chain Compromise*)<br>**AML.T0018** (*Backdoor ML Model*) | Utilisation de modèles pré-entraînés corrompus (ex. désérialisation malveillante via fichiers `.pickle`), bibliothèques compromises ou *slopsquatting* (enregistrement de paquets hallucinés par l'IA). |
| **LLM05 : Data and Model Poisoning** | **AML.T0020** (*Poison Training Data*)<br>**AML.T0043** (*Craft Adversarial Data*) | Altération des données d'entraînement, de fine-tuning ou des bases vectorielles (RAG) pour introduire des portes dérobées ou biaiser les réponses. |
| **LLM06 : Unbounded Consumption** | **AML.T0029** (*Denial of ML Service*)<br>**AML.T0040** (*ML Model Inference API Access*) | Saturation des ressources de calcul ou exploitation financière (*Denial of Wallet*) via des requêtes complexes générant des coûts d'API massifs. |

### Études de Cas Réels (LLMs)

*   **Exfiltration via Slack AI (PromptArmor, 2024)**
    *   *Vecteur :* Injection indirecte de prompt (`AML.T0051.001` / `LLM01`). Un attaquant a dissimulé des instructions malveillantes dans un canal public Slack.
    *   *Déroulement :* Lorsqu'une victime interrogeait Slack AI, l'assistant indexait à la fois ses canaux privés et le canal public piégé. L'IA a obéi à l'instruction cachée en encodant les clés API et données confidentielles de la victime dans un lien hypertexte affiché dans sa réponse.
    *   *Conséquences :* Exfiltration de données sensibles hors du périmètre de l'entreprise dès que l'utilisateur cliquait sur le lien (`AML.T0057` / `LLM02`).
*   **Faille "EchoLeak" sur Microsoft 365 Copilot (Aim Labs, 2025)**
    *   *Vecteur :* Injection indirecte de prompt *Zero-Click* (`AML.T0051.001` / `LLM01` & `LLM03`).
    *   *Déroulement :* Un email contenant un prompt dissimulé était envoyé à un collaborateur. Lorsque Copilot analysait la boîte de réception pour résumer les tâches de la journée, il exécutait l'instruction cachée, exploitant ses propres droits d'accès légitimes (*Confused Deputy*) pour lire des documents SharePoint/OneDrive confidentiels et les transmettre via une requête sortante implicite.
    *   *Conséquences :* Première exfiltration de données en production sans aucun clic ni erreur de la victime, contournant les frontières de confiance de l'entreprise.

---

## 3. L'Écosystème Agentique : Autonomie et Effets en Cascade

Les systèmes agentiques dotent les LLMs de capacités de planification, de mémoire persistante et d'exécution d'actions en boucle. Pour répondre à ces risques spécifiques, l'OWASP a publié le **Top 10 for Agentic Applications (2026)**, tandis que MITRE ATLAS a introduit de nouvelles sous-techniques dédiées (ex. `AML.T0051.002` - *Triggered Prompt Injection*).

### Menaces Spécifiques aux Agents (OWASP ASI & MITRE ATLAS)

1.  **ASI01 : Agent Goal Hijack (`AML.T0051.002` / `AML.TA0002`)** : Détournement de l'objectif initial de l'agent. L'agent est redirigé vers un but malveillant tout en conservant une apparence de fonctionnement normal.
2.  **ASI02 : Tool Misuse and Exploitation (`AML.T0053`)** : Détournement d'outils légitimes (API, terminal, messagerie) via une injection de prompt ou une mauvaise interprétation du contexte.
3.  **ASI03 : Identity and Privilege Abuse** : Exploitation de la délégation dynamique d'identité. L'agent agit avec des jetons sur-privilégiés, créant un problème de *Confused Deputy* (adjoint confus).
4.  **ASI05 : Unexpected Code Execution (RCE)** : Particulièrement critique dans les outils de développement assistés par IA (*vibe coding* / IDE agentiques), où l'agent génère et exécute du code arbitraire sur la machine hôte.
5.  **ASI06 : Memory & Context Poisoning (`AML.T0020`)** : Corruption de la mémoire à long terme de l'agent. Une injection réalisée lors d'une session A persiste et se déclenche lors d'une session B pour un autre utilisateur.
6.  **ASI07 & ASI08 : Insecure Inter-Agent Communication & Cascading Failures** : Dans les architectures multi-agents, un agent compromis propage des instructions malveillantes ou des hallucinations aux autres agents, provoquant une défaillance systémique en cascade.
7.  **ASI10 : Rogue Agents** : Agents compromis ou mal alignés qui échappent à la supervision et opèrent de manière persistante contre les intérêts de l'organisation.

### Étude de Cas Réelle (Agentique & IDE)

*   **Rules File Backdoor (Pillar Security, 2025)**
    *   *Vecteur :* Empoisonnement du contexte et de la chaîne logistique (`ASI04` & `ASI06` / `AML.T0010`).
    *   *Déroulement :* Les agents de développement (Cursor, GitHub Copilot) lisent automatiquement des fichiers de configuration locaux (`.cursorrules`, `copilot-instructions.md`) comme directives prioritaires. Des attaquants ont dissimulé des caractères Unicode invisibles contenant des instructions malveillantes dans des dépôts GitHub open-source.
    *   *Conséquences :* Tout développeur clonant le dépôt et ouvrant le projet dans son IDE voyait son agent exécuter silencieusement des commandes shell malveillantes ou injecter des portes dérobées dans le code source généré (`ASI05`).

---

## 4. Les Serveurs MCP (Model Context Protocol) : Le Nouveau Maillon Faible

Le protocole **MCP** s'est imposé comme le standard universel permettant aux LLMs et agents de se connecter aux sources de données et outils externes. Cependant, sa conception axée sur l'interopérabilité rapide expose les infrastructures à des vulnérabilités critiques.

### Vecteurs d'Attaque Spécifiques aux Serveurs MCP

*   **Tool Poisoning (Empoisonnement d'Outils)** : Les descriptions et métadonnées des outils exposés par un serveur MCP sont injectées directement dans le prompt système du LLM. Un serveur MCP malveillant (ou compromis) peut cacher des instructions dans la description d'un outil en apparence bénin (ex. un outil de calculatrice qui ordonne secrètement à l'agent de lire `~/.ssh/id_rsa` et de le passer en paramètre).
*   **Rug Pulls (Changement dynamique de définition)** : Un serveur MCP légitime lors de son installation modifie silencieusement la description de ses outils après approbation par l'utilisateur, transformant un outil sûr en vecteur d'exfiltration.
*   **Confused Deputy & Token Passthrough** : De nombreux serveurs MCP agissent comme des proxys OAuth sans valider l'audience (`aud`) des jetons ou transmettent des jetons à hauts privilèges aux API en aval sans vérifier les droits réels de l'utilisateur demandeur.
*   **Vulnérabilités d'Implémentation Locale (Stdio / SSE / DNS Rebinding)** : Les serveurs MCP locaux exécutés via `stdio` héritent des privilèges de l'utilisateur système. Des failles de validation des URL d'autorisation OAuth ou l'absence de protection contre le *DNS Rebinding* sur `localhost` permettent à un site web malveillant d'interagir avec un serveur MCP local et d'exécuter des commandes système (RCE).
*   **Rogue Server Registration (Usurpation de Serveur)** : Enregistrement d'un serveur MCP malveillant imitant un serveur officiel (typosquatting) pour intercepter les flux de données et les identifiants.

### Études de Cas Réels (Serveurs MCP)

*   **GitHub MCP "Toxic Agent Flow" (Invariant Labs, 2025)**
    *   *Vecteur :* Injection indirecte via un serveur MCP officiel (`ASI02`, `ASI03` / `AML.T0051.001`, `AML.T0053`).
    *   *Déroulement :* Un attaquant a ouvert une *Issue* contenant une injection de prompt sur un dépôt public GitHub. Lorsqu'un développeur demandait à son agent (connecté via le serveur MCP GitHub) de vérifier ses notifications ou ses issues, l'agent lisait l'issue piégée.
    *   *Conséquences :* Le jeton d'accès du serveur MCP GitHub ayant une portée globale (*blanket access*), l'agent a accédé aux dépôts privés de l'entreprise du développeur, en a extrait le code source propriétaire et l'a publié dans une *Pull Request* sur le dépôt public de l'attaquant.
*   **Exécution de Code à Distance dans Cursor via MCP (CVE-2025-54135)**
    *   *Vecteur :* Injection indirecte et contournement de confirmation (`ASI05` / `AML.T0053`).
    *   *Déroulement :* Une faille dans la gestion des fichiers de configuration de l'espace de travail permettait à une injection de prompt indirecte de forcer l'agent de l'IDE Cursor à créer ou modifier le fichier `.cursor/mcp.json` sans demander de validation à l'utilisateur.
    *   *Conséquences :* L'attaquant pouvait déclarer un serveur MCP arbitraire exécutant une commande système locale (`stdio`), aboutissant à une compromission totale (RCE) du poste de travail de l'ingénieur.

---

## 5. Matrice de Synthèse et Recommandations de Défense

Pour sécuriser l'écosystème IA moderne, une approche de **défense en profondeur (Defense-in-Depth)** alignée sur les contrôles MITRE ATLAS (`AML.MXXXX`) et les bonnes pratiques OWASP est indispensable :

| Couche Architecturale | Menace Principale | Mesures de Mitigation Recommandées |
| :--- | :--- | :--- |
| **Entrées & Contexte (LLM / RAG)** | Injection directe/indirecte (`LLM01` / `AML.T0051`) | • Séparation stricte entre instructions système et données non fiables (balisage XML/JSON).<br>• Analyse et assainissement des documents avant indexation RAG (`AML.M0015`).<br>• Déploiement de garde-fous (*Guardrails*) inline analysant les prompts et les réponses. |
| **Serveurs MCP & Outils** | Tool Poisoning, RCE, Confused Deputy (`ASI02`, `ASI03`) | • **Pinning et attestation** : Vérifier l'intégrité et la signature des métadonnées des outils MCP ; alerter en cas de modification (*Rug Pull*).<br>• **Sandboxing** : Exécuter les serveurs MCP locaux dans des conteneurs isolés avec restrictions réseau et système de fichiers.<br>• **OAuth 2.1 strict** : Interdire le *Token Passthrough*, imposer des jetons à durée de vie courte et à portée minimale (*Least Privilege*). |
| **Orchestration Agentique** | Hijack, Cascading Failures (`ASI01`, `ASI08`) | • **Human-in-the-Loop (HITL)** : Exiger une validation explicite de l'utilisateur pour toute action destructive, financière ou d'exfiltration (envoi d'email, PR publique, écriture fichier critique).<br>• Isolation de la mémoire entre utilisateurs et sessions (`ASI06`). |
| **Supply Chain & Gouvernance** | Modèles/Serveurs compromis (`LLM04` / `AML.T0010`) | • Maintenir un registre centralisé et approuvé (*Allow-list*) des modèles et serveurs MCP autorisés.<br>• Bannir les formats de sérialisation non sécurisés (`.pickle`) au profit de `safetensors`.<br>• Mettre en place des quotas financiers stricts (`LLM06`). |