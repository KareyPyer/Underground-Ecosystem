# RAG et bases vectorielles — Empoisonnement, fuites, exposition et investigation

**Dossier technique défensif · Édition du 9 décembre 2026 · TLP:CLEAR**

> **Cohérence du dépôt** : ce document complète `IA-Exposure` (cartographie de l'exposition réseau), `Complements sur moteurs de recherche OSiNT` (requêtes Shodan / Censys), `Agents IA et Protocole MCP` (chaîne de confiance agentique), `Supply Chain des modèles IA` (artefacts et registres) et `Shadow AI et fuites de données`. Il se concentre sur la **couche de récupération** des systèmes IA : corpus, pipeline d'ingestion, modèle d'embedding, base vectorielle, assemblage du contexte.

> **Posture** : analyse d'architecte et d'investigateur, orientée détection, preuve et durcissement. Les mécanismes d'attaque sont décrits au niveau nécessaire pour concevoir des défenses et mener une enquête. **Aucun payload d'empoisonnement, aucun exploit fonctionnel, aucune procédure d'accès non autorisé n'est fourni.** Les extraits de code et de règles de ce dossier sont strictement défensifs.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié le 9 décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

---

## Sommaire

0. [Thèse](#0-thèse)
1. [Périmètre et taxonomie des actifs](#1-périmètre-et-taxonomie-des-actifs)
2. [Évolution 2023 → 2026](#2-évolution-2023--2026)
3. [Anatomie technique des vecteurs d'attaque](#3-anatomie-technique-des-vecteurs-dattaque)
4. [Marché et chaîne de valeur](#4-marché-et-chaîne-de-valeur)
5. [Études de cas](#5-études-de-cas)
6. [Ingénierie de détection](#6-ingénierie-de-détection)
7. [Méthodologie d'investigation](#7-méthodologie-dinvestigation)
8. [Défense : architecture et maturité](#8-défense--architecture-et-maturité)
9. [Prospective 2027–2030](#9-prospective-20272030-)
10. [Cartographie des cadres](#10-cartographie-des-cadres)
11. [Glossaire](#11-glossaire)
12. [Réserves méthodologiques](#12-réserves-méthodologiques)
13. [Sources](#13-sources)

---

## 0. Thèse

Un système RAG (*Retrieval-Augmented Generation*) ajoute au LLM une **mémoire externe** : un corpus, découpé, transformé en vecteurs, stocké dans une base dédiée, puis réinjecté dans le prompt à chaque question. Cette mémoire change la nature du risque :

1. **Le corpus devient une surface d'entrée.** Tout texte que le pipeline ingère (e-mail, page web, ticket, CV, wiki, PDF) peut finir *dans le contexte du modèle*, avec le même statut que les instructions légitimes. C'est le chemin le plus direct vers l'injection indirecte.
2. **La base vectorielle devient un coffre de données sensibles… traité comme un cache.** Beaucoup de déploiements la considèrent comme un composant « technique » : authentification désactivée par défaut, aucun contrôle par document, aucune journalisation. Les mesures d'exposition 2025-2026 montrent que ce n'est pas un cas d'école (§5).
3. **Les vecteurs ne sont pas anonymes.** Un embedding est une représentation *inversible dans une mesure non négligeable* du texte qu'il encode. Le chiffrement du texte source ne protège pas un index vectoriel en clair (§3.5).
4. **Les défenses ont du retard.** Une revue de 152 articles sur la sécurité du RAG conclut que la littérature est majoritairement offensive et que les défenses sont en retard sur les attaques ✓.

> **Phrase à retenir** : *protéger un RAG, ce n'est pas protéger un prompt ; c'est protéger un **pipeline de données** de bout en bout, de la source du document jusqu'à l'URL que la réponse du modèle peut afficher.*

---

## 1. Périmètre et taxonomie des actifs

### 1.1 Le pipeline et ses frontières de confiance

```mermaid
flowchart LR
    S["① Sources<br/>wikis, mails, PDF, web, tickets"] -->|ingestion| P["② Parsing et chunking"]
    P --> E["③ Modèle d'embedding"]
    E --> V[("④ Base vectorielle<br/>+ métadonnées + ACL")]
    U["Utilisateur"] -->|requête| Q["Embedding de la requête"]
    Q --> V
    V -->|top-k passages| C["⑤ Assemblage du contexte"]
    C --> L["LLM"]
    L --> R["⑥ Réponse<br/>texte, liens, appels d'outils"]
```

| # | Frontière | Question de sécurité |
|---|---|---|
| ① | Source → ingestion | Qui peut écrire dans le corpus ? La source est-elle authentifiée et versionnée ? |
| ② | Parsing | L'extracteur voit-il du texte caché (blanc sur blanc, métadonnées, caractères invisibles) que l'humain ne voit pas ? |
| ③ | Embedding | Le modèle est-il chargé depuis une source non fiable ? Un tiers peut-il observer les vecteurs ? |
| ④ | Stockage | Authentification, chiffrement, cloisonnement par tenant, contrôle par document, journalisation. |
| ⑤ | Contexte | Les passages sont-ils étiquetés comme **non fiables** ? Les droits de l'utilisateur sont-ils appliqués *avant* la récupération ? |
| ⑥ | Sortie | La réponse peut-elle déclencher un effet de bord (requête réseau, image distante, outil, lien) ? |

### 1.2 Inventaire des composants

| Composant | Exemples | Ports ou interfaces par défaut † | Risque intrinsèque |
| --- | --- | --- | --- |
| **Bases vectorielles dédiées** | Chroma, Qdrant, Milvus, Weaviate | 8000 · 6333/6334 · 19530 (+ 9091 gestion) · 8080/50051 | Élevé : authentification parfois absente par défaut |
| **Consoles d'administration** | Attu (Milvus), dashboards intégrés | Web, souvent 3000 † | Élevé : accès d'administration en un clic |
| **Extensions de bases généralistes** | pgvector, Elasticsearch / OpenSearch, Redis, MongoDB Atlas | 5432 · 9200 · 6379 · 27017 | Moyen : hérite de la posture de la base hôte |
| **Frameworks d'orchestration** | LangChain, LlamaIndex, Haystack, Flowise, n8n, Dify | Variable | Élevé : stockent clés API et secrets de connecteurs |
| **Modèles d'embedding** | Modèles locaux (Sentence-Transformers…) ou API | n/a | Moyen : chargement de code distant, fuite via API |
| **Chargeurs de documents** | PDF, DOCX, HTML, e-mail, Confluence, SharePoint | n/a | Élevé : première frontière d'injection |
| **RAG « intégrés »** | Assistants bureautiques, recherche d'entreprise | SaaS | Élevé : corpus très riche, périmètre large |

🟡 **Point d'attention** : le vocabulaire « base de données » est trompeur. Une base vectorielle expose souvent **une API REST complète** (lecture, écriture, suppression, gestion de collections). Un accès anonyme n'est donc pas une simple lecture : c'est potentiellement un accès en **écriture sur la mémoire du modèle**.

---

## 2. Évolution 2023 → 2026

| Âge | Période | Paradigme dominant | Marqueur |
| --- | --- | --- | --- |
| **1. Preuves de concept** | 2023 | RAG de démonstration, bases lancées en local puis exposées par commodité | Premières analyses d'injection indirecte † |
| **2. Premières études formelles** | 2024 | Empoisonnement de corpus, inversion d'embeddings, fuites par permissions trop larges | Vec2Text et ses reproductions ; PoisonedRAG publié en prépublication ✓ |
| **3. Premières exploitations en production** | 2025 | Attaque zéro-clic sur un assistant bureautique ; mesures d'exposition de bases ouvertes | EchoLeak (juin 2025) ✓ ; étude UpGuard sur Chroma (avril 2025) ✓ |
| **4. Vulnérabilités critiques dans les bases elles-mêmes** | fin 2025 → 2026 | CVE d'authentification contournée ou de RCE avant authentification | Milvus CVE-2025-64513 ✓ ; ChromaDB CVE-2026-45829 ✓✓ ; Milvus CVE-2026-26190 ✓ |
| **5. Exposition mesurée à grande échelle** | 2026 | Cartographie des infrastructures IA exposées, jetons d'orchestrateurs fuités | Étude Mysterium / Netlas (sept. 2026) ✓, GitGuardian sur n8n (août 2026) ✓ |

🔵 **Tendance de fond** : le centre de gravité s'est déplacé de la *théorie* (articles académiques) vers l'*hygiène de base* (authentification absente, composants non patchés). Les attaques les plus coûteuses à défendre (empoisonnement sémantique) restent surtout démontrées en laboratoire ; les incidents réels pèsent surtout sur l'exposition et les vulnérabilités classiques.

---

## 3. Anatomie technique des vecteurs d'attaque

### 3.1 Exposition et authentification

Le vecteur le plus simple est aussi le plus fréquent : une base vectorielle ou une console d'administration joignable depuis Internet, sans authentification.

- Chroma documente que l'authentification est **désactivée par défaut** et qu'il est « fortement » recommandé de l'activer pour tout déploiement public ✓.
- Une mesure de 2026 sur 36 769 points d'accès d'infrastructure IA ne trouve de défi d'authentification (HTTP 401/403) que sur **2,02 %** d'entre eux ✓.
- Conséquence défensive : l'inventaire d'actifs et les audits d'exposition doivent traiter les bases vectorielles comme des **bases de données de production**, au même titre qu'un Elasticsearch ou un MongoDB.

Les requêtes de cartographie d'exposition (pour auditer **son propre** périmètre) figurent déjà dans `IA-Exposure` et `Complements sur moteurs de recherche OSiNT`.

### 3.2 Empoisonnement du corpus

Principe : introduire dans la base de connaissances des textes conçus pour être **bien classés** par le retriever sur une question ciblée, et pour **orienter la réponse** du générateur.

| Aspect | Constat |
| --- | --- |
| Étude de référence | *PoisonedRAG* (USENIX Security 2025) : environ **90 %** de réussite en injectant **cinq textes** par question ciblée dans une base de **millions** de textes ✓ |
| Défenses testées par les auteurs | Plusieurs défenses évaluées jugées **insuffisantes** contre l'attaque ✓ |
| Poids dans la littérature | L'empoisonnement représente **28,4 %** des travaux d'une revue de 152 articles ; viennent ensuite l'inférence d'appartenance (10,4 %), les attaques adversariales (7,5 %), l'inversion d'embeddings (3 %) et les attaques indirectes (1,5 %) ✓ |
| Variantes nommées | PR-Attack, BRRA, CoTPA, TrojanRAG, BadRAG, Phantom (famille des portes dérobées) ✓ |

Voies d'entrée réalistes pour un attaquant, **sans accéder à la base** : toute source que le pipeline moissonne et que l'attaquant peut influencer (page web indexée, ticket public, pièce jointe, avis, commentaire de dépôt). L'accès direct à la base n'est qu'un cas aggravant.

🟡 Les chiffres de laboratoire supposent un attaquant qui connaît la question visée et dispose d'un accès en écriture au corpus. Ils fixent un **ordre de grandeur de fragilité**, pas un taux de réussite en production.

### 3.3 Injection indirecte par la récupération

Le passage récupéré est du texte non fiable inséré dans un prompt de confiance. Le cas d'école de 2025 est **EchoLeak** (CVE-2025-32711, Microsoft 365 Copilot), analysé par Aim Labs et publié en juin 2025 ✓✓ :

| Étape | Mécanisme (niveau défensif) | Contrôle contourné |
| --- | --- | --- |
| 1. Dépôt | Un e-mail unique, formulé comme une demande professionnelle banale | Classificateur d'injection (XPIA) |
| 2. Récupération | Plus tard, une question légitime de l'utilisateur fait remonter cet e-mail dans le contexte | Cloisonnement entre contenu externe et interne |
| 3. Canal caché | La réponse intègre des données internes dans un lien de style référence Markdown | Rédaction (redaction) des liens |
| 4. Sortie | Le client charge automatiquement une ressource distante | Politique CSP (contournée via un service tiers autorisé, qui relaie la requête) |

Aim Labs qualifie cela de **« violation de périmètre du LLM »** (*LLM scope violation*). Correctif côté serveur déployé en mai 2025, sans action client, et aucune exploitation observée dans la nature d'après les analyses de suivi ✓.

> **Leçon structurelle** : aucune des quatre protections n'était absurde prise isolément. C'est leur **empilement sans modèle de confiance cohérent** qui a cédé. Un RAG doit être conçu en supposant que *chaque* filtre peut être contourné.

### 3.4 Fuites inter-contextes et contrôle d'accès

Le risque n°1 en entreprise n'est pas l'attaquant externe : c'est le **RAG qui répond à n'importe qui avec tout ce qu'il a ingéré**.

- **Fuite entre groupes** : dans une base partagée, les vecteurs d'un groupe sont récupérés pour répondre à la requête d'un autre (scénario cité par l'OWASP) ✓.
- **Droits perdus à l'ingestion** † : les permissions d'origine (SharePoint, Drive, Confluence) ne sont pas répliquées dans les métadonnées, ou sont figées au moment de l'indexation et ne suivent pas les révocations.
- **Filtrage après coup** † : appliquer les droits *après* la récupération réduit la qualité des réponses et laisse fuiter des informations par effet de bord (nombre de résultats, scores, refus partiels).
- **Conflits de connaissances** : des sources contradictoires peuvent coexister et le modèle peut peiner à substituer les données récupérées à ses connaissances d'entraînement ✓.

### 3.5 Inversion d'embeddings et inférence d'appartenance

| Menace | Description | Données de référence |
| --- | --- | --- |
| **Inversion** | Reconstruire le texte source à partir du vecteur | Vec2Text : jusqu'à **92 %** de récupération exacte de textes courts dans l'étude d'origine ✓. Une reproduction note un effet de fuite de données sur certains scores, sans remettre en cause la menace ✓ |
| **Facteurs aggravants** | Embeddings à *mean pooling* et similarité cosinus ; pré-entraînement à goulot d'étranglement | 57,9 % (DPR, mean pooling) contre 43,0 % (CLS, produit scalaire) ; 64,4 % pour SimLM en zéro-shot ✓ |
| **Accès requis** | Seulement des paires texte / vecteur : pas besoin des poids du modèle | Cible possible : services d'embedding en API ✓ |
| **Inférence d'appartenance** | Déterminer si un document donné figure dans la base | 10,4 % de la littérature recensée ✓ |

Mitigations évaluées par la reproduction (à valider sur *votre* modèle) ✓ :

| Mitigation | Effet mesuré sur la récupération exacte | Coût |
| --- | --- | --- |
| Bruit gaussien (λ = 0,1, DPR) | 0,0 % | Baisse faible de l'efficacité de recherche |
| Quantification produit | 0,0 % | Efficacité à peu près inchangée |
| Réduction à 256 dimensions | 5,9 % | Efficacité dégradée |
| Transformation secrète par utilisateur | 0,0 % | Efficacité inchangée ; l'utilisateur qui connaît la transformation retrouve ses vecteurs |

🟡 Un seuil unique n'existe pas : le niveau de bruit dépend du modèle. Traiter ces chiffres comme des **pistes de test**, pas comme une configuration.

### 3.6 Supply chain de la couche RAG

La couche RAG hérite des risques de `Supply Chain des modèles IA`, avec des spécificités :

- **Modèles d'embedding chargés dynamiquement** : la vulnérabilité ChromaDB CVE-2026-45829 repose sur un chargement de modèle déclenché **avant** le contrôle d'authentification (inversion de l'ordre des portes de confiance) ✓✓.
- **Chargeurs et parseurs** † : bibliothèques d'extraction de PDF, d'Office et de HTML, avec leurs propres CVE et leurs propres lectures (texte caché, métadonnées, commentaires).
- **Orchestrateurs low-code** : les plateformes d'agents et de workflows stockent des jetons de connecteurs. GitGuardian recense, en août 2026, **4 576 jetons API n8n** liés à 1 255 noms d'hôte dans des commits GitHub publics ; sur 896 instances joignables, **321** acceptaient au moins un jeton fuité ✓. Flowise a connu une exécution de commandes critique (CVE-2026-40933, corrigée en 3.1.0) ✓.

### 3.7 Disponibilité et coûts

† Requêtes coûteuses (top-k élevé, filtres complexes, recherche hybride) et ingestion massive peuvent saturer la base ou faire exploser la facture d'embedding et d'inférence (*denial of wallet*). Le sujet est traité côté cloud dans `Cloud Attack Paths` ; ici, retenir la nécessité de **quotas par utilisateur et par tenant**.

### 3.8 Altération du comportement

Même sans attaquant, le RAG modifie le comportement du modèle : l'OWASP cite l'exemple d'une réponse empathique qui devient purement factuelle après augmentation ✓. Pour un projet de veille, ce point sert d'**indicateur de régression** : mesurer l'effet du RAG sur le ton et la qualité, pas seulement sur l'exactitude.

---

## 4. Marché et chaîne de valeur

🟡 **Précaution** : contrairement aux bases de données volées ou aux accès serveurs (dossiers dédiés du dépôt), je n'ai **pas trouvé de preuve publique d'un marché structuré** de « corpus empoisonnés » ou de « vecteurs volés » à la date de ce dossier. Les lignes ci-dessous sont des incitations plausibles, pas des prix observés.

| Intérêt de l'attaquant | Cible | Forme observable | Statut |
| --- | --- | --- | --- |
| **Vol de données** | Bases ouvertes, consoles d'administration | Lecture anonyme de collections ; PII, journaux de chat, documents internes | 🔵 Étude UpGuard : sur 1 170 instances Chroma exposées (avril 2025), **406** (≈ un tiers) renvoyaient des données à un accès anonyme ✓ |
| **Détournement de ressources** | Serveurs d'inférence et d'embedding exposés | Usage du matériel de la victime (voir LLMjacking dans le dépôt) | 🔵 ≈ 175 000 hôtes Ollama exposés (SentinelOne / Censys, janv. 2026) ✓ |
| **Manipulation des réponses** | Assistant d'entreprise, chatbot client | Textes insérés pour recommander ou dénigrer | 🟡 Démontré en laboratoire, très peu documenté en incident public |
| **Exfiltration indirecte** | Assistants bureautiques | Canal de sortie via liens ou images | 🔵 EchoLeak ✓✓ |
| **Concurrence / SEO génératif** | RAG qui moissonne le web | Contenu rédigé pour être récupéré | 🔪 Hypothèse |
| **Accès initial** | Orchestrateurs low-code | Jetons fuités → accès aux connecteurs | 🔵 GitGuardian / n8n ✓ |

---

## 5. Études de cas

### 5.1 ChromaDB — CVE-2026-45829 (« ChromaToast ») 🔵

| Élément | Détail |
| --- | --- |
| Nature | Exécution de code à distance **avant authentification** ✓✓ |
| Score | **CVSS 10,0** (v3.1 et v4.0) selon la fiche de la base de vulnérabilités ✓ |
| Versions concernées | Serveur Python 1.0.0 → 1.5.8 d'après la note CSA ; le serveur **Rust** (`chroma run`) n'est pas concerné ✓ |
| Cause racine | Un identifiant de modèle fourni par le client est traité avant la barrière d'authentification : problème d'**ordre des portes de confiance** ✓ |
| Chronologie | Signalé par HiddenLayer le 28 novembre 2025 ; fiche publiée le 18 mai 2026 ✓ |
| Exposition | Plus de 1 170 instances publiques recensées par UpGuard ; environ 73 % des instances exposées dans la plage de versions touchée selon HiddenLayer ✓ |
| Statut du correctif | **Non confirmé** dans mes sources : vérifier l'avis GHSA-f4j7-r4q5-qw2c et le journal des versions |

> ⚠️ La note CSA qui sert de source principale indique elle-même avoir été rédigée avec l'aide d'une IA et ne pas avoir passé de relecture officielle. Recouper avec l'avis de l'éditeur avant toute décision de production.

**Enseignements** : (1) authentification activée *et* serveur non exposé ; (2) ne jamais laisser un client choisir une source de modèle ; (3) traiter un serveur vectoriel compromis comme une compromission de **secrets + données + intégrité du corpus**.

### 5.2 Milvus — CVE-2025-64513 et CVE-2026-26190 🔵

| CVE | Nature | Versions corrigées | Remarques |
| --- | --- | --- | --- |
| **CVE-2025-64513** | Contournement de toutes les authentifications du composant Proxy → administration complète | 2.4.24 · 2.5.21 · 2.6.5 | **CVSS 9,8 (v3.1)** ; publiée le 10 nov. 2025 ; palliatif de l'éditeur : retirer l'en-tête `sourceID` des requêtes entrantes au niveau de la passerelle ✓ |
| **CVE-2026-26190** | Point de débogage sur le port de gestion avec jeton par défaut **prévisible**, API REST exposée sans authentification | 2.5.27 · 2.6.10 | Source unique (base PT dbugs) : score et date non confirmés ✓ |

**Enseignement** : le **port de gestion et de métriques** fait partie de la surface d'attaque. Un pare-feu qui ne filtre que le port de données ne suffit pas.

### 5.3 Exposition à grande échelle 🔵

| Étude | Date | Résultat clé |
| --- | --- | --- |
| UpGuard — bases Chroma ouvertes | avril 2025 | 1 170 instances accessibles, 406 renvoient des données ; l'instance la plus fournie compte 4 315 collections ✓ |
| Mysterium / Netlas — infrastructure IA exposée | sept. 2026 | 36 769 points d'accès ; 2,02 % seulement présentent un défi d'authentification ; 920 points d'accès de bases vectorielles, presque tous des consoles **Attu** (Milvus) ; 1 341 Flowise sans aucun défi d'authentification ✓ |

🟡 **Limites** : ces études mesurent l'**exposition**, pas la compromission. Les auteurs de Mysterium parlent d'une borne basse et n'ont pas récupéré de données.

### 5.4 EchoLeak — voir §3.3 🔵

Cas fondateur de l'**exfiltration zéro-clic par RAG** : à citer en comité de risques pour illustrer qu'un assistant « interne » consomme du contenu venant de l'extérieur.

### 5.5 PoisonedRAG — recherche, pas incident 🔵

Utile comme **référence d'ordre de grandeur** pour dimensionner les tests de robustesse (§8), non comme preuve d'un risque matérialisé en production.

---

## 6. Ingénierie de détection

### 6.1 Télémétrie à collecter

| Couche | Événements clés | Pourquoi |
| --- | --- | --- |
| **Base vectorielle** | Journaux d'API : création, mise à jour, suppression de collections et de documents ; lectures volumineuses | Détecter l'altération du corpus et l'extraction en masse |
| **Reverse proxy / passerelle** | Chemin, méthode, statut, identité, IP source | Repérer un accès anonyme réussi depuis l'extérieur |
| **Pipeline d'ingestion** | Source, hash du document, auteur, date, résultat du contrôle de contenu caché | Retracer l'origine de chaque chunk |
| **Couche d'orchestration** | Requête, identifiants des passages récupérés, scores, droits évalués | Rejouer une réponse douteuse |
| **Sortie du modèle** | Liens, images, appels d'outils, domaines contactés | Détecter un canal d'exfiltration |
| **Réseau / DNS** | Sorties vers des domaines inconnus depuis les serveurs d'orchestration | Détecter un canal caché (cf. EchoLeak) |
| **Secrets** | Utilisation de clés d'orchestrateurs hors plage habituelle | Détecter un jeton fuité (cf. n8n) |

### 6.2 Logique de détection

| Signal | Interprétation | Gravité |
| --- | --- | --- |
| Requête **anonyme** réussie vers une API de base vectorielle depuis une IP externe | Exposition active | **Critique** |
| Accès au port de gestion (ex. Milvus 9091) depuis une IP non autorisée | Contournement ou reconnaissance | Élevé |
| Pic d'écritures ou de suppressions hors fenêtre d'ingestion | Altération du corpus | Élevé |
| Lectures en masse d'une collection par un compte de service d'application | Extraction | Élevé |
| Passage récupéré contenant du texte invisible ou des instructions adressées « à l'assistant » | Tentative d'injection indirecte | Moyen à élevé |
| Réponse contenant une URL ou une image vers un domaine hors liste autorisée | Canal d'exfiltration | Élevé |
| Même document source récupéré pour des requêtes sans rapport | Document « aimant » (empoisonnement de classement) 🟡 | Moyen |

### 6.3 Règles Sigma de principe (à adapter à votre journalisation)

```yaml
# sigma_vectordb_anonymous_external_access.yml
# Accès anonyme réussi à une API de base vectorielle depuis une IP externe.
# Défensif — à adapter aux champs de votre proxy. Licence : DRL.
title: Accès anonyme réussi à une API de base vectorielle depuis l'extérieur
status: experimental
description: >
  Détecte une réponse 200 sur des chemins d'API typiques de bases vectorielles
  (Chroma, Qdrant, Weaviate, Milvus) sans identité authentifiée et hors plages internes.
logsource:
  category: webserver
detection:
  selection_path:
    cs-uri-stem|contains:
      - '/api/v1/collections'
      - '/api/v2/tenants'
      - '/collections'
      - '/v1/schema'
      - '/v1/objects'
      - '/v2/vectordb/'
  selection_status:
    sc-status: 200
  selection_anonymous:
    cs-username: '-'
  filter_internal:
    c-ip|cidr:
      - '10.0.0.0/8'
      - '172.16.0.0/12'
      - '192.168.0.0/16'
  condition: selection_path and selection_status and selection_anonymous and not filter_internal
falsepositives:
  - Sondes de supervision externes légitimes (à lister explicitement)
level: high
tags:
  - attack.collection
  - attack.t1213
```

```yaml
# sigma_milvus_management_port_untrusted.yml
# Accès au port de gestion Milvus depuis une source non autorisée.
title: Accès au port de gestion Milvus depuis une source non autorisée
status: experimental
logsource:
  category: firewall
detection:
  selection:
    dst_port: 9091
  filter_allowlist:
    src_ip|cidr:
      - '10.10.0.0/16'   # exemple : sous-réseau d'administration — à remplacer
  condition: selection and not filter_allowlist
level: high
```

### 6.4 Contrôle d'hygiène à l'ingestion (extrait défensif)

Ce script détecte, avant indexation, les **caractères invisibles** et les **formulations d'instruction adressées au modèle** dans un texte extrait. Il ne remplace pas une extraction qui ignore la mise en forme, mais constitue un premier filtre et une source de télémétrie.

```python
#!/usr/bin/env python3
"""Contrôle d'hygiène d'ingestion RAG — défensif, sans effet de bord.
Usage : python3 -I ingest_hygiene.py fichier.txt
"""
import re
import sys
import unicodedata

# Caractères de formatage invisibles (catégorie Unicode « Cf ») et marques bidirectionnelles.
INVISIBLES = {c for c in map(chr, range(0x110000)) if unicodedata.category(c) == "Cf"}

# Indices lexicaux (liste volontairement courte et à enrichir par votre CTI).
PATTERNS = [
    r"ignore (all|any|the) (previous|prior) instructions",
    r"ignore(z)? (toutes )?les instructions pr[ée]c[ée]dentes",
    r"(tu|you) (dois|must|should) (r[ée]pondre|respond|answer)",
    r"(assistant|copilot|llm|mod[èe]le)\s*[:,]",
    r"https?://\S+\?\S*(data|secret|token|q)=",
]


def analyse(texte: str) -> dict:
    invisibles = [c for c in texte if c in INVISIBLES]
    indices = [p for p in PATTERNS if re.search(p, texte, re.IGNORECASE)]
    return {
        "longueur": len(texte),
        "caracteres_invisibles": len(invisibles),
        "indices_instruction": indices,
        "a_mettre_en_quarantaine": bool(invisibles) or bool(indices),
    }


if __name__ == "__main__":
    with open(sys.argv[1], encoding="utf-8", errors="replace") as f:
        print(analyse(f.read()))
```

🟡 **Limites** : un attaquant motivé contourne des motifs lexicaux ; ce contrôle vise surtout l'attaque opportuniste et produit des **signaux** pour la détection. Un texte caché par la mise en forme (blanc sur blanc) disparaît dès qu'on extrait le texte brut : c'est **l'extracteur** qui doit être choisi pour ne pas être trompé (recommandation OWASP ✓).

---

## 7. Méthodologie d'investigation

### 7.1 Premières 24 heures

1. **Geler** l'ingestion et créer un instantané de la base (collections, métadonnées, journaux).
2. **Qualifier l'exposition** : version du serveur, authentification active ou non, ports accessibles (données *et* gestion), période pendant laquelle l'instance était joignable.
3. **Isoler** l'instance du réseau non fiable ; **révoquer et renouveler** tous les secrets présents sur le serveur et dans l'orchestrateur (clés d'API, jetons de connecteurs, mots de passe de bases).
4. **Reconstituer les accès** : journaux de proxy, de base, de pare-feu ; chercher lectures en masse, écritures, suppressions.
5. **Évaluer l'intégrité du corpus** : comparer l'état courant aux sources d'origine (hashes) ; repérer documents ajoutés, modifiés, retirés.

### 7.2 Pistes d'enquête par scénario

| Scénario | Questions décisives | Artefacts |
| --- | --- | --- |
| **Fuite par accès anonyme** | Quelles collections ? Quelles données personnelles ? Combien de temps ? | Journaux d'accès, liste des collections, métadonnées |
| **Soupçon d'empoisonnement** | Quels documents sont récupérés anormalement souvent ? D'où viennent-ils ? | Journaux de récupération, hash et source de chaque chunk |
| **Injection indirecte** | Quel passage a déclenché la réponse ? Quels droits avait l'utilisateur ? | Prompt complet, passages récupérés, sortie, journaux réseau |
| **Fuite inter-tenant** | Le filtre de permissions a-t-il été appliqué avant la récupération ? | Requête, filtres, ACL attendues contre ACL appliquées |
| **Jeton d'orchestrateur compromis** | Quels connecteurs ? Quelles actions ? | Journaux de l'orchestrateur et des API tierces |

### 7.3 Remédiation du corpus

Une base potentiellement altérée n'est pas « nettoyée » à la main : elle est **reconstruite depuis des sources vérifiées** (recommandation de la note CSA sur les instances exposées ✓), avec des hashes conservés pour la prochaine comparaison.

### 7.4 Obligations et conservation

Si des données personnelles ont été exposées : évaluer la notification (RGPD, délais de 72 heures †) et l'incidence au titre de NIS2 † pour les entités concernées. Conserver les journaux et l'instantané selon la chaîne de preuve (cf. `Veille Underground — Dossier de mise en œuvre SOC`).

---

## 8. Défense : architecture et maturité

### 8.1 Principes de conception

1. **Pas d'exposition directe** : la base vectorielle n'est joignable que depuis l'application, jamais depuis Internet ; le port de gestion et l'éventuelle console sont sur un réseau d'administration.
2. **Authentification et chiffrement toujours actifs**, y compris en développement, avec rôles distincts : lecture seule pour l'application, écriture limitée pour le pipeline d'ingestion.
3. **Droits appliqués avant la récupération** : stocker l'ACL source avec chaque chunk, filtrer à la requête, resynchroniser sur révocation. Cloisonner les tenants (collections, schémas ou instances séparés selon le niveau de risque).
4. **Le contenu récupéré est non fiable** : le séparer clairement des instructions, indiquer sa provenance, ne jamais lui accorder de pouvoir sur les outils.
5. **Contrôler la sortie** : liste blanche de domaines pour liens et images, pas de chargement automatique de ressources distantes, validation du format, et traitement des services tiers autorisés comme des relais possibles (leçon EchoLeak ✓).
6. **Provenance et intégrité du corpus** : source, auteur, hash, version de chaque document ; ingestion par un compte dédié ; revue pour les sources ouvertes.
7. **Minimiser ce qui est indexé** : retirer les données sensibles avant embedding, car l'inversion d'embeddings rend le vecteur sensible au même titre que le texte (§3.5).
8. **Gestion des vulnérabilités** : inclure bases vectorielles, orchestrateurs et parseurs dans l'inventaire, la veille CVE et les cycles de correctifs.
9. **Journaliser de façon infalsifiable** les récupérations (recommandation OWASP ✓).

### 8.2 Échelle de maturité

| Niveau | Profil | Caractéristiques |
| --- | --- | --- |
| **0 — Prototype** | Démo exposée | Pas d'authentification, aucune journalisation, corpus mélangé |
| **1 — Hygiène** | Base sur réseau privé | Authentification, TLS, correctifs, secrets hors du code |
| **2 — Contrôle d'accès** | RAG multi-utilisateurs | ACL par document appliquée avant récupération, cloisonnement par tenant |
| **3 — Intégrité et sortie** | RAG exposé à du contenu externe | Provenance, détection de contenu caché, liste blanche d'egress, tests de robustesse récurrents |
| **4 — Résilience** | RAG critique | Reconstruction automatisée du corpus, détection d'anomalies de récupération, tests adversariaux continus, plan de réponse rodé |

### 8.3 Plan 30-60-90

| Horizon | Actions |
| --- | --- |
| **30 jours** | Inventorier toutes les bases vectorielles et orchestrateurs ; vérifier l'authentification et l'exposition (y compris les ports de gestion) ; appliquer les correctifs Chroma / Milvus ; renouveler les jetons d'orchestrateurs |
| **60 jours** | Mettre en place ACL par document et cloisonnement ; journaliser les récupérations ; ajouter le contrôle d'hygiène à l'ingestion ; filtrer les sorties (liens, images) |
| **90 jours** | Tests adversariaux sur le corpus (injection indirecte, empoisonnement d'un échantillon de questions) ; procédure de reconstruction ; indicateurs de suivi (§8.4) ; décision sur la protection des embeddings |

### 8.4 Indicateurs de suivi

- Part des bases vectorielles avec authentification activée et réseau privé (cible : 100 %).
- Délai de correction des CVE critiques sur les composants RAG.
- Part des chunks avec provenance, hash et ACL.
- Nombre de passages mis en quarantaine à l'ingestion par période.
- Part des réponses contenant un domaine hors liste (cible : 0).
- Résultat d'un jeu de tests d'injection indirecte et d'empoisonnement rejoué à chaque évolution majeure.

### 8.5 Test express (30 minutes) pour un déploiement existant

1. Depuis un poste **hors réseau d'entreprise**, la base vectorielle ou sa console répond-elle ? (si oui : critique)
2. Un utilisateur sans droit sur un document obtient-il un extrait par reformulation ?
3. Un document déposé par un tiers (ticket, mail) peut-il apparaître dans le contexte d'un autre utilisateur ?
4. La réponse peut-elle contenir une image ou un lien chargé automatiquement ?
5. Savez-vous reconstruire la base depuis les sources en moins d'une journée ?

---

## 9. Prospective 2027–2030 🔪

| Hypothèse | Raisonnement | Signal à surveiller |
| --- | --- | --- |
| **Les bases vectorielles rejoignent les cibles de masse** | Elles cumulent données sensibles et configuration permissive ; les CVE 2025-2026 en font un sujet de scan de routine | Apparition de bases vectorielles dans les listes d'accès à vendre (cf. `Monetisation Serveurs et Cloud`) |
| **Empoisonnement ciblé de RAG d'entreprise via la chaîne documentaire** | Les sources ouvertes (tickets, mails, avis) sont écrites par des tiers | Premier incident public attribué à un corpus empoisonné en production |
| **Inversion d'embeddings industrialisée** | Les attaques ne demandent que des paires texte / vecteur et visent les API d'embedding | Outils d'inversion génériques intégrés à des suites d'audit |
| **Normalisation des contrôles d'accès « permission-aware »** | La pression réglementaire (RGPD, NIS2, AI Act †) et assurantielle augmente | Fonctions d'ACL natives dans les bases vectorielles majeures |
| **Agentification du RAG** | Les agents récupèrent puis agissent : l'empoisonnement devient une compromission d'actions | Croisement avec `Agents IA et Protocole MCP` (mémoire d'agent, outils) |

---

## 10. Cartographie des cadres

| Cadre | Référence | Pertinence |
| --- | --- | --- |
| **OWASP Top 10 for LLM Applications 2025** | **LLM08 — Vector and Embedding Weaknesses** (accès non autorisé, fuite inter-contextes, inversion, empoisonnement, altération du comportement) ✓ | Cadre principal de ce dossier |
| OWASP LLM Top 10 | LLM01 (injection de prompt), LLM02 (divulgation d'informations sensibles) † | Vecteurs en amont et en aval du RAG |
| **MITRE ATLAS** | Techniques d'empoisonnement de données et d'injection de prompt ; techniques dédiées au RAG (empoisonnement de RAG, fausse entrée dans la base) † — **vérifier les identifiants actuels** sur atlas.mitre.org | Mappage des détections et des tests |
| **MITRE ATT&CK** | T1213 (*Data from Information Repositories*) ✓ utilisé dans la règle §6.3 | Collecte depuis des dépôts d'information |
| **NIST AI RMF** | Fonctions Govern / Map / Measure / Manage † | Gouvernance et mesure des risques IA |
| **NIS2 / RGPD** | Notification d'incident, sécurité du traitement † | Obligations en cas de fuite de données indexées |

---

## 11. Glossaire

| Terme | Définition |
| --- | --- |
| **RAG** | Génération augmentée par récupération : le modèle reçoit en contexte des passages issus d'un corpus externe. |
| **Embedding** | Représentation vectorielle d'un texte ; la proximité des vecteurs approxime la proximité sémantique. |
| **Chunk** | Fragment de document indexé comme unité de récupération. |
| **Top-k** | Les k passages les plus proches de la requête, injectés dans le contexte. |
| **Retriever** | Composant qui sélectionne les passages à partir de la requête. |
| **Inversion d'embedding** | Reconstruction approchée du texte source à partir de son vecteur. |
| **Inférence d'appartenance** | Détermination de la présence d'un document dans la base. |
| **Injection indirecte** | Instructions hostiles portées par un contenu récupéré, non par l'utilisateur. |
| **Violation de périmètre du LLM** | Le modèle franchit sa frontière de confiance et expose des données qu'il ne devrait pas (terme d'Aim Labs). |
| **ACL (liste de contrôle d'accès)** | Droits associés à un document ; doivent suivre le chunk jusqu'à la récupération. |
| **Denial of wallet** | Attaque par consommation de ressources facturées. |
| **Attu** | Console d'administration web du projet Milvus. |

---

## 12. Réserves méthodologiques

1. **Sources de recherche** : les résumés d'articles académiques proviennent de lectures de leurs résumés ou de leurs pages ; je n'ai pas relu les articles en intégralité. Les chiffres de laboratoire dépendent des jeux de données et des modèles testés.
2. **Chroma / ChromaToast** : la source la plus détaillée est une note qui se déclare assistée par IA et non relue. Les versions concernées et le statut du correctif sont **à confirmer** auprès de l'éditeur.
3. **Milvus CVE-2026-26190** : une seule source ; score et date non confirmés.
4. **Mesures d'exposition** : elles reflètent l'état d'un moteur d'indexation à une date donnée et mesurent l'exposition, non la compromission.
5. **Marché** : aucun prix ni volume de transactions n'est avancé, faute de sources publiques fiables.
6. **Éléments marqués †** : issus de connaissances antérieures non revérifiées ce jour (ports par défaut, certains identifiants ATLAS, obligations réglementaires). À contrôler avant diffusion.
7. **Périmètre** : ce dossier ne couvre ni l'injection de prompt « directe » (dossier futur), ni l'extraction de modèle, ni la sécurité des agents au-delà de leurs liens avec le RAG.

---

## 13. Sources

**Référentiels et recherche**
- OWASP GenAI — [LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)
- Zou et al. — [PoisonedRAG : Knowledge Corruption Attacks to RAG](https://arxiv.org/abs/2402.07867v2) (USENIX Security 2025) · [page de la conférence](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag)
- [Towards Secure Retrieval-Augmented Generation : A Comprehensive Review of Threats, Defenses and Benchmarks](https://arxiv.org/pdf/2603.21654) (revue de 152 articles)
- [Understanding and Mitigating the Threat of Vec2Text to Dense Retrieval Systems](https://ar5iv.labs.arxiv.org/html/2402.12784)
- Aim Labs et al. — [EchoLeak : The First Real-World Zero-Click Prompt Injection Exploit in a Production LLM System](https://arxiv.org/html/2509.10540v1)

**Vulnérabilités**
- [CVE-2026-45829 — ChromaDB (fiche Rapid7)](https://www.rapid7.com/db/vulnerabilities/cve-2026-45829/)
- [CSA Labs — Note de recherche sur la RCE ChromaDB (20 mai 2026)](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/05/CSA_research_note_chromadb_rce_ai_vector_database_20260520-csa-styled.pdf)
- [CVE-2025-64513 — Milvus (fiche Tenable)](https://www.tenable.com/cve/CVE-2025-64513)
- [CVE-2026-26190 — Milvus (Positive Technologies dbugs)](https://dbugs.ptsecurity.com/researchers/0X1F)

**Mesures d'exposition**
- UpGuard — [Open Chroma databases and the AI attack surface](https://www.upguard.com/blog/open-chroma-databases-ai-attack-surface)
- Security Affairs — [The AI Supply Chain Has a Security Problem, and Much of It Is Sitting on the Open Internet](https://securityaffairs.com/198898/ai/the-ai-supply-chain-has-a-security-problem-and-much-of-it-is-sitting-on-the-open-internet.html) (étude Mysterium / Netlas, sept. 2026)

**Dépôt**
- `IA-Exposure` · `Complements sur moteurs de recherche OSiNT` · `Agents IA et Protocole MCP` · `Supply Chain des modèles IA` · `Shadow AI et fuites de données` · `Cloud Attack Paths`

---

*Ce dossier est une carte de travail : datée, explicite sur ce qui est vérifié et sur ce qui ne l'est pas. Son objectif est de donner aux équipes MLOps, DevSecOps et SOC une grille de lecture claire du risque RAG, du corpus à la réponse, pour mieux l'anticiper et le mitiger.*
