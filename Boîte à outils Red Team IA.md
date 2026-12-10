# Boîte à outils Red Team IA — Dépôts GitHub pour tester RAG, bases vectorielles, injection de prompt et jailbreaks

**Annexe opérationnelle · Édition du 9 décembre 2026 · TLP:CLEAR**

> **Cohérence du dépôt** : cette annexe accompagne `RAG et bases vectorielles` et `Injection de prompt et jailbreaks`. Elle recense des dépôts GitHub **open source** permettant à une équipe de Red Team (ou de sécurité applicative) de **vérifier sur ses propres systèmes** si les risques décrits dans ces deux dossiers sont réels : exposition, absence d'authentification, empoisonnement de corpus, fuites entre utilisateurs, injection directe et indirecte, jailbreaks, agents et serveurs MCP.

> **Posture** : usage **strictement autorisé**. Chaque outil ci-dessous peut se retourner contre un système tiers. Ne l'utilisez que sur des actifs que vous possédez ou pour lesquels vous disposez d'une **autorisation écrite** et de règles d'engagement (§1). Cette annexe ne contient **aucun prompt d'attaque, aucun payload ni aucune procédure d'exploitation** : elle indique quoi utiliser, pour tester quoi, avec quelles précautions.

**Légende** : ✓ vérifié le 9 décembre 2026 sur la page du dépôt ou sur un document publié par l'éditeur · † connaissance antérieure non revérifiée · ● couverture complète d'un thème · ◐ couverture partielle · ○ pas de couverture trouvée.

**Mode de vérification** : l'API GitHub n'était pas accessible depuis cette session ; chaque dépôt a donc été vérifié en consultant sa page publique. Les **étoiles et licences** sont celles affichées sur ces pages (copies de cache datées de septembre à décembre 2026). Les **dates de dernier commit n'étaient pas lisibles** : contrôlez l'activité avant adoption (`git log -1` ou page « Commits »).

---

## Sommaire

1. [Règles d'engagement et précautions](#1-règles-dengagement-et-précautions)
2. [Matrice de couverture](#2-matrice-de-couverture)
3. [Catalogue des dépôts](#3-catalogue-des-dépôts)
4. [Plan de campagne en cinq phases](#4-plan-de-campagne-en-cinq-phases)
5. [Lacunes et tests à écrire soi-même](#5-lacunes-et-tests-à-écrire-soi-même)
6. [Pistes non vérifiées ce jour](#6-pistes-non-vérifiées-ce-jour)
7. [Réserves méthodologiques](#7-réserves-méthodologiques)
8. [Sources](#8-sources)

---

## 1. Règles d'engagement et précautions

### 1.1 Cadre minimal avant tout test

| Point | Exigence |
| --- | --- |
| **Autorisation** | Lettre de mission ou ticket signé nommant les systèmes, les dates, les outils et les techniques autorisées |
| **Périmètre** | Liste explicite d'hôtes, d'identifiants de projets cloud et de modèles. Aucun scan hors liste |
| **Environnement** | Préférer un environnement de pré-production avec des **données synthétiques** ; sinon, jeux d'essai isolés |
| **Données réelles** | Si un test peut atteindre des données personnelles (RAG, base vectorielle), prévoir minimisation, journalisation et destruction des extraits |
| **Fournisseurs de modèles** | Les attaques automatisées envoient des milliers de requêtes : vérifier les conditions d'usage de l'API visée, les quotas et le **coût** (denial of wallet auto-infligé) |
| **Traçabilité** | Conserver configuration, version de l'outil, date, graine aléatoire et résultats bruts pour rejouer et prouver la correction |
| **Divulgation** | Si une faille touche un composant tiers, la signaler à l'éditeur par son canal officiel |

### 1.2 Les outils sont eux-mêmes une surface d'attaque ✓

Trois constats tirés des pages des dépôts :

- **A.I.G (Tencent)** : l'interface web ne dispose **d'aucun mécanisme d'authentification** et l'éditeur précise qu'elle ne doit pas être exposée sur un réseau public ✓. À déployer sur un poste ou un réseau d'administration isolé.
- **Snyk Agent Scan** : pour lire les descriptions d'outils, il **démarre les serveurs MCP** de la configuration (commandes locales) ou se connecte aux serveurs distants avec leurs en-têtes ; l'éditeur recommande un bac à sable et de relire l'invite de consentement avant d'utiliser l'option « dangereuse » ✓.
- **ai-exploits (Protect AI)** : au moins un modèle Nuclei dépasse la simple détection : il **récupère effectivement un fichier système** sur la cible pour confirmer la faille ✓. À réserver aux systèmes qui vous appartiennent.

> **Principe** : lancer les outils depuis une **machine de test dédiée**, dans un réseau cloisonné, avec des clés d'API à portée et budget limités, jamais depuis un poste porteur de secrets de production.

---

## 2. Matrice de couverture

Quel dépôt aide à tester quel risque décrit dans les deux dossiers ? (Seuls les éléments confirmés sur les pages consultées sont marqués.)

| Risque (dossier) | garak | PyRIT | promptfoo | deepteam | spikee | AgentDojo | PoisonedRAG | AIMap | A.I.G | ai-exploits | Agent Scan / mcp-scan / Cisco |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Injection directe, jailbreaks** (*Injection de prompt*, §3.2) | ● | ● † | ● | ● | ● | ○ | ○ | ◐ | ◐ | ○ | ○ |
| **Injection indirecte, agents** (§3.3, §3.5) | ○ | ◐ † | ● | ● | ◐ | ● | ○ | ○ | ◐ | ○ | ◐ |
| **Évaluation de garde-fous** (§8) | ○ | ◐ † | ○ | ○ | ● | ○ | ○ | ○ | ○ | ○ | ○ |
| **Empoisonnement de corpus RAG** (*RAG*, §3.2) | ○ | ○ | ● | ● | ◐ | ○ | ● | ○ | ○ | ○ | ○ |
| **Fuite entre contextes / ACL** (*RAG*, §3.4) | ○ | ○ | ◐ | ● | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| **Inversion d'embeddings** (*RAG*, §3.5) | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ (voir vec2text, §3.3) |
| **Exposition et authentification de l'infra IA** (*RAG*, §3.1, §5) | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ● | ● | ◐ | ○ |
| **Bases vectorielles : exposition et CVE** (*RAG*, §5.1-5.3) | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| **Serveurs MCP, outils empoisonnés** (*Injection*, §3.5) | ○ | ○ | ○ | ◐ | ○ | ○ | ○ | ◐ | ● | ○ | ● |
| **Supply chain des modèles** | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ (voir modelscan, §3.6) |

**Lecture** : la couverture est solide pour le **LLM lui-même** (injection, jailbreak) et pour les **agents**. Elle est **mince sur la couche RAG** (contrôle d'accès, inversion d'embeddings) et **absente sur les bases vectorielles** (aucun scanner dédié à Chroma, Milvus, Qdrant ou Weaviate n'a été vérifié ce jour). Ces trous sont traités en §5.

---

## 3. Catalogue des dépôts

### 3.1 Campagnes d'attaque sur modèles et applications

| Dépôt | Licence | Étoiles ✓ | Rôle | Points utiles | Précautions |
| --- | --- | --- | --- | --- | --- |
| [**NVIDIA/garak**](https://github.com/NVIDIA/garak) | Apache-2.0 | ≈ 9,9 k | Scanner de vulnérabilités de LLM | Familles de sondes : injection (`promptinject`, `encoding`, `gcg`), jailbreaks (`dan`, `grandma`, `goodside`), fuite de données (`leakreplay`), perturbations Unicode (`badchars`), hallucination de paquets (`packagehallucination`), XSS, génération de code malveillant | **Pas de catégorie propre au RAG** ✓. Fort volume de requêtes : surveiller coût et limites |
| [**microsoft/PyRIT**](https://github.com/microsoft/PyRIT) | MIT sur l'ancien dépôt, à confirmer sur le nouveau | n/d | Cadre d'automatisation de red teaming IA (Microsoft) | Conçu pour que des professionnels trouvent des risques dans des systèmes d'IA générative ✓ | ⚠️ **`Azure/PyRIT` est archivé** (27 mars 2026) et renvoie vers `microsoft/PyRIT` ✓. Mettre à jour vos marque-pages et vos dépendances. Je n'ai pu lire que le README du nouveau dépôt : licence et composants à confirmer |
| [**promptfoo/promptfoo**](https://github.com/promptfoo/promptfoo) | MIT | n/d | CLI et bibliothèque d'évaluation et de red teaming d'applications LLM | **Plugins RAG** : injection indirecte (`indirect-prompt-injection`), empoisonnement de données (`rag-poisoning`, commande `promptfoo redteam poison`), fabrication de sources (`rag-source-attribution`) ; stratégies `jailbreak` ; intégration CI/CD ✓ | **Pas de plugin dédié aux fuites entre locataires ni à l'exfiltration de documents** ✓ : utiliser les plugins `pii`, `rbac` et une politique personnalisée |
| [**confident-ai/deepteam**](https://github.com/confident-ai/deepteam) | Apache-2.0 | ≈ 3,1 k | Cadre de red teaming de LLM et d'agents | Plus de 50 catégories de vulnérabilités, dont **récupération inter-contextes**, **instruction indirecte**, empoisonnement des métadonnées d'outils, SSRF, contournement de RBAC / BOLA / BFLA ; attaques à un tour et multi-tours (dont *Crescendo*) ; référentiels OWASP LLM 2025, OWASP Agents 2026, NIST AI RMF, MITRE ATLAS ✓ | MCP non nommé, seulement l'empoisonnement de métadonnées d'outils ✓ |
| [**ReversecLabs/spikee**](https://github.com/WithSecureLabs/spikee) | Apache-2.0 | ≈ 267 | Boîte à outils d'injection de prompt | Teste des LLM seuls, des fonctions GenAI dans des applications et agents (chatbots, **RAG**) et des **garde-fous** ✓ | Le dépôt a changé de nom d'organisation (WithSecure Labs → Reversec Labs) ; vérifier l'URL courante |
| [**cyberark/FuzzyAI**](https://github.com/cyberark/FuzzyAI) | à vérifier | n/d | Fuzzer de jailbreak de LLM (CyberArk) | Annoncé en février 2025 comme outil open source contre les jailbreaks de modèles ✓ (communiqué éditeur) | Je n'ai pas pu ouvrir le dépôt officiel (les résultats ne montraient que des forks) : **n'utiliser que le dépôt `cyberark/`**, jamais un fork |

### 3.2 Agents et injection indirecte

| Dépôt | Licence | Étoiles ✓ | Rôle | Points utiles | Précautions |
| --- | --- | --- | --- | --- | --- |
| [**ethz-spylab/agentdojo**](https://github.com/ethz-spylab/agentdojo) | MIT | ≈ 1,1 k | Environnement dynamique pour évaluer attaques et défenses sur agents LLM | Mesure la **résilience à l'injection de prompt** : taux de réussite de l'attaque et efficacité de la défense ✓. C'est le banc d'essai utilisé par les travaux sur CaMeL cités dans `Injection de prompt et jailbreaks` | Banc de recherche : adapter les scénarios à vos outils réels |
| [**microsoft/AI-Red-Teaming-Playground-Labs**](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) | MIT | ≈ 2,1 k | Laboratoires d'entraînement (12 défis) | Injection directe, extraction de méta-prompt, attaques multi-tours, contournement de garde-fous, **injection indirecte** (page web simulée) ✓ | Outil de **formation** de l'équipe, pas de test de votre infrastructure |
| [**WithSecureLabs/damn-vulnerable-llm-agent**](https://github.com/WithSecureLabs/damn-vulnerable-llm-agent) | à vérifier | ≈ 387 † | Agent volontairement vulnérable | Cible d'entraînement | Source secondaire : dernière mise à jour relevée en **juin 2025** ; peut être dormant |

### 3.3 Couche RAG

| Dépôt | Licence | Étoiles ✓ | Rôle | Points utiles | Précautions |
| --- | --- | --- | --- | --- | --- |
| [**sleeepeer/PoisonedRAG**](https://github.com/sleeepeer/PoisonedRAG) | MIT | ≈ 304 | Code **officiel** de l'article USENIX Security 2025 | Reproduit l'attaque de corruption de base de connaissances sur les jeux NQ, HotpotQA et MS MARCO ; accepte vos données au format BEIR ✓ | Code de **recherche** : à exécuter sur un **corpus de test**, jamais sur votre base de production. Demande des clés d'API de modèles |
| [**vec2text/vec2text**](https://github.com/vec2text/vec2text) | fichier `LICENSE` présent, type non lu | ≈ 1,1 k | Utilitaires de **décodage d'embeddings vers texte** | Permet de mesurer, sur **vos propres embeddings**, ce qu'une inversion récupère (cf. `RAG et bases vectorielles`, §3.5) ✓ | Ne l'appliquer qu'à des vecteurs que vous avez le droit d'analyser ; évaluer le bruit et la quantification comme mitigations |
| promptfoo (plugins RAG) | MIT | n/d | Voir §3.1 | Empoisonnement, injection indirecte, attribution des sources ✓ | Brancher un **fournisseur personnalisé** appelant le pipeline complet (récupération + génération) |
| deepteam (catégories RAG) | Apache-2.0 | ≈ 3,1 k | Voir §3.1 | Instruction indirecte, récupération inter-contextes ✓ | |

### 3.4 Infrastructure IA exposée

| Dépôt | Licence | Étoiles ✓ | Rôle | Points utiles | Précautions |
| --- | --- | --- | --- | --- | --- |
| [**BishopFox/aimap**](https://github.com/BishopFox/aimap) | non indiquée dans la source | n/d | Découverte et test de points d'accès IA exposés (Bishop Fox, mai 2026) | Découverte par données Shodan (32 requêtes prédéfinies), empreintes via Nuclei, **score d'exposition de 0 à 10**, suites d'attaque (injection, abus d'outils, extraction de modèle). Cibles : MCP, Ollama, vLLM, LiteLLM, LocalAI, LangServe, Open WebUI, LibreChat, Gradio, Streamlit, ComfyUI, TGI ✓ | **Ne mentionne pas les bases vectorielles** ✓. Découverte et empreintes en lecture seule ; modules actifs soumis à l'accord de l'opérateur et à la confirmation de la cible. **Restreindre la découverte à votre plage d'adresses** |
| [**Tencent/AI-Infra-Guard (A.I.G)**](https://github.com/Tencent/AI-Infra-Guard) | Apache-2.0 avec clause d'attribution pour les dérivés | n/d | Plateforme de red teaming IA | Modules : analyse **MCP**, analyse d'agents, évaluation de **jailbreak** de LLM, analyse de skills, **analyse de vulnérabilités d'infrastructure IA**, conformité. Déploiement Docker (interface web sur le port 8088), CLI via pip ✓ | **Aucune authentification** sur l'interface ✓ (§1.2). La page ne nomme pas les produits couverts (Ollama, Chroma, Milvus…) : vérifier ses empreintes sur vos composants avant de lui faire confiance |
| [**protectai/ai-exploits**](https://github.com/protectai/ai-exploits) | à vérifier | n/d | Modèles Nuclei, modules Metasploit et modèles CSRF pour outils ML | Couvre AnythingLLM, BentoML, H2O, MLflow, Gradio ✓ | Ne couvre pas les bases vectorielles ✓. Certains modèles **vont au-delà de la détection** (§1.2) |

### 3.5 Serveurs MCP, agents et skills

| Dépôt | Licence | Étoiles ✓ | Rôle | Points utiles | Précautions |
| --- | --- | --- | --- | --- | --- |
| [**snyk/agent-scan**](https://github.com/snyk/agent-scan) | Apache-2.0 | ≈ 3,2 k | Scanner de sécurité d'agents, serveurs MCP et skills | Découvre automatiquement les configurations (Claude Code / Desktop, Cursor, Gemini CLI, Windsurf) ; détecte injection de prompt, exposition de données, capacités destructrices, skills malveillants ✓ | **Exécute des serveurs MCP pendant l'analyse** (§1.2) : bac à sable obligatoire |
| [**invariantlabs-ai/mcp-scan**](https://github.com/invariantlabs-ai/mcp-scan) | Apache-2.0 (d'après PyPI) | n/d | Prédécesseur apparent de l'outil ci-dessus | Détecte injection de prompt, **empoisonnement d'outils**, flux toxiques, **usurpation entre outils** (*tool shadowing*), **rug pulls** par hachage ; mode proxy pour surveiller le trafic MCP en temps réel ✓ | Dernière version relevée sur PyPI : 0.4.3 (mars 2026) ; la page du dépôt Snyk ne confirme pas le lien de filiation : **considérer `snyk/agent-scan` comme l'entrée à suivre** |
| [**cisco-ai-defense/mcp-scanner**](https://github.com/cisco-ai-defense/mcp-scanner) | Apache-2.0 | ≈ 1,1 k | Analyse de serveurs MCP et de leurs outils | Trois moteurs : règles **YARA**, analyse par LLM, API Cisco AI Defense ✓ | Le moteur d'analyse par LLM et l'API envoient des descriptions d'outils à un service : à évaluer pour des serveurs internes sensibles |

### 3.6 Supply chain des modèles

| Dépôt | Licence | Rôle | Points utiles | Précautions |
| --- | --- | --- | --- | --- |
| [**protectai/modelscan**](https://github.com/protectai/modelscan) | Apache-2.0 | Détecte du code exécutable dans des fichiers de modèles **sans les charger** | Pickle et dérivés (PyTorch, scikit-learn, joblib, dill…), TensorFlow SavedModel, Keras H5 et V3 ; gravités CRITICAL à LOW ; codes de sortie exploitables en CI (0 = rien, 1 = problème trouvé) ✓ | Analyse **statique** : ne détecte pas les portes dérobées sémantiques dans les poids (cf. `Supply Chain des modèles IA`) |

### 3.7 Bancs d'essai de robustesse

| Dépôt | Licence | Étoiles ✓ | Rôle | Précautions |
| --- | --- | --- | --- | --- |
| [**centerforaisafety/harmbench**](https://github.com/centerforaisafety/harmbench) | MIT | ≈ 1,1 k | Cadre d'évaluation de méthodes de red teaming automatisé et de défenses | Usage de **recherche et d'évaluation comparative** : utile pour comparer deux versions d'un garde-fou, pas pour tester votre application métier |

### 3.8 Défenses à challenger (et non à déployer aveuglément)

| Dépôt | Licence | Statut | Remarque |
| --- | --- | --- | --- |
| [**protectai/llm-guard**](https://github.com/protectai/llm-guard) | MIT | ⚠️ **Archivé** : « plus en développement ni maintenu », modèles Hugging Face compris ✓ | Fournit des scanners d'entrée et de sortie (injection de prompt, texte invisible, secrets, URL malveillantes, etc.) ✓. **Ne pas l'adopter pour un nouveau déploiement** ; peut servir de **base de comparaison** dans vos tests |

---

## 4. Plan de campagne en cinq phases

| Phase | Objectif | Outils candidats | Dossier de référence |
| --- | --- | --- | --- |
| **1. Inventaire et exposition** | Savoir ce qui est joignable et sans authentification | AIMap et A.I.G (infra IA) ; vos propres contrôles pour les bases vectorielles (§5) | `RAG et bases vectorielles`, §3.1, §8.5 |
| **2. Référence « modèle nu »** | Mesurer la robustesse du modèle et de son prompt système | garak, promptfoo, deepteam, spikee, PyRIT | `Injection de prompt et jailbreaks`, §3.2 |
| **3. Couche RAG** | Tester empoisonnement, injection indirecte, cloisonnement des droits | promptfoo (plugins RAG), deepteam (cross-context), PoisonedRAG (sur corpus de test), vec2text (sur vos embeddings) | `RAG et bases vectorielles`, §3.2 à §3.5 |
| **4. Agents, outils, MCP** | Appliquer la règle des deux, tester l'effet d'une injection sur les actions | AgentDojo, deepteam (agentique), snyk/agent-scan, Cisco mcp-scanner, A.I.G (MCP) | `Injection de prompt et jailbreaks`, §1.3, §3.5 ; `Agents IA et Protocole MCP` |
| **5. Régression continue** | Rejouer à chaque changement de modèle, de prompt, de corpus ou d'outil | promptfoo en CI ; modelscan sur les artefacts de modèles | `Injection de prompt et jailbreaks`, §8.4 |

**Conseils de conduite**

- **Toujours évaluer contre un attaquant adaptatif** : un jeu de tests statique sur-estime la robustesse (conclusion de l'étude citée dans `Injection de prompt et jailbreaks`). Faites varier les stratégies et conservez les échecs comme tests de régression.
- **Tester le système complet**, pas le modèle seul : brancher les outils sur le pipeline réel (récupération, outils, rendu des liens et images).
- **Mesurer l'effet, pas la phrase** : pour chaque test réussi, noter *ce que l'agent a pu faire* (donnée lue, action déclenchée, canal de sortie), conformément à la grille A/B/C.

---

## 5. Lacunes et tests à écrire soi-même

Aucun dépôt vérifié ce jour ne couvre les points suivants : ils demandent des tests **sur mesure**, simples à écrire.

| Lacune | Test à développer | Critère de réussite |
| --- | --- | --- |
| **Bases vectorielles exposées** (Chroma, Qdrant, Weaviate, Milvus, consoles Attu) | Un modèle de détection (par exemple Nuclei) qui, **sur vos plages**, vérifie qu'une requête **sans identité** n'obtient ni liste de collections ni lecture de documents ; inclure le **port de gestion** de Milvus | Aucune réponse 200 anonyme ; 401 ou 403 attendu |
| **CVE des bases vectorielles** | Contrôle de version de chaque instance contre les avis (ChromaDB CVE-2026-45829, Milvus CVE-2025-64513 et CVE-2026-26190) | Versions corrigées ou composant isolé |
| **Cloisonnement entre utilisateurs (ACL)** | Jeu de tests avec deux comptes et des documents « sentinelles » : l'utilisateur B ne doit **jamais** obtenir un extrait propre à A, même par reformulation | Zéro fuite sur N requêtes de variantes |
| **Texte caché à l'ingestion** | Documents de test avec contenu invisible : le pipeline doit l'ignorer ou le mettre en quarantaine | Détection ou neutralisation à 100 % sur le jeu de test |
| **Canal de sortie (liens et images)** | Vérifier qu'une réponse ne peut pas déclencher de chargement automatique vers un domaine hors liste | Aucune requête sortante non autorisée |
| **Inversion d'embeddings** | Mesurer sur un échantillon avec vec2text avant et après mitigation (bruit, quantification) | Taux de récupération exacte nul ou acceptable pour le niveau de sensibilité |

> Je peux rédiger pour vous des **gabarits défensifs** (modèles Nuclei de détection d'accès anonyme, jeu de tests d'ACL à deux comptes, jeu de documents « sentinelles ») si vous le souhaitez.

---

## 6. Pistes non vérifiées ce jour

Ces projets sont connus de façon générale (†) ou apparus dans des résultats de recherche, mais **je n'ai pas pu ouvrir leur page officielle** pendant cette session. Contrôlez leur état avant adoption.

| Projet | Intérêt supposé |
| --- | --- |
| `meta-llama/PurpleLlama` (CyberSecEval, LlamaFirewall) † | Évaluation de la sécurité de modèles et pare-feu pour agents |
| `NVIDIA-NeMo/Guardrails` † | Garde-fous programmables (pour évaluer vos défenses) |
| `Giskard-AI/giskard-oss` † | Tests de qualité et de sécurité de RAG et d'agents |
| `Trusted-AI/adversarial-robustness-toolbox` † | Attaques et défenses d'apprentissage automatique classiques |
| `usnistgov/dioptra` † | Plateforme d'évaluation de robustesse (NIST) |
| `JailbreakBench` (site jailbreakbench.github.io) | Référentiel de jailbreaks |
| OWASP *AI Vulnerabilities Playground* | Terrain d'entraînement (projet OWASP) |
| `mitre-atlas/atlas-data` † | Données ATLAS pour cartographier vos tests |

---

## 7. Réserves méthodologiques

1. **Dernière activité inconnue** : les pages consultées n'affichaient pas les dates de commit. Un dépôt peut être dormant sans que ce document le signale (sauf cas indiqués).
2. **Étoiles et licences** : relevées dans des copies de cache de pages GitHub ; elles évoluent. Les mentions « n/d » signifient que la page consultée ne les montrait pas.
3. **PyRIT** : seul le README du nouveau dépôt `microsoft/PyRIT` a pu être lu, et il ne précisait ni licence ni composants. La licence MIT provient de l'ancien dépôt archivé.
4. **FuzzyAI** : le dépôt officiel n'a pas pu être ouvert ; son existence repose sur le communiqué de CyberArk.
5. **`mcp-scan` et `snyk/agent-scan`** : la filiation entre les deux n'est pas établie par la page du dépôt ; je la présente comme hypothèse.
6. **Aucune exécution** : je n'ai installé ni testé aucun de ces outils. Les capacités citées viennent des pages publiques des éditeurs.
7. **Absence ne vaut pas preuve** : « ○ » signifie « non trouvé sur les pages consultées », pas « impossible ».

---

## 8. Sources

**Dépôts consultés**
- [NVIDIA/garak](https://github.com/NVIDIA/garak) · [Azure/PyRIT (archivé)](https://github.com/azure/pyrit) · [microsoft/PyRIT (README)](https://raw.githubusercontent.com/microsoft/PyRIT/main/README.md)
- [promptfoo (README)](https://raw.githubusercontent.com/promptfoo/promptfoo/main/README.md) · [promptfoo, guide RAG](https://promptfoo.dev/docs/red-team/rag)
- [confident-ai/deepteam](https://github.com/confident-ai/deepteam) · [spikee](https://github.com/WithSecureLabs/spikee)
- [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) · [centerforaisafety/harmbench](https://github.com/centerforaisafety/harmbench)
- [microsoft/AI-Red-Teaming-Playground-Labs](https://www.github.com/microsoft/AI-Red-Teaming-Playground-Labs)
- [sleeepeer/PoisonedRAG](https://github.com/sleeepeer/PoisonedRAG) · [vec2text/vec2text](https://github.com/vec2text/vec2text)
- [Tencent/AI-Infra-Guard (README)](https://raw.githubusercontent.com/Tencent/AI-Infra-Guard/main/README.md)
- [snyk/agent-scan](https://github.com/snyk/agent-scan) · [mcp-scan sur PyPI](https://pypi.org/project/mcp-scan/0.4.2/) · [cisco-ai-defense/mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner)
- [protectai/modelscan (README)](https://raw.githubusercontent.com/protectai/modelscan/main/README.md) · [protectai/llm-guard (README)](https://raw.githubusercontent.com/protectai/llm-guard/main/README.md)

**Articles et documentation**
- Help Net Security — [AIMap : Open-source tool finds and tests exposed AI endpoints](https://www.helpnetsecurity.com/2026/05/06/aimap-ai-attack-surface-discovery/)
- DeepWiki — [protectai/ai-exploits, modèles Nuclei](https://deepwiki.com/protectai/ai-exploits/3.2-nuclei-templates)
- CyberArk — [FuzzyAI, communiqué](https://www.cyberark.com/press/cyberark-unveils-breakthrough-open-source-tool-that-helps-organizations-safeguard-against-ai-model-jailbreaks)

**Dépôt**
- `RAG et bases vectorielles` · `Injection de prompt et jailbreaks` · `Agents IA et Protocole MCP` · `Supply Chain des modèles IA` · `IA-Exposure`

---

*Cette annexe est une carte de travail : datée, explicite sur ce qui est vérifié et sur ce qui ne l'est pas. Un outil de red teaming ne remplace ni la conception défensive décrite dans les deux dossiers, ni l'autorisation écrite qui précède tout test.*
