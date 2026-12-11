<div align="center">

# 🕳️ Underground Ecosystem

**Cartographie défensive de l'économie souterraine du cyber, de l'IA et des agents — 2019 → fin 2026**

*Veille, threat intelligence, OSINT et ingénierie de détection, en français.*

![Documents](https://img.shields.io/badge/documents-40-1f6feb?style=flat-square)
![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-0a7d5a?style=flat-square)
![Format](https://img.shields.io/badge/format-Markdown-555?style=flat-square)
![TLP](https://img.shields.io/badge/TLP-CLEAR-white?style=flat-square&labelColor=222)
![Période](https://img.shields.io/badge/p%C3%A9riode-2019%20%E2%86%92%20nov.%202026-8957e5?style=flat-square)
![Usage](https://img.shields.io/badge/usage-d%C3%A9fensif%20uniquement-b60205?style=flat-square)

</div>

---

## 📖 Présentation

**Underground Ecosystem** est un corpus de **40 dossiers de recherche** (≈ 16 000 lignes, ≈ 1,4 Mo de Markdown) qui décrivent comment fonctionne l'écosystème criminel et clandestin du numérique : qui vend quoi, par quels canaux, avec quelle chaîne de valeur, et surtout **comment le détecter, l'investiguer et s'en défendre**.

Le fil conducteur du dépôt tient en une idée : la valeur souterraine a migré **des binaires vers les accès, les données et les agents**. Le malware est vendu comme un service, la chaîne d'attaque est découpée en maillons spécialisés, l'infrastructure est le centre de gravité — et depuis 2025-2026, les **LLM, les serveurs MCP, les bases vectorielles et les chaînes d'approvisionnement de modèles** forment une nouvelle surface d'attaque, avec son propre marché.

Chaque dossier est écrit du point de vue du **défenseur** (SOC, CTI, DFIR, RSSI, chercheur) : taxonomie, évolution historique, anatomie technique, études de cas, règles de détection, méthode d'investigation, architecture de défense.

> [!IMPORTANT]
> Ce dépôt est un travail de **veille et de formation défensive**. Il ne contient pas d'outil offensif prêt à l'emploi : les patterns de code malveillant y sont présentés « désactivés » ou conceptuels. Voir [Avertissement et usage responsable](#-avertissement-et-usage-responsable).

---

## 🧭 Sommaire

- [Pour qui ?](#-pour-qui-)
- [Aperçu du contenu](#-aperçu-du-contenu)
- [Catalogue des documents](#-catalogue-des-documents)
- [Parcours de lecture](#-parcours-de-lecture)
- [Anatomie type d'un dossier](#-anatomie-type-dun-dossier)
- [Conventions et légendes](#-conventions-et-légendes)
- [Limites et fiabilité](#-limites-et-fiabilité)
- [Avertissement et usage responsable](#-avertissement-et-usage-responsable)
- [Contribuer](#-contribuer)
- [Licence](#-licence)

---

## 🎯 Pour qui ?

| Profil | Ce que vous y trouverez |
| --- | --- |
| **Analyste CTI / veille** | Taxonomies des marchés, chronologies 2019 → 2026, besoins en renseignement, cadre de veille et sources |
| **SOC / Blue Team** | Règles YARA et Sigma, scripts d'investigation, indicateurs de détection par vecteur, plan de mise en œuvre à l'échelle d'un grand groupe |
| **DFIR / enquêteurs** | Méthodologies d'investigation par type d'actif (bases, code source, cloud, Kubernetes, IaC, modèles) |
| **Sécurité IA / MLSecOps** | Menaces sur les LLM, agents, MCP, RAG, supply chain des modèles, Shadow AI, boîte à outils Red Team |
| **RSSI / direction** | Synthèses exécutives, matrices de risques, recommandations de défense par maturité |
| **Chercheurs, formateurs, étudiants** | Corpus structuré, sourcé et pédagogique sur l'économie souterraine du cyber |

---

## 📊 Aperçu du contenu

| Thème | Documents | Sujets couverts |
| --- | :---: | --- |
| 🌐 Panorama et synthèses | 5 | Économie souterraine, état des menaces, malwares, dossier de veille, mise en œuvre SOC |
| 💰 Marchés clandestins | 9 | Forums, bases de données, code source, identités synthétiques, MaaS, accès (IAB), calcul distribué |
| 🦠 Malware, exploitation, OT | 3 | Kits d'exploitation, extensions malveillantes, kits ICS/SCADA |
| ☁️ Cloud et infrastructure | 3 | Chaînes d'attaque cloud, IaC piégé, Kubernetes |
| 🤖 IA, LLM et agents | 10 | Agents et MCP, injection de prompt, extraction de modèles, RAG, supply chain, Shadow AI, Red Team IA |
| 🔐 Cryptographie et réseaux anonymes | 4 | Crypto opérationnelle, temps de cassage, Tor/I2P/IPFS, exploration P2P |
| 🔎 OSINT | 5 | Moteurs de recherche d'actifs, énergie, géospatial, santé |
| 🛠️ Ingénierie de détection | 1 | Anthologie de snippets défensifs (Python, YARA, Sigma, shell) |

---

## 📚 Catalogue des documents

### 🌐 Panorama et synthèses

| Document | Apport |
| --- | --- |
| [L'économie souterraine des données, des accès et des agents IA](<L’économie souterraine des données, des accès et des agents IA (2019 → novembre.md>) | Document pivot : chronique des événements 2019 → novembre 2026, cadre d'analyse, anatomie technique défensive, plan d'action |
| [Malwares — État de la menace, fin novembre 2026](<Malwares — État de la menace, fin novembre 2026.md>) | Taxonomie des familles : infostealers, loaders, RAT et C2, rançongiciels, botnets, macOS/mobile/Linux/hyperviseurs |
| [État des menaces de l'écosystème IA (LLM, MCP, agentique)](Etat_des_menaces_de_l_ecosysteme_IA_llms_MCP_agentique.md) | Rapport de threat intelligence : LLM, agents, serveurs MCP, matrice de synthèse et recommandations |
| [Veille Marché Souterrain & Menaces IA — Dossier de travail](<Veille Marché Souterrain & Menaces IA — Dossier de travail.md>) | Audit de 30 affirmations d'un rapport source, base de connaissances au 22/11/2026, projet de veille (PIR, sources, gouvernance, architecture, backlog), scénarios prospectifs |
| [Veille Underground — Dossier de mise en œuvre SOC](<Veille Underground — Dossier de mise en œuvre SOC.md>) | Transposition de la veille à l'échelle d'un grand groupe : besoins, cadre juridique et éthique, gouvernance, outillage |

### 💰 Marchés clandestins

| Document | Apport |
| --- | --- |
| [Forums et canaux underground](<Forums et Canaux Underground.md>) | Écosystème hybride clearnet / darknet / messageries, chaînes de confiance, infiltration |
| [Commerce clandestin de bases de données](<Commerce clandestin de Bases de Données.md>) | Exfiltration, anatomie des dumps, monétisation, détection, canaris |
| [Commerce clandestin des codes source et des modèles d'IA](<Commerce clandestin des codes source et des modèles d'IA.md>) | Vol de dépôts, poids et pipelines ; télémétrie, honeytokens, enquête |
| [Marché clandestin des fakes et identités synthétiques](<Marché clandestin des Fakes et identités synthétiques.md>) | Des faux documents aux identités synthétiques « vivantes », deepfakes, détection |
| [Marché noir des données cryptographiques](<Marché noir des données cryptographiques - Vecteurs et monétisation.md>) | Vecteurs d'accès aux actifs crypto, monétisation et blanchiment |
| [Monétisation des exploits et Malware-as-a-Service](<Monétisation des exploits et Malware-as-a-Service (MaaS).md>) | Industrialisation de la menace, plateformes de génération, études de cas |
| [Monétisation des accès serveurs et cloud](<Monetisation Serveurs et Cloud.md>) | Rôle des Initial Access Brokers, chaîne de compromission et de validation |
| [Calcul distribué clandestin](<Calcul distribué clandestin.md>) | Détournement de puissance de calcul : cracking distribué, cryptojacking, indicateurs |
| [Catalogue des services d'hébergement de fichiers](<Catalogue des services d'hébergement de fichiers.md>) | Abus de services légitimes, pastebins et hébergeurs « tolérants », artefacts d'investigation |

### 🦠 Malware, exploitation et OT

| Document | Apport |
| --- | --- |
| [Kits d'exploitation (2010-2014)](<Kits Exploitation.md>) | Catalogue rétrospectif des exploit kits standalone, chaîne d'attaque, héritage en détection |
| [Rogue Modules — extensions malveillantes](<Rogue Modules.md>) | Menaces persistantes dans le navigateur, extensions Manifest V3, distribution |
| [Kits d'attaque ICS / IoT / SCADA](<SCADA ATKs.md>) | Frameworks modulaires OT, géopolitique, chaîne d'attaque et détection |

### ☁️ Cloud et infrastructure

| Document | Apport |
| --- | --- |
| [Cloud Attack Paths](<Cloud Attack Paths.md>) | De la clé API volée au contrôle total (AWS / Azure / GCP), persistance, détection |
| [Infrastructure as Code malveillant](<Infrastructure as Code malveillant.md>) | Templates Terraform / CloudFormation piégés, supply chain, investigation |
| [Surface d'attaque Kubernetes](<Surface d'attaque Kubernetes.md>) | Pods malveillants, RBAC, compromission de clusters |

### 🤖 IA, LLM et agents

| Document | Apport |
| --- | --- |
| [Agents IA et protocole MCP — référence](<Agents IA et Protocole MCP -reference.md>) | Le « triptyque dangereux », frontières de confiance MCP, taxonomie d'attaques, supply chain des serveurs et skills |
| [Agents IA et protocole MCP — compléments](<Agents IA et Protocole MCP -complements.md>) | Évolution du marché 2024 → 2026, anatomie technique, marché des skills malveillants, investigation |
| [Injection de prompt et jailbreaks](<Injection de prompt et jailbreaks.md>) | Taxonomie, marché, détection, défense architecturale |
| [Prompt Injection et Jailbreaking as-a-Service](<Prompt Injection et Jailbreaking as-a-Service.md>) | Industrialisation : boutiques, marketplaces de prompts, frameworks d'automatisation |
| [Attaques sur la confidentialité des modèles](<Attaques sur la confidentialité des modèles.md>) | Extraction, distillation illicite, mémorisation, fuites |
| [RAG et bases vectorielles](<RAG et bases vectorielles.md>) | Empoisonnement, fuites, exposition, investigation |
| [Supply chain des modèles IA](<Supply Chain des modèles IA — Modèles backdoorés, datasets empoisonnés et LoRA malveillants.md>) | Modèles backdoorés, datasets empoisonnés, LoRA malveillants, formats à risque |
| [Shadow AI et fuites de données](<Shadow AI et fuites de données.md>) | Fuites via les LLM grand public en entreprise, vecteurs et défense |
| [Boîte à outils Red Team IA](<Boîte à outils Red Team IA.md>) | Dépôts GitHub pour tester RAG, bases vectorielles et injection de prompt ; règles d'engagement, plan de campagne en cinq phases |
| [IA-Exposure](IA-Exposure.md) | Requêtes OSINT (Shodan, Censys) pour cartographier **sa propre** exposition : serveurs d'inférence, MCP, bases vectorielles |

### 🔐 Cryptographie et réseaux anonymes

| Document | Apport |
| --- | --- |
| [Cryptographie opérationnelle dans l'underground](<Underground-Crypto.md>) | Primitives, implémentations, erreurs d'implémentation, artefacts d'investigation |
| [Temps de cassage de clefs](<Temps de cassage de Clefs.md>) | Matrice de temps de craquage, variables d'influence, implications défensives |
| [Réseaux anonymes et décentralisés](<Réseaux anonymes et décentralisés.md>) | Tor v3, I2P, IPFS : matrice comparative d'architectures, analyse défensive |
| [Outils avancés d'exploration des réseaux P2P](<Outils avancés d'exploration des réseaux P2P.md>) | Mesure de réseaux P2P (libp2p, IPFS, Filecoin…), biais, éthique de la recherche |

### 🔎 OSINT

| Document | Apport |
| --- | --- |
| [Moteurs de recherche OSINT et outils de reconnaissance](<Moteurs de recherche OSINT et outils de reconnaissance.md>) | Moteurs d'actifs, surface d'attaque externe, réputation d'IP, données compromises, DNS et certificats |
| [Compléments sur les moteurs de recherche OSINT](<Complements sur moteurs de recherche OSiNT.md>) | Tableau comparatif (spécialisation, syntaxe, licence, limites, pertinence IA / MCP) |
| [OSINT énergie](<OSINT énergie production, réseaux, nucléaire et transport.md>) | Production et réseaux électriques, nucléaire civil, radioactivité, combustible, transport d'énergie |
| [OSINT géospatial](<OSINT géospatial imagerie, trafic, satellites, météo, conflits et géopolitique.md>) | IMINT, SIG, trafic aérien et maritime, satellites, météo, conflits |
| [OSINT santé](<OSINT santé épidémies humaines et animales, médicaments et littérature médicale.md>) | Alertes épidémiques, agences de santé, zoonoses, génomique, eaux usées |

### 🛠️ Ingénierie de détection

| Document | Apport |
| --- | --- |
| [Rosetta Code Noir — Anthologie de snippets défensifs](<Anthologie de snippets défensifs et patterns observés.md>) | Forensique Python, règles **YARA** et **Sigma**, scripts d'investigation cloud / IA / OT, anatomie de patterns malveillants *désactivés*, one-liners shell |

---

## 🧵 Parcours de lecture

```mermaid
flowchart LR
    A[Panorama<br/>L'économie souterraine] --> B[Marchés clandestins]
    A --> C[Malwares &<br/>état de la menace]
    A --> D[IA, agents & MCP]
    B --> E[Cloud, IaC,<br/>Kubernetes]
    D --> F[Supply chain,<br/>RAG, Shadow AI]
    C --> G[Anthologie de snippets<br/>YARA · Sigma]
    E --> G
    F --> G
    G --> H[Dossier de mise en œuvre SOC]
```

**Selon votre objectif :**

- **Découvrir le sujet** — commencer par *L'économie souterraine des données, des accès et des agents IA*, puis *Malwares — État de la menace*.
- **Monter une cellule de veille** — *Dossier de travail* (partie 5, projet de veille) puis *Dossier de mise en œuvre SOC*.
- **Sécuriser une plateforme IA** — *Agents IA et MCP (référence)* → *Injection de prompt* → *RAG* → *Supply chain des modèles* → *Boîte à outils Red Team IA*.
- **Industrialiser la détection** — *Anthologie de snippets*, puis la section « Ingénierie de détection » de chaque dossier concerné.
- **Faire de l'OSINT** — *Moteurs de recherche OSINT*, ses compléments, puis les trois dossiers OSINT thématiques.

---

## 🧩 Anatomie type d'un dossier

La plupart des dossiers suivent le même squelette, ce qui permet de naviguer d'un sujet à l'autre sans réapprendre la structure :

| # | Section | Contenu |
| :-: | --- | --- |
| 0 | **Thèse** | L'idée directrice du dossier en quelques lignes |
| 1 | **Périmètre et taxonomie** | Ce qui est couvert, classification des actifs ou des menaces |
| 2 | **Évolution** | Chronologie 2019 → 2026 (ou période du sujet) |
| 3 | **Anatomie technique** | Fonctionnement des vecteurs, des artefacts, des protocoles |
| 4+ | **Chaîne d'attaque, études de cas, marché** | Scénarios réels, chaîne de valeur, monétisation |
| … | **Ingénierie de détection** | Signaux, règles, télémétrie, honeytokens |
| … | **Méthodologie d'investigation** | Démarche d'enquête et de préservation de la preuve |
| … | **Défense : architecture et maturité** | Mesures par niveau de maturité |
| fin | **Annexes opérationnelles** | Checklists, glossaires, points à vérifier |

---

## 🏷️ Conventions et légendes

**Niveaux de confiance** (dossier de veille) :

| Balise | Sens |
| :-: | --- |
| 🔵 | Observation : ce que les sources rapportent |
| 🟡 | Extrapolation : ce que la tendance suggère |
| 🔪 | Hypothèse prospective |

**Statut des snippets** (anthologie) :

| Balise | Sens |
| :-: | --- |
| 🛡️ | Outil défensif réutilisable, soumis à sa licence d'origine |
| 🔬 | Anatomie à but pédagogique — code désactivé ou incomplet par construction |
| 📜 | Snippet historique, pédagogie |
| ⚠️ | Pattern dangereux, non exécutable tel quel |

**Marquage de diffusion** : les dossiers sont publiés en **TLP:CLEAR** (sources ouvertes uniquement). Tout indicateur issu d'un incident réel (hachages, adresses de C2, comptes compromis, noms de serveurs internes) doit être extrait et re-marqué **TLP:AMBER** ou **TLP:RED** avant tout partage.

**Dates de référence** : la plupart des dossiers sont arrêtés à **fin novembre 2026** (base de connaissances au 22 novembre 2026 pour le dossier de travail).

---

## ⚖️ Limites et fiabilité

Ce corpus assume ses propres limites — elles sont rappelées dans les dossiers eux-mêmes :

- **Instantané daté** : l'écosystème évolue vite (statuts de forums, démantèlements, classements de familles, tarifs). Tout statut doit être revérifié avant usage opérationnel.
- **Chiffres** : plusieurs parts de marché et prix sont des **ordres de grandeur** issus de presse spécialisée ou d'éditeurs ; ils sont à recouper avec des sources institutionnelles (ANSSI, ENISA, Europol, MITRE).
- **Licences d'outils** : les conditions d'usage et de licence des outils cités (flux, API, plateformes CTI) peuvent changer ; le dossier SOC en détaille plusieurs cas.
- **Cadre juridique** : les considérations légales mentionnées (France / UE) sont informatives et ne constituent pas un avis juridique.
- **Prospective** : les scénarios sont des hypothèses de travail, pas des prédictions.

---

## 🚨 Avertissement et usage responsable

Ce dépôt est destiné aux **professionnels de la sécurité** agissant dans un **cadre légal autorisé** (SOC, DFIR, CTI, recherche).

- Les requêtes OSINT (Shodan, Censys, etc.) sont à utiliser de manière **passive**, pour cartographier **sa propre surface d'attaque** ou à des fins de recherche académique.
- Tout scan intrusif, accès non autorisé ou usage offensif contre des systèmes tiers est **illégal** dans la quasi-totalité des juridictions.
- Ne téléchargez ni ne manipulez de données volées (logs, dumps) hors d'un cadre juridique validé par votre DPO / service juridique.
- Les tests Red Team sur des systèmes IA doivent respecter des **règles d'engagement écrites** (voir la boîte à outils Red Team IA).
- Les auteurs déclinent toute responsabilité en cas d'usage détourné du contenu.

---

## 🤝 Contribuer

Les corrections factuelles, mises à jour de statuts et ajouts de sources sont bienvenus.

1. Ouvrir une *issue* décrivant l'erreur, la source contradictoire ou le sujet à ajouter.
2. Pour une modification : *fork*, branche dédiée, *pull request*.
3. Respecter les conventions : squelette de dossier, balises de confiance (🔵 🟡 🔪), marquage TLP, **sources ouvertes uniquement**.
4. Ne jamais publier d'IoC issus d'incidents réels non expurgés, de données personnelles, ni de code offensif fonctionnel.

---

## 📄 Licence

> _À définir par le mainteneur du dépôt._ Aucun fichier `LICENSE` n'est présent à ce jour ; en l'absence de licence explicite, tous droits sont réservés par défaut. Une licence de documentation de type [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr) ou [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr) serait cohérente avec la nature du contenu (les snippets de code citant des projets tiers restent soumis à leurs licences d'origine).
