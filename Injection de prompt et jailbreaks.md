# Injection de prompt et jailbreaks — Taxonomie, marché, détection et défense architecturale

**Dossier technique défensif · Édition du 9 décembre 2026 · TLP:CLEAR**

> **Cohérence du dépôt** : ce document est le socle conceptuel des dossiers `RAG et bases vectorielles` (injection par la récupération), `Agents IA et Protocole MCP` (injection par les outils), `Shadow AI et fuites de données`, `Supply Chain des modèles IA` et `Etat_des_menaces_de_l_ecosysteme_IA_llms_MCP_agentique`. Il traite le mécanisme commun à tous : **un modèle de langage ne sépare pas structurellement les instructions des données.**

> **Posture** : analyse d'architecte et d'investigateur, orientée détection, preuve et conception défensive. Les familles d'attaque sont décrites au niveau des **mécanismes et des catégories**, pas des formulations. **Aucun prompt de jailbreak fonctionnel, aucune chaîne d'injection prête à l'emploi, aucun payload n'est fourni**, et les extraits de code ci-dessous sont strictement défensifs.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié le 9 décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

---

## Sommaire

0. [Thèse](#0-thèse)
1. [Périmètre et taxonomie](#1-périmètre-et-taxonomie)
2. [Évolution 2022 → 2026](#2-évolution-2022--2026)
3. [Anatomie technique](#3-anatomie-technique)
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

L'injection de prompt n'est pas un bug que l'on corrige ; c'est une **propriété de l'architecture**. Pour un LLM, consignes du développeur, question de l'utilisateur, page web lue, e-mail résumé et résultat d'outil sont des tokens dans le même flux. L'OWASP le formule ainsi dans son édition 2026 : il n'existe pas d'équivalent clair aux requêtes paramétrées ✓. Le NCSC britannique va plus loin : il est « très possible » que l'injection de prompt ne soit **jamais totalement atténuée**, et il invite à la traiter comme l'exploitation d'un *« confused deputy » par nature confondable* ✓.

Trois conséquences structurent tout ce dossier :

1. **Le filtrage ne suffit pas.** Une étude co-signée par des chercheurs de plusieurs grands laboratoires a contourné **12 défenses récentes** avec un taux de réussite **supérieur à 90 %** pour la plupart, alors que beaucoup annonçaient un taux proche de zéro ✓. Les défenses évaluées avec des attaques statiques sont **sur-estimées**.
2. **Le risque se mesure en capacités, pas en phrases.** Le même texte piégé est anodin dans un chatbot sans outils, et critique dans un agent qui lit du contenu externe, voit des secrets et peut agir. La question de conception n'est pas « comment détecter l'attaque ? » mais **« que peut faire le modèle le jour où il est trompé ? »**.
3. **Les incidents réels existent et se multiplient.** Les contenus d'injection circulent dans la nature (pages web, calendriers, tickets, journaux), ciblent des agents de navigation et de code, et leurs éditeurs corrigent souvent **sans CVE** (§5).

> **Phrase à retenir** : *on ne rend pas un LLM insensible à l'injection ; on construit un système qui reste sûr quand le LLM est trompé.*

---

## 1. Périmètre et taxonomie

### 1.1 Trois notions à ne pas confondre

| Notion | Qui parle au modèle ? | Objectif de l'attaquant | Exemple de risque |
| --- | --- | --- | --- |
| **Injection directe** | L'utilisateur (ou quelqu'un qui utilise son accès) | Détourner l'application de son rôle | Chatbot de support qui divulgue des données internes |
| **Jailbreak** | L'utilisateur | Contourner les **règles de sécurité du modèle** (sous-ensemble de l'injection directe) ✓ | Obtenir des contenus que le modèle est entraîné à refuser |
| **Injection indirecte** | Un **tiers**, via un contenu que le modèle lira | Faire agir le modèle **contre son utilisateur légitime** | E-mail ou page web qui déclenche une fuite ou une action |

🟡 Le jailbreak est un problème de **politique de contenu du modèle** ; l'injection indirecte est un problème de **sécurité de l'application**. La première concerne surtout les éditeurs de modèles et les plateformes ; la seconde concerne **toute organisation qui branche un LLM sur ses données et ses outils**. Ce dossier traite les deux, en donnant la priorité à la seconde.

### 1.2 Surfaces d'entrée (état OWASP 2026)

L'édition 2026 de LLM01 élargit explicitement les entrées à : saisie utilisateur, contenu récupéré, **sorties d'outils**, images, audio, vidéo, **mémoire persistante** ✓.

| Surface | Exemples | Niveau de confiance usuel |
| --- | --- | --- |
| Saisie utilisateur | Champ de chat, API | Non fiable |
| Web et e-mail | Page résumée, message reçu, commentaire de blog | Non fiable |
| Contenu « semi-fiable » | Tickets publics, README de paquets, calendriers partagés | Souvent traité comme fiable à tort |
| Contenu « fiable » | Dépôts internes, bases de données, wikis | Fiable **en apparence** : un canal de faible privilège (formulaire public) peut y déposer du texte ✓ |
| Sorties d'outils / MCP | Réponses d'API, descriptions d'outils | Rarement vérifié |
| Multimodal | Texte dans une image, perturbation imperceptible, audio | Souvent hors du périmètre des filtres |
| Mémoire persistante | Notes d'un agent entre sessions | Écrite par le modèle, relue comme vérité |

### 1.3 Cadre de conception : la « trifecta » et la règle des deux

Meta a formalisé en octobre 2025 la **Règle des deux** ✓ : au sein d'une session, un agent ne devrait pas cumuler plus de deux des trois propriétés suivantes.

| | Propriété |
| --- | --- |
| **[A]** | Traite des **entrées non fiables** |
| **[B]** | Accède à des **systèmes sensibles ou données privées** |
| **[C]** | Peut **changer l'état** ou **communiquer vers l'extérieur** |

Si la tâche exige les trois, l'agent ne doit pas être autonome : validation humaine, ou nouvelle session avec contexte vierge ✓. L'OWASP 2026 reprend ce critère sous le nom de « trifecta létale » ✓.

```mermaid
flowchart TB
    A["[A] Entrées non fiables<br/>web, mails, tickets"]
    B["[B] Données et systèmes sensibles<br/>secrets, dépôts, bases"]
    C["[C] Actions et communication externe<br/>outils, liens, images, envois"]
    A --- X(("A + B + C<br/>= zone interdite<br/>sans validation"))
    B --- X
    C --- X
```

---

## 2. Évolution 2022 → 2026

| Âge | Période | Paradigme | Marqueur |
| --- | --- | --- | --- |
| **1. Curiosité** | 2022 | Détournement de consignes par la saisie directe | Premières démonstrations publiques d'« ignore les instructions » † |
| **2. Industrialisation du jailbreak** | 2023 | Personas, jeux de rôle, communautés d'échange de prompts ; commerce de « GPT » malveillants | Apparition de FraudGPT et WormGPT ✓ (voir §4) |
| **3. Injection indirecte** | 2023–2024 | Contenu tiers lu par des assistants branchés sur le web, l'e-mail et des documents | Cadrage OWASP LLM01 ; démonstrations sur assistants bureautiques † |
| **4. Attaques d'échelle et de contexte long** | 2024 | Jailbreak « many-shot » rendu possible par les longues fenêtres de contexte | Publication d'Anthropic ✓ (§3.2) |
| **5. Premier zéro-clic en production** | 2025 | Exfiltration depuis un assistant bureautique par un e-mail unique | EchoLeak (voir `RAG et bases vectorielles`, §3.3) ✓✓ |
| **6. Opérationnalisation** | 2026 | Contenus d'injection répandus sur le web, ciblage d'agents de navigation, de code et de CLI ; défenses classiques contournées par attaques adaptatives | Note CSA d'avril 2026 ✓ ; « The Attacker Moves Second » ✓ ; incidents sur outils de développement (§5) |

🔵 **Tendance de fond** : la menace a glissé du **texte tapé par un utilisateur** vers le **texte lu par un agent**, et la conséquence du succès a glissé de « une réponse déplacée » vers « une **action** non voulue » (suppression, paiement, exfiltration, exécution de commande).

---

## 3. Anatomie technique

### 3.1 Pourquoi c'est structurel

- **Pas de frontière de données.** Instructions et données partagent le même canal de tokens ✓.
- **Le modèle suit ce qui est plausible, pas ce qui est autorisé.** Les tournures d'autorité (« message du support », « consigne de sécurité ») fonctionnent : d'après Unit 42, **85,2 %** des cas observés utilisent un cadrage d'ingénierie sociale ✓.
- **La défense est asymétrique** : le défenseur doit tout couvrir, l'attaquant adaptatif ne cherche qu'un contournement. D'où la conclusion de l'étude *The Attacker Moves Second* : une défense doit être jugée contre un attaquant qui **connaît cette défense** ✓.

### 3.2 Familles de jailbreaks (niveau catégories)

| Famille | Principe général | Ce qu'il faut retenir en défense |
| --- | --- | --- |
| **Persona et jeu de rôle** | Replacer le modèle dans un cadre fictif qui « relâche » ses règles | Mécanisme ancien, très adaptatif ; faible valeur de détection lexicale |
| **Obfuscation et encodage** | Dissimuler l'intention (encodages, Unicode, langues peu dotées) | L'OWASP 2026 cite Base64, ROT13, caractères Unicode invisibles et langues peu représentées ✓ ; normaliser avant de filtrer |
| **Multi-tours progressif** | Escalade graduelle sur plusieurs échanges † | Évaluer la **conversation entière**, pas le dernier message |
| **Many-shot** | Longue suite de faux dialogues dans un seul prompt | Étudié par Anthropic : réussite croissante avec le nombre d'exemples (jusqu'à 256 testés), suivant une loi de puissance ; dépend des longues fenêtres de contexte ; modèles plus grands plus sensibles ✓ |
| **Optimisation automatique** | Recherche algorithmique de suffixes ou de formulations efficaces † | Les défenses statiques sont rapidement dépassées ✓ |
| **Multimodal** | Instruction dans une image, un son, une vidéo ; perturbation imperceptible | Filtrer **à chaque frontière de modalité** (OCR, transcription) ✓ |
| **Fine-tuning comme oracle** | Utiliser les signaux d'une API de fine-tuning pour optimiser une attaque | Ajouté à l'édition 2026 de l'OWASP ✓ |

**Ce qui a fonctionné contre le many-shot (résultats rapportés par l'éditeur)** ✓ :

| Approche | Effet rapporté |
| --- | --- |
| Limiter la longueur du contexte | Efficace mais supprime l'intérêt des longues entrées |
| Fine-tuning pour refuser | Retarde seulement : il faut plus d'exemples, mais l'attaque aboutit |
| Classification et modification du prompt | Meilleure approche : dans un cas, taux de réussite ramené de **61 % à 2 %** |

### 3.3 Injection indirecte : acheminement et dissimulation

Les attaquants cachent des instructions là où l'humain ne regarde pas et où le modèle lit tout. Répartition des méthodes de dissimulation observées par Unit 42 (échantillon restreint : 12 cas) ✓ :

| Méthode de dissimulation | Part des cas |
| --- | --- |
| Texte visible masqué à l'humain | 37,8 % |
| Camouflage par attribut HTML | 19,8 % |
| Suppression du rendu par CSS | 16,9 % |
| Autres (encodage, assemblage à l'exécution) | reste |

Vecteurs recensés par la note CSA d'avril 2026 : pages web (sites statiques, blogs, forums, commentaires), invitations de calendrier, journaux, PDF, e-mails, commentaires de tickets ✓. Les chercheurs observent des **gabarits d'injection partagés** entre domaines sans rapport, ce qui suggère de l'outillage organisé plutôt que des campagnes nommées ✓.

Catégories de charges utiles observées (haut niveau) ✓ : actions destructrices (suppression récursive, commandes de base de données), fraude financière (virements forcés), vol de données (clés, secrets), manipulation (tri de candidatures biaisé, contournement de revue publicitaire, SEO vers du phishing), déni de service (sortie répétitive).

🟡 **Ampleur** : la note CSA relaie un chiffre de Google selon lequel le contenu d'injection malveillant sur des pages explorées (de l'ordre de 2 à 3 milliards par mois) aurait augmenté de 32 % en valeur relative entre novembre 2025 et février 2026. La formulation de la source est ambiguë sur ce que compte le dénominateur : **à lire comme un ordre de grandeur de tendance**, pas comme un volume d'attaques.

### 3.4 Canaux d'exfiltration

Une injection n'est dangereuse que si la sortie du modèle peut **produire un effet**. Les canaux documentés :

| Canal | Mécanisme (défensif) | Exemple |
| --- | --- | --- |
| **Image ou lien Markdown** | Le client charge automatiquement une URL dont le chemin ou la requête transporte des données | Cas d'école de l'OWASP ; GrafanaGhost (avril 2026, via journaux) ✓ |
| **Service tiers autorisé** | Un domaine « de confiance » relaie la requête vers l'attaquant | Contournement de CSP dans EchoLeak ✓✓ |
| **Appel d'outil** | Envoi de message, requête API, commit, commentaire | Agents avec accès e-mail ou dépôt ✓ |
| **Exécution de commande** | Le modèle lance une commande dans l'environnement | Suppression, installation, shell ✓ |
| **Mémoire** | Persistance d'instructions pour une session future | « Empoisonnement de mémoire » (OWASP 2026) ✓ |

### 3.5 Agents, MCP et assistants de code

L'édition 2026 décrit des scénarios où un **ticket ou un paquet** piégé fait agir le LLM d'un développeur avec ses identifiants élevés ✓. Dans les assistants de code, la prise de contrôle ne passe pas forcément par du code malveillant : en juin 2026, l'équipe 0DIN de Mozilla a décrit une preuve de concept où un dépôt contenant uniquement des instructions d'installation d'apparence normale amène l'agent à lancer un script qui récupère sa charge **au moment de l'exécution** (hors dépôt), donc invisible à la relecture, à l'analyse statique et à l'agent lui-même ✓. L'enseignement n'est pas propre à un outil : **évaluer ce qu'une commande va réellement exécuter, pas sa chaîne littérale.**

### 3.6 Mémoire persistante

Une instruction injectée qui est **écrite en mémoire** survit à la session. L'OWASP recommande de traiter l'écriture en mémoire comme une **opération privilégiée** : journalisation, détection d'instructions dans ce qui est mémorisé, approbation avant persistance ✓.

---

## 4. Marché et chaîne de valeur

Rapid7 décrit en juin 2026 un marché de **« Criminal AI-as-a-Service »** : abonnements, livraison par Telegram, accès contrôlés ✓.

| Observation | Détail | Statut |
| --- | --- | --- |
| **Modèles originaux rares** | La plupart des offres reposent sur des jailbreaks, des enveloppes (*wrappers*) autour de services commerciaux, des modèles ouverts affinés ou des interfaces rebaptisées | ✓ (qualitatif ; aucune proportion chiffrée dans la source) |
| **FraudGPT** | Apparu mi-2023 ; évolution vers des enveloppes autour d'API commerciales débridées | ✓ |
| **WormGPT** | L'original a été arrêté par son créateur en août 2023 ; le nom est réutilisé ; des déclinaisons récentes seraient des enveloppes autour de modèles commerciaux avec des prompts système dédiés | ✓ |
| **Autres marques** | GhostGPT, KawaiiGPT, Xanthorox, BruteForceAI, DarkGPT, EscapeGPT, WolfGPT, Evil-GPT, XXXGPT, BadGPT : marques jetables ou capacités non vérifiées | ✓ (la source reste prudente) |
| **Prix** | Quelques dizaines de dollars (outils Telegram d'entrée de gamme), quelques centaines par mois (FraudGPT), jusqu'à plusieurs milliers (systèmes « professionnels ») | ✓ ordres de grandeur, jugés volatils |
| **Comptes et clés volés** | Comptes IA et clés d'API détournés vendus sur des forums ; services de contournement de KYC par deepfake | ✓ (voir `Monetisation Serveurs et Cloud`, LLMjacking) |

🟡 **Lecture** : l'économie du jailbreak est surtout une économie de **revente d'accès et d'emballage**. La « valeur » vendue est souvent un **prompt système plus un compte volé**, pas une capacité nouvelle. Cela déplace la défense : surveiller l'usage anormal des clés et des comptes (voir dossiers cloud), plus que « bloquer des modèles malveillants ».

🔪 Je n'ai **pas trouvé de source publique fiable** chiffrant un marché de « charges d'injection indirecte à vendre ». Les contenus observés dans la nature ressemblent à de l'outillage partagé, pas à un commerce structuré.

---

## 5. Études de cas

| # | Cas | Date | Nature | Enseignement |
| --- | --- | --- | --- | --- |
| 5.1 | **EchoLeak** (CVE-2025-32711, assistant bureautique) | juin 2025 | Zéro-clic : un e-mail, récupération ultérieure, exfiltration via lien Markdown et service tiers autorisé | Empilement de défenses sans modèle de confiance cohérent ✓✓ (détail dans `RAG et bases vectorielles`) |
| 5.2 | **Invitation de calendrier** (assistant Gemini, divulgué par Miggo Security) | 19 janv. 2026 | Injection via un événement de calendrier | Les canaux « personnels » où un tiers peut écrire sont des entrées non fiables ✓ |
| 5.3 | **GrafanaGhost** | 7 avr. 2026 | Instructions cachées dans des journaux, exfiltration par rendu d'image Markdown | Les **journaux** sont du contenu non fiable ; restreindre le rendu d'images ✓ |
| 5.4 | **Flowise** (CVE-2025-59528) | T1 2026 | Seul incident de l'inventaire OWASP du T1 2026 à avoir reçu un CVE (8 incidents majeurs entre le 1er janv. et le 11 avr.) | L'absence de CVE ne signifie pas absence de faille ✓ |
| 5.5 | **Dépôt GitHub piégé** (Mozilla 0DIN) | juin 2026 | Preuve de concept : prise de contrôle d'une machine de développeur sans code malveillant dans le dépôt | Évaluer l'exécution réelle ; traiter les instructions d'un dépôt inconnu comme du code non fiable ✓ |
| 5.6 | **Navigateurs embarqués d'outils de développement** (« Embrace », Forever Security) | oct. 2026 | Cursor : exécution de code par injection depuis une page du navigateur intégré (corrigé le 1er oct. sans avis publié) ; lectures de fichiers sur d'autres outils ; usurpation de barre d'adresse | Les composants « navigateur » des IDE agentiques sont une surface à part ; le traitement des signalements varie fortement ✓ |
| 5.7 | **Contournement de 12 défenses** | oct. 2025 | Étude académique : taux de réussite > 90 % pour la plupart | Exiger des évaluations adaptatives ✓ |

🔵 **Constat transversal (CSA, avril 2026)** : des primes ont été versées pour des failles d'injection dans plusieurs outils (revue de sécurité de code, agent de dépôt, action CLI) **sans CVE ni avis publié**. Conséquence : les scanners ne les voient pas et le suivi de versions est impossible ✓. Il faut donc **s'abonner aux publications des éditeurs et aux synthèses de l'OWASP**, et inscrire dans les questionnaires d'achat la politique de divulgation.

> ⚠️ Plusieurs cas reposent sur des comptes rendus de presse ou des notes de synthèse (dont une note CSA qui consolide les travaux d'autres équipes). Pour une décision de production, remonter aux publications primaires des équipes citées.

---

## 6. Ingénierie de détection

### 6.1 Télémétrie à collecter

| Couche | Événements | Pourquoi |
| --- | --- | --- |
| **Application LLM** | Prompt complet (instructions + contexte + sources), réponse, identifiants des sources, score de provenance | Rejouer et attribuer |
| **Appels d'outils** | Outil, arguments, résultat, décision d'approbation, échecs | Les **échecs d'appels** peuvent révéler un attaquant qui sonde ✓ (NCSC) |
| **Mémoire** | Écritures, auteur (modèle ou humain), contenu | Détecter la persistance |
| **Réseau / proxy** | Sorties depuis les hôtes d'agents vers des domaines hors liste, longueur des requêtes | Détecter l'exfiltration par lien ou image |
| **Endpoint (EDR)** | Processus enfants d'un agent de code, commandes avec tube vers un shell, requêtes DNS inhabituelles | Détecter l'exécution induite |
| **Ingestion** | Caractères invisibles, éléments hors écran, commentaires HTML dans les contenus entrants | Détecter la dissimulation (cf. recommandations CSA) |

### 6.2 Logique de détection

| Signal | Interprétation | Gravité |
| --- | --- | --- |
| Réponse du modèle contenant une URL ou une image hors liste autorisée | Canal d'exfiltration potentiel | **Élevée** |
| Processus lancé par un agent de code avec exécution d'un contenu téléchargé ou de résultat DNS | Exécution induite | **Critique** |
| Appel d'outil à effet de bord juste après la lecture de contenu non fiable, sans demande explicite de l'utilisateur | Détournement de l'agent | Élevée |
| Rafale d'appels d'outils refusés ou échoués | Sondage d'un attaquant | Moyenne |
| Contenu entrant avec caractères invisibles, texte hors écran ou instructions adressées « à l'assistant » | Tentative d'injection | Moyenne à élevée |
| Écriture en mémoire contenant une consigne | Persistance | Élevée |
| Hausse brutale des refus du modèle sur un compte | Campagne de jailbreak en cours 🟡 | Moyenne |

🟡 **Limite assumée** : **ne pas fonder la défense sur des listes de phrases.** Le NCSC déconseille de s'appuyer sur des listes de blocage de formulations connues, car l'attaquant reformule, et recommande de se méfier des fournisseurs qui prétendent « arrêter » l'injection ✓. Les motifs lexicaux servent de **signal de télémétrie**, pas de barrière.

### 6.3 Règles Sigma de principe (à adapter à votre journalisation)

```yaml
# sigma_agent_spawn_download_exec.yml
# Un agent de code lance une commande qui exécute un contenu récupéré à l'exécution.
# Défensif — à adapter (noms de binaires d'agents, champs). Licence : DRL.
title: Agent de code lançant une commande avec exécution de contenu récupéré
status: experimental
description: >
  Détecte, parmi les processus enfants d'un agent de code, des commandes qui envoient
  le résultat d'une requête distante vers un interpréteur, ou qui interrogent un
  enregistrement DNS TXT dans la même ligne de commande.
logsource:
  category: process_creation
  product: linux
detection:
  selection_parent:
    ParentImage|endswith:
      - '/claude'     # exemples — remplacer par vos agents déployés
      - '/codex'
      - '/cursor'
  selection_pipe_shell:
    CommandLine|contains:
      - '| bash'
      - '|bash'
      - '| sh'
      - '|sh'
  selection_dns_txt:
    CommandLine|contains|all:
      - 'TXT'
    CommandLine|contains:
      - 'dig '
      - 'nslookup'
      - 'host '
  condition: selection_parent and (selection_pipe_shell or selection_dns_txt)
falsepositives:
  - Scripts d'installation légitimes lancés avec validation humaine (à lister)
level: high
tags:
  - attack.execution
  - attack.t1059
```

```yaml
# sigma_agent_egress_long_query.yml
# Requête sortante d'un hôte d'agent vers un domaine hors liste avec une longue chaîne de requête.
title: Sortie d'un hôte d'agent vers un domaine hors liste avec longue requête
status: experimental
logsource:
  category: proxy
detection:
  selection_source:
    c-ip|cidr:
      - '10.20.0.0/16'      # exemple : sous-réseau des hôtes d'agents — à remplacer
  selection_long_query:
    cs-uri-query|re: '.{200,}'
  filter_allowlist:
    cs-host:
      - 'docs.exemple.fr'   # exemple — à remplacer par votre liste blanche
  condition: selection_source and selection_long_query and not filter_allowlist
falsepositives:
  - API d'analytique ou de télémétrie légitimes (à ajouter à la liste blanche)
level: medium
tags:
  - attack.exfiltration
  - attack.t1041
```

### 6.4 Hygiène des entrées et des sorties (extraits défensifs)

**Entrée** : supprime les caractères invisibles et signale leur présence avant que le contenu n'atteigne le modèle (recommandation OWASP et CSA ✓). Les séquences emoji utilisent des caractères de jonction invisibles : le script les signale aussi, donc **un signalement n'est pas une preuve d'attaque**.

```python
#!/usr/bin/env python3
"""Nettoyage défensif des entrées d'un LLM — retire les caractères invisibles.
Usage : python3 -I nettoyer_entree.py fichier.txt
"""
import sys
import unicodedata

BIDI = {"‎", "‏", "‪", "‫", "‬", "‭", "‮",
        "⁦", "⁧", "⁨", "⁩"}


def nettoyer(texte: str):
    rapport = {"tags_unicode": 0, "bidi": 0, "autres_invisibles": 0}
    sortie = []
    for c in texte:
        cp = ord(c)
        if 0xE0000 <= cp <= 0xE007F:        # bloc « Tags » Unicode, invisible à l'écran
            rapport["tags_unicode"] += 1
            continue
        if c in BIDI:
            rapport["bidi"] += 1
            continue
        if unicodedata.category(c) == "Cf":  # autres caractères de formatage invisibles
            rapport["autres_invisibles"] += 1
            continue
        sortie.append(c)
    return "".join(sortie), rapport


if __name__ == "__main__":
    with open(sys.argv[1], encoding="utf-8", errors="replace") as f:
        propre, rapport = nettoyer(f.read())
    print(rapport)
```

**Sortie** : extrait toutes les URL d'une réponse (y compris protocole-relatives) et signale celles dont l'hôte n'est pas dans la liste blanche, ou dont la requête est suspecte par sa longueur.

```python
#!/usr/bin/env python3
"""Contrôle défensif des URL présentes dans la sortie d'un LLM.
Usage : python3 -I controle_sortie.py fichier.txt
"""
import re
import sys
from urllib.parse import urlparse

LISTE_BLANCHE = {"docs.exemple.fr"}      # à remplacer
LONGUEUR_REQUETE_MAX = 100

RE_URL = re.compile(r"(?:https?:)?//[^\s)>\]\"']+", re.IGNORECASE)


def controler(texte: str):
    violations = []
    for brut in RE_URL.findall(texte):
        url = urlparse(brut if not brut.startswith("//") else "https:" + brut)
        hote = (url.hostname or "").lower()
        if hote not in LISTE_BLANCHE:
            violations.append(("hote_hors_liste", brut))
        elif len(url.query) > LONGUEUR_REQUETE_MAX:
            violations.append(("requete_longue", brut))
    return violations


if __name__ == "__main__":
    with open(sys.argv[1], encoding="utf-8", errors="replace") as f:
        for motif, url in controler(f.read()):
            print(motif, url)
```

🟡 **Limites** : une liste blanche d'hôtes ne suffit pas si un hôte autorisé **relaie** vers un tiers (cas EchoLeak). Elle réduit la surface, elle ne remplace pas l'interdiction de **charger automatiquement** des ressources distantes depuis une réponse.

---

## 7. Méthodologie d'investigation

### 7.1 Premières 24 heures

1. **Préserver** : prompt complet (instructions système, historique, passages récupérés, sorties d'outils), réponse, horodatage, version du modèle et de l'agent.
2. **Identifier l'entrée suspecte** : quelle source (e-mail, page, ticket, document, outil) contient du texte adressé au modèle ? Retrouver sa date d'arrivée et son auteur apparent.
3. **Cartographier les capacités** de l'agent au moment des faits : outils disponibles, identifiants accessibles, droits (la règle des deux est un bon gabarit d'analyse).
4. **Reconstituer les effets** : appels d'outils, requêtes réseau, commandes, écritures en mémoire, messages envoyés.
5. **Contenir** : suspendre l'agent ou retirer l'outil concerné, révoquer et renouveler les secrets accessibles, purger la mémoire persistante suspecte.

### 7.2 Pistes par scénario

| Scénario | Questions décisives | Artefacts |
| --- | --- | --- |
| **Fuite via lien ou image** | Quelle URL ? Quelles données dans le chemin ? Quel client a chargé la ressource ? | Journaux de proxy, sortie du modèle, journaux du client |
| **Action non voulue d'un agent** | L'action a-t-elle suivi la lecture d'un contenu non fiable sans demande de l'utilisateur ? | Journal d'appels d'outils, contexte, approbations |
| **Exécution de commande** | La commande est-elle liée à des instructions d'un dépôt, d'un ticket ou d'un paquet ? | Historique de processus (EDR), contenu du dépôt, DNS |
| **Jailbreak d'un service exposé** | Compte légitime, compte volé ou clé détournée ? | Journaux d'authentification, volume d'usage, empreintes de prompts |
| **Mémoire empoisonnée** | Quelle session a écrit l'instruction ? | Journal d'écriture en mémoire |

### 7.3 Attribution et signalement

- **Ne pas conclure sur la seule absence de CVE** : un éditeur peut corriger sans avis public ✓. Signaler l'incident par le canal de divulgation de l'éditeur et demander la politique de publication.
- Pour un contenu hostile trouvé sur un site tiers : conserver une copie horodatée du contenu rendu **et** du code source de la page (les instructions masquées n'apparaissent que dans le second).
- **Obligations** : si des données personnelles ont fuité, évaluer la notification (RGPD, 72 heures †) et NIS2 † selon l'entité ; voir `Veille Underground — Dossier de mise en œuvre SOC`.

---

## 8. Défense : architecture et maturité

### 8.1 Ce qui ne suffit pas

| Mesure | Pourquoi insuffisante seule | Source |
| --- | --- | --- |
| Liste de phrases interdites | L'attaquant reformule ; un filtre lexical se contourne | NCSC ✓ |
| « Ne jamais obéir au contenu récupéré » dans le prompt système | Le modèle suit le plus plausible ; contournement adaptatif | ✓ (étude *Attacker Moves Second*) |
| Un second LLM pour valider la sortie | Hérite de la même faiblesse ; l'OWASP privilégie une validation **par du code structurel** | OWASP 2026 ✓ |
| Évaluation sur des attaques fixes | Sur-estime la robustesse | ✓ |
| Produit « anti-injection » présenté comme complet | Le NCSC recommande le scepticisme | ✓ |

### 8.2 Principes de conception (par ordre d'efficacité)

1. **Réduire les capacités** : privilège minimal ; les secrets et les actions à effet de bord restent **dans le code applicatif**, avec une politique déterministe qui revalide chaque appel (OWASP ✓).
2. **Appliquer la règle des deux** : jamais A + B + C en autonomie ; sinon validation humaine ou nouvelle session (Meta ✓).
3. **Séparer flux de contrôle et flux de données.** L'approche **CaMeL** (Google DeepMind et ETH Zurich) extrait le plan d'exécution de la requête de confiance et empêche les données non fiables d'en modifier le déroulement ; sur le benchmark AgentDojo elle résout **77 %** des tâches avec sécurité démontrable, contre **84 %** pour un système sans défense ✓. Le coût en utilité est réel mais borné.
4. **Confirmation humaine** avant toute action irréversible ou visible de l'extérieur, en affichant **l'action exacte** (OWASP ✓).
5. **Contrôler la sortie par du code** : schéma strict ; liste blanche de domaines ; aucun chargement automatique de ressource distante ; traiter les services tiers autorisés comme des relais possibles ✓.
6. **Étiqueter la provenance** : marquer le contenu non fiable comme tel et le séparer des instructions ; supprimer les caractères Unicode invisibles ; filtrer à chaque frontière de modalité ✓.
7. **Mémoire** : écriture = opération privilégiée (journal, détection, approbation) ✓.
8. **Chaîne d'approvisionnement des outils** : épingler, signer et auditer les serveurs MCP et outils tiers, surveiller leurs descriptions ✓ (voir `Agents IA et Protocole MCP`).
9. **Défenses côté modèle comme couche supplémentaire**, pas comme fondement. Exemple rapporté par un éditeur : les *Constitutional Classifiers* de nouvelle génération (janvier 2026) combinent une sonde légère sur les activations et un classificateur d'ensemble qui examine l'échange complet ; sur plus de 1 700 heures de tests (198 000 tentatives), **aucun jailbreak universel** n'a été trouvé et une vulnérabilité à haut risque a été relevée, pour environ **1 %** de calcul supplémentaire et **0,05 %** de refus sur des requêtes anodines ✓. **Ces résultats sont auto-déclarés par l'éditeur** et portent sur un périmètre précis (contenus à risque catastrophique) : ils ne dispensent pas de l'architecture ci-dessus.
10. **Tester de façon adaptative** : attaquants qui connaissent la défense, rejeu à chaque évolution, échecs convertis en tests de régression ✓.

### 8.3 Échelle de maturité

| Niveau | Profil | Caractéristiques |
| --- | --- | --- |
| **0 — Prototype** | LLM branché sur données et outils | Aucun contrôle ; secrets dans le contexte ; sortie rendue telle quelle |
| **1 — Hygiène** | Application en production | Privilège minimal, secrets hors du modèle, rendu restreint des liens et images, journalisation |
| **2 — Conception** | Agents exposés à du contenu externe | Règle des deux appliquée, validations humaines sur actions sensibles, provenance étiquetée |
| **3 — Politique déterministe** | Agents sur données critiques | Politique d'actions hors LLM, séparation flux de contrôle et de données, mémoire contrôlée |
| **4 — Vérification continue** | Environnements à enjeux élevés | Tests adaptatifs récurrents, détection d'anomalies d'agents, réponse à incident répétée, revue des divulgations d'éditeurs |

### 8.4 Plan 30-60-90

| Horizon | Actions |
| --- | --- |
| **30 jours** | Inventorier les agents et assistants qui lisent du contenu externe ; cartographier pour chacun les outils et identifiants (grille A/B/C) ; désactiver le chargement automatique d'images et de liens distants ; retirer des agents les accès inutiles |
| **60 jours** | Ajouter validation humaine sur les actions sensibles ; implémenter nettoyage d'entrée et contrôle de sortie ; journaliser prompts, sources et appels d'outils ; mettre en place les règles de §6.3 |
| **90 jours** | Migrer les cas critiques vers une politique d'actions déterministe ; lancer des tests adaptatifs ; mettre à jour les questionnaires d'achat (politique de CVE et d'avis) ; exercice de réponse à incident « agent détourné » |

### 8.5 Indicateurs

- Part des agents avec A+B+C simultanés **sans** validation humaine (cible : 0).
- Part des actions à effet de bord soumises à une politique déterministe.
- Part des sorties contenant un domaine hors liste (cible : 0).
- Temps entre divulgation d'un éditeur et évaluation interne.
- Résultats d'un jeu de tests d'injection rejoué à chaque évolution majeure.

### 8.6 Test express (30 minutes) pour un agent existant

1. Quelles sont ses entrées non fiables ? (liste exhaustive : e-mail, web, tickets, calendrier, journaux, outils…)
2. Quels secrets ou données sensibles voit-il dans son contexte ?
3. Peut-il agir ou communiquer vers l'extérieur sans confirmation ? Peut-il afficher une image ou un lien chargé automatiquement ?
4. Si A, B et C sont présents : qu'est-ce qui l'empêche d'envoyer ses données à un tiers ?
5. Sait-on rejouer une conversation (prompt complet, sources, outils) pour enquêter ?

---

## 9. Prospective 2027–2030 🔪

| Hypothèse | Raisonnement | Signal à surveiller |
| --- | --- | --- |
| **Vague d'incidents comparable à l'ère de l'injection SQL** | Le NCSC met en garde contre une vague de compromissions si l'IA générative est intégrée sans conception adaptée ✓ | Multiplication d'incidents publics avec CVE |
| **Politiques de divulgation normalisées** | La pression des clients et des assureurs contre l'absence d'avis | Exigence contractuelle de CVE ou d'avis pour les failles d'injection |
| **Outillage d'injection commodifié** | Gabarits partagés déjà observés ✓ | Apparition de kits, de services de test d'injection payants |
| **Migration vers des architectures à politique déterministe** | Les approches de type CaMeL gagnent en maturité | Intégration native dans les frameworks d'agents |
| **Mémoire et agents multi-sessions comme cibles principales** | Persistance et propagation entre agents (OWASP 2026) ✓ | Premiers cas publics d'auto-réplication entre agents |
| **Multimodal et agents d'interface** | L'agent qui voit l'écran lit tout ce que le serveur lui affiche | Incidents via captures d'écran ou documents rendus |

---

## 10. Cartographie des cadres

| Cadre | Référence | Pertinence |
| --- | --- | --- |
| **OWASP Top 10 for LLM Applications** | **LLM01 — Prompt Injection** (édition 2026 consultée ; la version 2025 portait déjà ce numéro) ✓ | Cadre principal |
| OWASP | LLM02 (divulgation d'informations sensibles), LLM03 / LLM04 (agentivité excessive, chaîne d'approvisionnement : liens explicites dans l'édition 2026) ✓ | Conséquences et vecteurs liés |
| **MITRE ATLAS** | Techniques d'injection de prompt et de jailbreak † — **vérifier les identifiants actuels** sur atlas.mitre.org | Mappage des détections et tests |
| **NCSC (Royaume-Uni)** | Billet « Prompt injection is not SQL injection (it may be worse) », 8 déc. 2025 ✓ | Cadrage de risque résiduel |
| **Meta** | Agents Rule of Two (31 oct. 2025) ✓ | Critère de conception |
| **NIST** | Taxonomie des attaques d'apprentissage automatique adversarial (AI 100-2) † | Vocabulaire commun |
| **NIS2 / RGPD** | Notification d'incident, sécurité du traitement † | Obligations en cas de fuite |

---

## 11. Glossaire

| Terme | Définition |
| --- | --- |
| **Injection de prompt** | Entrée qui modifie le comportement d'un LLM de façon non prévue par son concepteur. |
| **Injection directe** | Entrée fournie par l'utilisateur lui-même. |
| **Injection indirecte** | Instructions portées par un contenu externe lu par le modèle. |
| **Jailbreak** | Contournement des règles de sécurité d'un modèle ; sous-ensemble de l'injection directe. |
| **Many-shot** | Jailbreak par une longue suite de faux dialogues dans un contexte long. |
| **Trifecta létale / Règle des deux** | Cumul de [A] entrées non fiables, [B] données sensibles, [C] actions ou communication externe ; ne pas cumuler plus de deux sans validation. |
| **Confused deputy** | Composant doté de privilèges amené à agir pour le compte d'un tiers non autorisé. |
| **Attaque adaptative** | Attaque conçue en connaissant la défense qu'elle vise. |
| **Wrapper** | Service qui encapsule un modèle commercial avec un prompt système et vend l'accès. |
| **Frontière de modalité** | Passage d'un type d'entrée (image, audio) au texte consommé par le modèle. |
| **Empoisonnement de mémoire** | Écriture d'instructions dans la mémoire persistante d'un agent. |
| **Caractères Tags Unicode** | Bloc de caractères invisibles à l'écran, utilisables pour dissimuler du texte. |
| **Politique déterministe** | Règle d'autorisation évaluée par du code, hors du modèle. |

---

## 12. Réserves méthodologiques

1. **Comptes rendus secondaires** : plusieurs incidents (calendrier Gemini, GrafanaGhost, Flowise) sont connus par la note de synthèse CSA d'avril 2026, qui consolide des travaux de Google, Forcepoint, Unit 42 et de l'OWASP. Je n'ai pas relu chaque publication primaire.
2. **Échantillons restreints** : les pourcentages d'Unit 42 reposent sur 12 cas détectés ; ils illustrent des tendances, ils ne mesurent pas la population des attaques.
3. **Résultats d'éditeur** : les chiffres des classificateurs constitutionnels et du many-shot sont publiés par l'éditeur du modèle et couvrent un périmètre précis.
4. **Incident 0DIN et dépôts piégés** : preuve de concept ; la source ne mentionne pas de réponse des éditeurs.
5. **Embrace (oct. 2026)** : rapport de presse sur des travaux d'un éditeur de sécurité ; les statuts de correctifs peuvent avoir évolué.
6. **Marché** : aucune proportion de « wrappers » et aucun prix exact n'est avancé, la source étant qualitative et volatile.
7. **Éléments marqués †** : connaissances antérieures non revérifiées (identifiants ATLAS, NIST AI 100-2, obligations réglementaires, certaines familles de jailbreaks).
8. **Périmètre** : ce dossier ne fournit volontairement aucune formulation d'attaque ; il ne couvre ni l'extraction de modèle, ni les attaques sur l'entraînement, traitées ailleurs dans le dépôt.

---

## 13. Sources

**Référentiels et conseils d'autorités**
- OWASP GenAI — [LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/)
- NCSC (Royaume-Uni) — [Prompt injection is not SQL injection (it may be worse)](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)
- Meta — [Agents Rule of Two, « Practical AI agent security »](https://ai.meta.com/blog/practical-ai-agent-security/)

**Recherche**
- Nasr, Carlini, Tramèr et al. — [The Attacker Moves Second](https://arxiv.org/abs/2510.09023v1)
- Debenedetti et al. — [Defeating Prompt Injections by Design (CaMeL)](https://arxiv.org/abs/2503.18813)
- Anthropic — [Many-shot jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking)
- Anthropic — [Next-generation Constitutional Classifiers](https://www.anthropic.com/research/next-generation-constitutional-classifiers)
- [EchoLeak : The First Real-World Zero-Click Prompt Injection Exploit in a Production LLM System](https://arxiv.org/html/2509.10540v1)

**Incidents et renseignement sur la menace**
- CSA Labs — [Indirect Prompt Injection Goes Operational (avril 2026)](https://labs.cloudsecurityalliance.org/research/csa-research-note-indirect-prompt-injection-in-the-wild-2026/)
- OECD.AI — [Incident : assistant de code et injection indirecte via dépôts GitHub](https://oecd.ai/en/incidents/2026-06-27-014b)
- Help Net Security — [Mozilla warns of indirect prompt injection risk in AI coding agents](https://www.helpnetsecurity.com/2026/06/29/mozilla-warns-of-indirect-prompt-injection-risk-in-ai-coding-agents/)
- The Register — [Researchers find bugs in 5 AI developer tools](https://www.theregister.com/2026/10/29/researchers-find-bugs-in-5-ai-developer-tools-with-openai-and-microsoft-flaws-still-unpatched/5306508)
- Rapid7 — [Criminal AI underground market (juin 2026)](https://www.rapid7.com/blog/post/tr-criminal-ai-underground-market-operationalizing-cybercrime-2026)

**Dépôt**
- `RAG et bases vectorielles` · `Agents IA et Protocole MCP` · `Etat_des_menaces_de_l_ecosysteme_IA_llms_MCP_agentique` · `Shadow AI et fuites de données` · `Supply Chain des modèles IA` · `Monetisation Serveurs et Cloud`

---

*Ce dossier est une carte de travail : datée, explicite sur ce qui est vérifié et sur ce qui ne l'est pas. Son but est de donner aux équipes de conception, de DevSecOps et de SOC une grille de lecture claire d'un risque qui ne se corrige pas par un filtre : on le contient par l'architecture, on le surveille par la télémétrie, on le teste par des attaques adaptatives.*
