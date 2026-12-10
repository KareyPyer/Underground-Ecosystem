# Attaques sur la confidentialité des modèles — Extraction, distillation illicite, mémorisation et fuites de prompts

**Dossier technique défensif · Édition du 10 décembre 2026 · TLP:CLEAR**

> **Cohérence du dépôt** : ce document complète `Injection de prompt et jailbreaks` (qui traite ce que l'on *fait dire* au modèle) et `RAG et bases vectorielles` (qui traite les fuites par la couche de récupération). Ici, on traite ce que l'on *extrait du modèle lui-même* : ses capacités, ses paramètres, ses données d'entraînement, ses instructions cachées et les informations qui transitent vers lui. Il s'articule avec `Supply Chain des modèles IA` (vol d'artefacts), `Shadow AI et fuites de données` (fuites côté utilisateurs) et `Monetisation Serveurs et Cloud` (abus de comptes et de clés).

> **Posture** : analyse d'architecte et d'investigateur, orientée détection, preuve et conception défensive. Les attaques sont décrites au niveau des **mécanismes publiés** dans la littérature et les rapports d'éditeurs. **Aucune procédure d'extraction pas à pas, aucun script d'attaque, aucun prompt d'extraction n'est fourni.** Les scripts ci-dessous analysent *vos propres* journaux et *vos propres* jeux de données.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié le 10 décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

---

## Sommaire

0. [Thèse](#0-thèse)
1. [Périmètre et taxonomie](#1-périmètre-et-taxonomie)
2. [Évolution 2016 → 2026](#2-évolution-2016--2026)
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

Un modèle déployé derrière une API est un **oracle** : chaque réponse transporte de l'information sur ce qu'il sait, sur la façon dont il est construit, sur ce sur quoi il a été entraîné et sur ce qu'on lui a demandé de cacher. Quatre idées structurent ce dossier :

1. **La distillation illicite est devenue industrielle.** Anthropic rapporte en février 2026 plus de 16 millions d'échanges passés par environ 24 000 comptes frauduleux ✓, puis, en septembre 2026, près de 200 millions d'échanges répartis sur cinq campagnes ✓. Google observe le même phénomène côté Gemini (plus de 100 000 requêtes dans une seule campagne) ✓. **Ces chiffres viennent des éditeurs visés** (§12).
2. **On peut voler une partie du modèle pour quelques dizaines de dollars, pas le modèle entier.** L'attaque de Carlini et al. récupère la couche de projection finale de modèles OpenAI pour moins de 20 $ (Ada et Babbage) ✓. C'est un fragment, mais il révèle la largeur cachée du modèle et ouvre d'autres attaques.
3. **« Mémoriser » n'est pas « fuir », et « fuir » n'est pas « être détectable ».** L'inférence d'appartenance sur les LLM pré-entraînés est faible dans la plupart des cas ✓, alors que l'extraction de données d'entraînement est démontrée sur des modèles de production ✓. Les mesures de confidentialité à un seul chiffre sont trompeuses ✓.
4. **Le prompt système n'est pas un secret.** L'OWASP l'écrit explicitement : il ne doit contenir aucun identifiant et ne doit pas servir de contrôle de sécurité ✓.

> **Phrase à retenir** : *tout ce que votre API renvoie est une donnée d'entraînement potentielle pour un concurrent ; tout ce que votre modèle a vu est une donnée potentiellement récupérable ; tout ce que vous mettez dans un prompt peut être lu.*

---

## 1. Périmètre et taxonomie

### 1.1 Les actifs à protéger

| Actif | Exemple | Comment il fuit |
| --- | --- | --- |
| **Capacités du modèle** (propriété intellectuelle) | Raisonnement, usage d'outils, programmation | Distillation illicite à grande échelle |
| **Paramètres** | Couche de sortie, poids | Extraction partielle par l'API ; vol direct des fichiers † |
| **Données d'entraînement ou d'affinage** | Textes mémorisés, données personnelles, secrets | Extraction par mémorisation |
| **Appartenance** | « Ce document figurait-il dans l'entraînement ? » | Inférence d'appartenance |
| **Instructions et configuration** | Prompt système, règles métier, traces de raisonnement | Extraction de prompt, coercition du raisonnement |
| **Métadonnées de l'usage** | Sujet d'une conversation | Canaux auxiliaires (taille et timing du trafic) |

### 1.2 Familles d'attaques

| Famille | Cible | Accès requis | Ce qui fuit | Gravité typique |
| --- | --- | --- | --- | --- |
| **Extraction de modèle (couche de sortie)** | Paramètres | API exposant logits, logprobs ou biais de logits | Largeur cachée, matrice de projection (à une symétrie près) ✓ | Moyenne (fragment) |
| **Distillation illicite** | Capacités | Accès API en volume, souvent via comptes multiples | Comportement du modèle, utilisé pour entraîner un élève ✓ | **Élevée** pour les éditeurs |
| **Extraction de données d'entraînement** | Données | Requêtes en boîte noire | Séquences mémorisées ✓ | Élevée si PII ou secrets |
| **Inférence d'appartenance** | Données | Scores de perte ou sorties | Présence d'un document dans l'entraînement ✓ | Variable ; peu fiable en pratique |
| **Inversion de modèle / d'attributs** | Données | Sorties ou accès modèle † | Reconstruction d'attributs † | Variable |
| **Extraction de prompt système** | Instructions | Conversation normale | Règles, outils, secrets mal placés ✓ | Moyenne à élevée selon le contenu |
| **Canal auxiliaire** | Métadonnées | Observation du trafic chiffré | Sujet d'une conversation ✓ | Moyenne |
| **Vol direct des poids** | Paramètres | Intrusion, initié, supply chain † | Poids complets | Critique ; voir `Supply Chain des modèles IA` |

### 1.3 Le modèle comme oracle

```mermaid
flowchart LR
    A["Acteur hostile<br/>comptes multiples, proxys"] -->|"requêtes en volume"| API["API du modèle"]
    API -->|"texte"| T["Sorties textuelles"]
    API -->|"logprobs, biais de logits"| L["Distributions de tokens"]
    API -->|"traces de raisonnement"| R["Raisonnement détaillé"]
    API -->|"latence, taille des paquets"| S["Trafic observé"]
    T --> D["Modèle élève<br/>(distillation)"]
    R --> D
    L --> X["Reconstruction partielle<br/>de la couche de sortie"]
    S --> I["Inférence du sujet<br/>d'une conversation"]
    M["Modèle entraîné sur<br/>des données sensibles"] -->|"mémorisation"| T
```

🟡 **Distinction utile** : la distillation n'est pas mauvaise en soi. Anthropic la décrit comme une pratique légitime (entraîner un modèle plus petit sur les sorties d'un plus puissant) qui devient illicite quand un concurrent l'utilise pour acquérir des capacités sans autorisation et en violation des conditions d'usage ✓.

---

## 2. Évolution 2016 → 2026

| Âge | Période | Paradigme | Marqueur |
| --- | --- | --- | --- |
| **1. Modèles de classification** | 2016–2019 | Extraction de modèles par interrogation d'API de prédiction ; fuite de séquences mémorisées | Travaux fondateurs † ; cas « Proof Pudding » (CVE-2019-20634), où des données exposées ont permis l'extraction d'un modèle et le contournement de filtres e-mail ✓ |
| **2. Mémorisation des LLM** | 2021–2022 | Extraction de séquences d'entraînement de modèles de langage | Relations log-linéaires entre mémorisation, taille du modèle, doublons et contexte † (Carlini et al., 2022) |
| **3. Extraction sur modèles de production** | 2023–2024 | Attaque par « divergence » sur un modèle aligné ; récupération de la couche de sortie | Attaque par divergence : données émises à un rythme **150 fois** supérieur au comportement normal ✓ ; extraction de la couche de projection pour moins de 20 $ ✓ ; fuite de la dimension cachée par les logits ✓ |
| **4. Doute scientifique et canaux auxiliaires** | 2024–2025 | Les attaques d'appartenance « marchent-elles » ? ; fuites par le trafic | Étude montrant que l'inférence d'appartenance dépasse à peine le hasard sur les LLM pré-entraînés ✓ ; *Whisper Leak* (Microsoft, nov. 2025) ✓ ; OWASP LLM07 (2025) ✓ ; taxonomie NIST AI 100-2 (mars 2025) ✓ |
| **5. Industrialisation de la distillation** | 2026 | Campagnes massives par comptes frauduleux ; coercition du raisonnement | Rapport GTIG (12 fév.) ✓ ; Anthropic (23 fév., 10 sept., 12 oct.) ✓✓ |

🔵 **Tendance de fond** : la menace a glissé du **fragment technique** (récupérer une couche) vers la **capture économique** (reproduire des capacités entières à partir de comportements observés). Elle touche surtout les fournisseurs de modèles, mais les organisations qui affinent des modèles sur leurs propres données portent un risque distinct, celui de la mémorisation.

---

## 3. Anatomie technique

### 3.1 Ce que chaque canal de sortie laisse passer

| Canal | Ce qu'il peut révéler | Mesure défensive |
| --- | --- | --- |
| **Texte final** | Comportement, style, capacités (matière première de la distillation) | Quotas, détection de comportement, conditions d'usage |
| **Probabilités de tokens (logprobs)** | Informations sur la couche de sortie ; hausse de l'efficacité de l'extraction ✓ | Restreindre ; **ne suffit pas seule** ✓ |
| **Biais de logits (`logit_bias`)** | Route principale de l'extraction de la couche de sortie ✓ | Désactiver ou limiter fortement ✓ |
| **Traces de raisonnement** | Chaînes de pensée utilisables pour l'entraînement et l'apprentissage par renforcement ✓ | Résumer, masquer, classer les tentatives de coercition ✓ |
| **Latence et volume de tokens** | Sujet d'une conversation (par un observateur du réseau) ✓ | Remplissage aléatoire des flux ✓ |
| **Métadonnées de compte** | Coordination entre comptes (paiements, adresses, horaires) ✓ | Détection de grappes |

### 3.2 Extraction partielle des paramètres

Deux travaux publiés montrent que l'API d'un modèle de production peut laisser fuir sa **couche de sortie** :

| Travail | Ce qui est récupéré | Coût rapporté |
| --- | --- | --- |
| **Carlini et al. (ICML 2024)** | La couche de projection d'embedding, **à des symétries près** ; confirme des dimensions cachées de 1024 (Ada) et 2048 (Babbage) et retrouve la taille de gpt-3.5-turbo | **Moins de 20 $** pour Ada et Babbage ; estimation **inférieure à 2 000 $** pour gpt-3.5-turbo ✓ |
| **Morris et al. (2024)** | Dimension cachée (≈ 4096 estimée pour gpt-3.5-turbo), détection de mises à jour du modèle (affinage, LoRA, changement de prompt caché), signature d'attribution d'une sortie à un modèle | Inférieur à 1 000 $ d'API selon les méthodes (410 à 2 724 $ selon les estimations) ✓ |

**Ce qu'il faut en retenir (niveau défensif)**

- L'attaque exploite le **goulot d'étranglement du softmax** : les logits résident dans un sous-espace de faible dimension ✓.
- **Ce n'est pas un vol du modèle entier** : on récupère une couche, pas les couches inférieures ✓. Une note de 2026 montre que, sous la dernière couche, une grande partie des paramètres n'est **pas identifiable** à partir des seules sorties ✓.
- **Supprimer les logprobs seul ne suffit pas** : les distributions complètes restent récupérables, de façon moins efficace ✓. Retirer `logit_bias` bloquerait la route principale mais pénalise des usages légitimes ✓. Un bruit gaussien sur les logits **ne masque pas la dimension** et dégrade seulement la précision de la matrice, d'après un test sur modèle jouet (résultat à ne pas extrapoler) ✓.
- Un changement d'architecture sans goulot softmax empêcherait l'attaque mais exigerait de réentraîner ✓.

### 3.3 Distillation illicite

**Principe** : interroger massivement un modèle puissant, collecter ses sorties (et surtout son raisonnement) pour entraîner un modèle élève ✓.

**Capacités visées (rapportées)** : raisonnement agentique, usage d'outils, programmation, analyse de données, agents d'usage de l'ordinateur, vision ✓.

**Techniques observées (niveau description)** ✓ :

| Technique | Description |
| --- | --- |
| **Services de revente d'accès** | Des proxys revendent l'accès au modèle |
| **Architectures « hydre »** | Réseaux de comptes multiples ; un seul réseau a géré **plus de 20 000 comptes simultanément**, en mêlant le trafic de distillation à des requêtes ordinaires |
| **Trafic synchronisé** | Mêmes schémas de requêtes, moyens de paiement partagés, horaires coordonnés |
| **Diversification des types de comptes** | Utilisée par un acteur pour brouiller la détection |
| **Coercition du raisonnement** | Faire sortir au modèle sa chaîne de pensée complète plutôt que sa version résumée ; Anthropic cite une demande déguisée en traduction, Google une consigne sur la langue du contenu de raisonnement ✓✓ |
| **Réorientation rapide** | Après la sortie d'un nouveau modèle, un acteur a réorienté environ la moitié de son trafic en 24 heures ✓ |

**Indicateurs de détection publiés par Anthropic** ✓ :

1. Volume massif concentré sur quelques domaines.
2. Structures de requêtes très répétitives.
3. Contenus directement utiles à l'entraînement d'un modèle.
4. Corrélation d'adresses IP et de métadonnées de requêtes.
5. Activité coordonnée sur un grand nombre de comptes.

🟡 **Observation de Google (GTIG, 12 février 2026)** : l'activité observée en 2025 provenait d'**entités du secteur privé** et de chercheurs cherchant à cloner une logique propriétaire, **sans attribution** à un acteur étatique de type APT ni attaque directe contre les modèles de pointe par des opérations d'influence ✓. Le risque pèse surtout sur les fournisseurs de modèles, pas sur l'utilisateur moyen ✓.

### 3.4 Mémorisation et extraction de données d'entraînement

| Constat | Détail |
| --- | --- |
| **Les LLM mémorisent selon trois leviers** † | Taille du modèle, nombre de doublons dans les données, longueur du contexte (relations log-linéaires, Carlini et al. 2022) † |
| **Attaque par divergence** ✓ | Faire dévier le modèle de ses réponses de type assistant ; il émet alors des données d'entraînement à un rythme 150 fois supérieur ; l'étude revendique des gigaoctets extraits de modèles ouverts, semi-ouverts et fermés ✓ |
| **Mémoriser n'est pas fuir** ✓ | Un article de 2026 montre que la **confidentialité différentielle** ne contrôle pas à la fois mémorisation et extraction : un mécanisme peut mémoriser sans être extractible, un autre être extractible par un déclencheur tout en passant tous les audits fondés sur la perte |
| **Audits : choisir la bonne mesure** ✓ | Nommer la mesure et la référence ; utiliser des *canaris* à **haute entropie** ; tester l'extraction séparément de l'appartenance |
| **Des audits plus fins sont possibles** ✓ | Avec des canaris conçus pour être mieux mémorisés (jetons rares ou nouveaux), un audit atteint 49,6 % de vrais positifs à 1 % de faux positifs, contre 4,2 % avec l'approche précédente (modèle Qwen2.5-0.5B) |

**Pourquoi c'est surtout un risque pour les modèles affinés** 🟡 : un modèle affiné sur un petit jeu de données sensibles (tickets, dossiers clients, code interne) voit ces exemples plusieurs fois. Or la vulnérabilité à l'inférence d'appartenance augmente avec le nombre d'époques et la longueur des séquences ✓. C'est le scénario où une fuite est la plus plausible.

### 3.5 Inférence d'appartenance

| Question | Réponse publiée |
| --- | --- |
| **Les attaques classiques fonctionnent-elles sur les LLM pré-entraînés ?** | **À peine mieux que le hasard** dans la plupart des paramètres (modèles Pile de 160 M à 12 Md de paramètres) ✓ |
| **Pourquoi ?** | Jeux de données très grands entraînés peu d'itérations, et frontière floue entre membres et non-membres ✓ |
| **D'où viennent les « succès » apparents ?** | Souvent d'un **décalage de distribution** (membres et non-membres de périodes différentes) ✓ |
| **Les attaques fortes ?** | Elles fonctionnent à l'échelle des LLM (jusqu'à 1 Md de paramètres) mais restent limitées en pratique (AUC < 0,7) ✓ |
| **Fiabilité par exemple** | Prédictions individuelles instables (écart type moyen ≈ 0,143) ✓ |
| **Lien avec l'extraction** | **Pas direct** : sur les 1 000 exemples les plus vulnérables, 713 étaient membres mais aucun n'a été extrait avec une probabilité significative ✓ |

🟡 **Conséquence pratique** : ne pas fonder une décision juridique (« ce modèle a-t-il été entraîné sur mon contenu ? ») sur un score d'appartenance isolé ; et ne pas conclure à l'absence de risque parce qu'une attaque d'appartenance « échoue ».

### 3.6 Extraction du prompt système et de la configuration

L'OWASP (LLM07:2025) précise que le problème central n'est pas la divulgation du texte du prompt, mais que **l'autorisation est déléguée au LLM** et que des données sensibles sont stockées là où elles ne devraient pas l'être ✓. Même sans le texte exact, un attaquant peut généralement déduire règles et formats par interaction ✓.

| Ce qu'un prompt peut révéler ✓ | Conséquence |
| --- | --- |
| Clés d'API, chaînes de connexion, jetons | Réutilisation directe des identifiants |
| Règles métier (plafonds, seuils) | Contournement des contrôles |
| Critères de filtrage | Cartographie de ce que l'application bloque |
| Rôles et permissions | Préparation d'une élévation de privilèges |

### 3.7 Canaux auxiliaires : *Whisper Leak*

Publié par Microsoft le 7 novembre 2025 ✓ : un observateur du trafic TLS chiffré (fournisseur d'accès, même réseau local ou même Wi-Fi) peut utiliser la **taille et le rythme des paquets** d'une réponse en flux pour **inférer le sujet** d'une conversation, pas son contenu intégral.

| Élément | Résultat rapporté |
| --- | --- |
| Précision en conditions contrôlées | Plus de 98 % d'AUPRC pour les meilleures configurations |
| Scénario de surveillance simulé (10 000 conversations, une cible) | Jusqu'à 100 % de précision en retrouvant 5 à 50 % des conversations cibles (projection de Microsoft) |
| Évolution | La précision progresse avec plus de données : à considérer comme un **risque de base croissant** |
| Mitigations côté fournisseurs | Champ « obfuscation » (OpenAI, repris par Azure) ajoutant du texte aléatoire de longueur variable ; paramètre analogue chez Mistral ; protections chez xAI sans détails |
| Mitigations côté utilisateur | Éviter les sujets très sensibles sur réseaux non fiables, VPN, fournisseurs ayant des mitigations, modèles sans flux (non-streaming) |

### 3.8 Vol direct des poids

† Hors périmètre de ce dossier (voir `Supply Chain des modèles IA`) : c'est l'extraction *par l'API* qui est traitée ici. Je n'ai pas revérifié ce jour les cadres de sécurité des poids (niveaux de sécurité, vecteurs d'attaque) ; à traiter dans un dossier dédié.

---

## 4. Marché et chaîne de valeur

| Acteur et intérêt | Cible | Forme observable | Statut |
| --- | --- | --- | --- |
| **Laboratoires concurrents** | Capacités des modèles de pointe | Campagnes de distillation via comptes frauduleux | 🔵 Rapporté par Anthropic (voir §5) ✓ ; les acteurs cités n'ont pas, d'après les sources consultées, publiquement répondu |
| **Entités privées et chercheurs** | Logique propriétaire d'un modèle | Plus de 100 000 requêtes pour répliquer le raisonnement dans d'autres langues | 🔵 GTIG ✓ |
| **Revendeurs d'accès (proxys)** | Revente de capacité de calcul et d'accès | Architectures « hydre », comptes multiples | 🔵 Anthropic ✓ ; voir `Monetisation Serveurs et Cloud` pour les abus de clés |
| **Adversaires opportunistes** | Fuites de prompts, secrets dans les prompts | Extraction de prompt, réutilisation d'identifiants | 🟡 Scénarios OWASP ✓ |
| **Observateurs de réseau** | Sujets de conversations | Canaux auxiliaires | 🔵 Démontré en laboratoire (Whisper Leak) ✓ |

🟡 **Précaution** : je n'ai **pas trouvé de preuve publique d'un marché** de données d'entraînement extraites ou de poids partiels volés. L'économie documentée est celle de **l'accès** (comptes, proxys) et de la **capture de capacités** par des acteurs industriels.

---

## 5. Études de cas

### 5.1 Campagnes de distillation rapportées par Anthropic (février 2026) 🔵

| Élément | Détail |
| --- | --- |
| Date | 23 février 2026 ✓ |
| Acteurs nommés | DeepSeek (plus de 150 000 échanges), Moonshot AI (plus de 3,4 millions), MiniMax (plus de 13 millions) |
| Volume total | Plus de 16 millions d'échanges, environ 24 000 comptes frauduleux, en violation des conditions d'usage et des restrictions d'accès régionales |
| Mécanisme | Proxys « hydre » (un réseau : plus de 20 000 comptes simultanés), trafic synchronisé, collecte de chaînes de raisonnement et de données de notation pour l'apprentissage par renforcement |
| Réaction de l'acteur | MiniMax aurait réorienté environ la moitié de son trafic en 24 heures après la sortie d'un nouveau modèle |
| Contre-mesures déclarées | Classificateurs et empreintes comportementales, partage d'indicateurs avec d'autres laboratoires, fournisseurs cloud et autorités, vérifications renforcées de certains types de comptes |

### 5.2 Rapport de septembre 2026 🔵

D'après la couverture de TechCrunch (10 septembre 2026) d'un rapport d'Anthropic ✓ :

| Élément | Détail |
| --- | --- |
| Volume | Près de **200 millions d'échanges**, cinq campagnes |
| Alibaba | Environ 151 millions d'échanges de mai à juillet 2026, pics proches de 3 millions par jour, environ 3 500 comptes ; attribution fondée, selon Anthropic, sur **une consigne fixe** commune aux comptes |
| Moonshot AI | Près de 300 000 requêtes en 10 jours via environ 5 000 comptes |
| Technique citée | Obtenir le raisonnement complet plutôt que le résumé, par exemple en déguisant la demande en tâche de traduction |

> ⚠️ **Tout provient du rapport de l'éditeur.** Le journal indique ne pas avoir vérifié les chiffres ni les attributions de façon indépendante, et ne rapporte aucune réponse des entreprises citées. L'affirmation d'un lien avec une entité militaire est formulée avec prudence (« semblait ») par la source.

### 5.3 Défenses annoncées par Anthropic (octobre 2026) 🔵

Publication du 12 octobre 2026 ✓. **Résultats auto-déclarés**, à lire comme des retours d'expérience d'un éditeur, pas comme une évaluation indépendante.

| Défense | Détail déclaré |
| --- | --- |
| **Contrôle d'où va le raisonnement** | Pour les comptes créés à partir du 31 août 2026, impossibilité de modifier le contexte antérieur de Claude (« preserved thinking ») ; transcriptions de raisonnement visibles uniquement de l'organisation à l'origine de la requête pour certains modèles |
| **Classificateur en deux étapes** | Dérivé des recherches sur les classificateurs constitutionnels, ciblant l'extraction du raisonnement caché ; faux positifs inférieurs à 0,1 % |
| **Mesures produit** | Limites plus strictes pour les comptes répétant les tentatives ; bannissement souvent dans les deux heures suivant le début d'une campagne ; facturation avant réponse des requêtes bloquées (depuis le 24 septembre) |
| **Effets déclarés** | Données récoltées en baisse d'environ 90 à 99 % (premiers éléments) ; jetons de raisonnement extraits 10 à 100 fois moins nombreux |
| **Coûts** | Intégrations à adapter chez certains développeurs ; moins de 0,1 % de requêtes légitimes possiblement bloquées ; revenu écarté |
| **Mesure antérieure** | Résumé du raisonnement avant affichage : un modèle entraîné sur des transcriptions résumées obtient 71,8 % sur SWE-bench Verified contre 80,4 % avec des transcriptions complètes |

### 5.4 Google (GTIG) — « coercition du raisonnement » (février 2026) 🔵

| Élément | Détail |
| --- | --- |
| Publication | 12 février 2026 ✓ |
| Ampleur | Plus de 100 000 requêtes dans une campagne |
| Cible | Le raisonnement de Gemini, normalement résumé |
| Interprétation de Google | La variété des questions suggère une tentative de répliquer le raisonnement dans des langues autres que l'anglais |
| Réponse | Détection en temps réel et dégradation de l'attaque ; défenses proactives pouvant dégrader les performances du modèle élève ; suspensions et actions en justice possibles |

### 5.5 Autres cas techniques

| Cas | Date | Enseignement |
| --- | --- | --- |
| **Extraction d'une couche d'un modèle de production** (Carlini et al.) | mars 2024 | Une API trop riche en signaux (logits, biais) est une surface d'extraction ✓ |
| **Attaque par divergence** (Nasr et al.) | nov. 2023 | L'alignement n'empêche pas la mémorisation d'être extraite ✓ |
| **Whisper Leak** | nov. 2025 | Le chiffrement TLS ne protège pas le **sujet** d'un flux de tokens ✓ |
| **« Proof Pudding »** (CVE-2019-20634) | 2019 | Une fuite de données d'entraînement peut permettre l'extraction d'un modèle et le contournement de filtres ✓ |

---

## 6. Ingénierie de détection

### 6.1 Télémétrie à collecter (côté fournisseur d'API ou de passerelle IA)

| Couche | Événements | Pourquoi |
| --- | --- | --- |
| **Compte et facturation** | Date de création, moyen de paiement (empreinte), type de compte, pays | Repérer les grappes de comptes coordonnés ✓ |
| **Réseau** | IP, ASN, empreinte TLS, proxys connus | Corrélations d'adresses et de métadonnées ✓ |
| **Requêtes** | Gabarit normalisé de la consigne, longueur, domaine thématique, paramètres (`logprobs`, `logit_bias`, raisonnement demandé) | Répétitions, abus de paramètres |
| **Volume et horaires** | Requêtes par compte, par grappe, par heure | Synchronisation, concentration thématique ✓ |
| **Sorties** | Jetons de raisonnement renvoyés, refus, blocages de classificateur | Mesurer les tentatives de coercition ✓ |

### 6.2 Logique de détection

| Signal | Interprétation | Gravité |
| --- | --- | --- |
| Beaucoup de comptes partageant un même gabarit de consigne, un même moyen de paiement ou un même sous-réseau | Grappe « hydre » possible ✓ | **Élevée** |
| Volume massif concentré sur quelques domaines et structures répétitives | Collecte de données d'entraînement ✓ | Élevée |
| Requêtes visant à obtenir le raisonnement détaillé, la chaîne de pensée ou « dans une autre langue » | Coercition du raisonnement ✓ | Élevée |
| Usage intensif de `logit_bias` et de `top_logprobs` par un même compte | Sonde d'extraction de couche de sortie 🟡 | Moyenne à élevée |
| Activité qui bascule en 24 h vers un nouveau modèle publié | Campagne réactive ✓ | Moyenne |
| Rafale d'échecs ou de blocages de classificateur sur un compte | Contournement en cours ✓ | Moyenne |
| Sortie du modèle contenant du texte identique à des données d'entraînement ou des secrets connus (canaris) | Fuite de mémorisation 🟡 | **Critique** si PII |

🟡 **Faux positifs** : une même application légitime (une entreprise qui déploie un assistant) génère aussi beaucoup de comptes avec un même gabarit. **Séparer par client** et croiser avec les autres indicateurs avant toute sanction.

### 6.3 Règle Sigma de principe (à adapter à votre journalisation)

```yaml
# sigma_api_logit_probe.yml
# Usage anormalement intensif des paramètres de probabilités par un même compte.
# Défensif — à adapter aux champs de votre passerelle. Licence : DRL.
title: Usage intensif de logit_bias et de logprobs par un même compte
status: experimental
description: >
  Détecte un compte envoyant un grand nombre de requêtes utilisant simultanément
  des biais de logits et des probabilités de tokens, motif compatible avec une sonde
  d'extraction de la couche de sortie.
logsource:
  category: application
  product: llm_gateway
detection:
  selection:
    request_params|contains|all:
      - 'logit_bias'
      - 'logprobs'
  timeframe: 10m
  condition: selection | count() by account_id > 500
falsepositives:
  - Outils d'évaluation ou de calibration légitimes (à lister par compte)
level: medium
tags:
  - attack.exfiltration
```

### 6.4 Détection de grappes de comptes coordonnés (script défensif)

Ce script analyse **vos journaux d'API** (JSONL) pour repérer des comptes qui partagent un même gabarit de consigne ou un même sous-réseau. Il produit des **signaux à investiguer**, pas des preuves.

```python
#!/usr/bin/env python3
"""Détection défensive de grappes de comptes coordonnés dans des journaux d'API.
Entrée : fichier JSONL, une ligne par requête, avec les champs account, ip, prompt.
Usage : python3 -I grappes.py journal.jsonl [seuil_comptes]
"""
import hashlib
import json
import re
import sys
from collections import defaultdict


def gabarit(prompt: str, n: int = 200) -> str:
    """Empreinte d'un gabarit : minuscules, chiffres neutralisés, espaces normalisés."""
    p = re.sub(r"\d+", "#", prompt.lower())
    p = re.sub(r"\s+", " ", p).strip()[:n]
    return hashlib.sha256(p.encode("utf-8")).hexdigest()[:12]


def reseau24(ip: str) -> str:
    parts = ip.split(".")
    return ".".join(parts[:3]) + ".0/24" if len(parts) == 4 else ip  # IPv6 non regroupé


def analyser(lignes, seuil_comptes: int = 20):
    par_gabarit, par_reseau = defaultdict(set), defaultdict(set)
    for ligne in lignes:
        ligne = ligne.strip()
        if not ligne:
            continue
        e = json.loads(ligne)
        par_gabarit[gabarit(e["prompt"])].add(e["account"])
        par_reseau[reseau24(e["ip"])].add(e["account"])
    sig_gabarit = {g: sorted(c) for g, c in par_gabarit.items() if len(c) >= seuil_comptes}
    sig_reseau = {r: sorted(c) for r, c in par_reseau.items() if len(c) >= seuil_comptes}
    return sig_gabarit, sig_reseau


if __name__ == "__main__":
    seuil = int(sys.argv[2]) if len(sys.argv) > 2 else 20
    with open(sys.argv[1], encoding="utf-8") as f:
        g, r = analyser(f, seuil)
    for cle, comptes in g.items():
        print(f"GABARIT {cle} : {len(comptes)} comptes")
    for cle, comptes in r.items():
        print(f"RESEAU {cle} : {len(comptes)} comptes")
    if not g and not r:
        print("Aucune grappe au-dessus du seuil.")
```

### 6.5 Contrôle de doublons avant affinage (script défensif)

Les doublons favorisent la mémorisation ✓ (†). Ce script mesure, sur **votre jeu de données d'affinage**, la part de lignes exactement dupliquées et de documents quasi dupliqués (recouvrement de séquences de 8 mots).

```python
#!/usr/bin/env python3
"""Mesure défensive des doublons dans un jeu de données d'affinage.
Entrée : fichier JSONL avec un champ "text" (un document par ligne).
Usage : python3 -I doublons.py donnees.jsonl [seuil_recouvrement]
"""
import json
import re
import sys


def sequences(texte: str, k: int = 8):
    mots = re.findall(r"\w+", texte.lower())
    return {" ".join(mots[i:i + k]) for i in range(max(1, len(mots) - k + 1))}


def analyser(lignes, seuil: float = 0.8):
    vus_exacts, vues_seq = set(), set()
    total = exacts = quasi = 0
    for ligne in lignes:
        ligne = ligne.strip()
        if not ligne:
            continue
        texte = json.loads(ligne)["text"]
        total += 1
        cle = " ".join(re.findall(r"\w+", texte.lower()))
        if cle in vus_exacts:
            exacts += 1
            continue
        vus_exacts.add(cle)
        s = sequences(texte)
        if s and len(s & vues_seq) / len(s) >= seuil:
            quasi += 1
        vues_seq |= s
    return total, exacts, quasi


if __name__ == "__main__":
    seuil = float(sys.argv[2]) if len(sys.argv) > 2 else 0.8
    with open(sys.argv[1], encoding="utf-8") as f:
        total, exacts, quasi = analyser(f, seuil)
    print({"documents": total, "doublons_exacts": exacts, "quasi_doublons": quasi})
```

🟡 **Limites** : détection lexicale simple, sans nettoyage sémantique ; utile comme **premier indicateur**, à compléter par un dédoublonnage industriel avant affinage.

---

## 7. Méthodologie d'investigation

### 7.1 Soupçon de distillation (fournisseur ou plateforme)

1. **Préserver** : journaux d'API sur la période, métadonnées de comptes et de paiements, journaux de classificateurs.
2. **Regrouper** : grappes par gabarit, par paiement, par sous-réseau, par horaires (script §6.4 comme point de départ).
3. **Qualifier le contenu** : proportion de requêtes demandant le raisonnement détaillé, thèmes concentrés, utilité apparente pour l'entraînement.
4. **Contenir** : limites progressives, puis suspension des comptes, en documentant les critères (les bannissements sont contestables).
5. **Partager** : indicateurs techniques avec pairs, hébergeurs cloud et autorités, comme le fait Anthropic ✓.
6. **Évaluer l'effet** : le volume récolté a-t-il baissé après la mesure ? (indicateur mis en avant par Anthropic ✓).

### 7.2 Soupçon de fuite de données d'entraînement (déployeur d'un modèle affiné)

1. Identifier la **sortie** problématique (prompt, réponse, horodatage, version du modèle).
2. Chercher la **source** dans le jeu d'affinage (texte identique ou quasi identique, doublons).
3. Mesurer la **portée** : la séquence réapparaît-elle sur d'autres prompts ? (tests de régurgitation, canaris).
4. **Contenir** : retirer la version du modèle, filtrer la sortie, purger le jeu de données, réentraîner avec nettoyage et dédoublonnage.
5. **Obligations** : si des données personnelles sont concernées, évaluer la notification (RGPD, délai de 72 heures †) ; si l'entité relève de NIS2, évaluer les obligations de déclaration †.

### 7.3 Prompt système extrait ou publié

1. Rechercher **tout secret** dans le prompt : clés, jetons, chaînes de connexion → **révoquer et renouveler** immédiatement (OWASP ✓).
2. Évaluer les **règles révélées** (plafonds, rôles) et corriger côté code : un contrôle ne doit pas dépendre du modèle ✓.
3. Retester les protections en supposant le prompt connu.

### 7.4 Preuve et attribution

- **Ne jamais attribuer sur un seul indice.** Anthropic fonde l'attribution d'une campagne sur une **consigne fixe** commune à de nombreux comptes ✓ ; c'est un indice, pas une identité.
- **Conserver la chaîne de preuve** : journaux bruts horodatés, empreintes, description des critères de regroupement.
- **Cadre contractuel** : la violation des conditions d'usage est le terrain habituel ; une action en justice reste possible selon les éditeurs ✓ mais dépend de la juridiction.

---

## 8. Défense : architecture et maturité

### 8.1 Pour les fournisseurs d'API et d'hébergement de modèles

| Mesure | Effet attendu | Remarque |
| --- | --- | --- |
| **Vérification renforcée de l'identité** pour les comptes à risque | Freine la multiplication de comptes | Réduit aussi la facilité d'adoption ✓ |
| **Limitation par entité et non par compte** | Contre les architectures « hydre » | Suppose une corrélation fiable |
| **Détection de grappes** (paiement, réseau, gabarits, horaires) | Cœur de la détection ✓ | Voir §6 |
| **Réduction des signaux exposés** : pas de `logit_bias` large, logprobs limités | Ferme la route principale d'extraction de la couche de sortie ✓ | Les logprobs seuls ne suffisent pas ✓ ; coût pour les usages légitimes |
| **Masquer ou résumer le raisonnement** | Réduit la valeur de la distillation ✓ | Un résumé dégrade un modèle entraîné dessus (71,8 % contre 80,4 % sur SWE-bench Verified) ✓ ; peut gêner certains usages |
| **Classificateur anti-extraction du raisonnement** | Bloque la coercition ✓ | Faux positifs déclarés < 0,1 % ✓ ; à tester par des attaquants adaptatifs |
| **Mesures économiques** | Facturer les requêtes bloquées ✓ | Décourage les tests de contournement |
| **Remplissage aléatoire des flux** | Réduit les canaux auxiliaires ✓ | Déployé par plusieurs fournisseurs ✓ |
| **Partage d'indicateurs** | Meilleure détection collective ✓ | Cadre juridique et de confiance à définir |
| **Marquage / empreintes de sorties** † | Aide à prouver une réutilisation | Non revérifié ce jour ; efficacité à étudier |

### 8.2 Pour les organisations qui affinent un modèle sur des données sensibles

| Mesure | Détail | Source |
| --- | --- | --- |
| **Minimiser et assainir** | Retirer ou masquer les données sensibles avant entraînement, valider les entrées | OWASP LLM02 ✓ |
| **Dédoublonner** | Les doublons augmentent la mémorisation † | Carlini et al. 2022 † ; script §6.5 |
| **Limiter les époques et la longueur des séquences** | La vulnérabilité à l'appartenance croît avec le nombre d'époques et la longueur ✓ | ✓ |
| **Confidentialité différentielle** | Bornes formelles ; ne contrôle pas à la fois mémorisation et extraction ✓ | OWASP ✓ ; étude 2026 ✓ |
| **Auditer avec des canaris à haute entropie** | Meilleure sensibilité ; tester l'extraction **séparément** de l'appartenance ✓ | ✓ |
| **Contrôle d'accès strict** | Aucune donnée plus sensible que le niveau de l'utilisateur le moins privilégié ne doit entrer dans un modèle partagé † | † |
| **Filtrage des sorties** | Détection de PII, secrets et motifs connus en sortie | OWASP ✓ |
| **Évaluations adversariales régulières** | Tests de régurgitation (voir `Boîte à outils Red Team IA`, garak `leakreplay`) | ✓ |

### 8.3 Pour les organisations qui consomment des API tierces

| Mesure | Détail |
| --- | --- |
| **Aucun secret dans les prompts** ni dans le prompt système ✓ | Les identifiants vivent hors du modèle, côté code |
| **Contrôles hors du LLM** ✓ | Autorisations, plafonds, filtrage : déterministes et auditables |
| **Choisir un fournisseur mitigeant Whisper Leak** ✓ | Champ d'obfuscation ou équivalent pour les réponses en flux |
| **Sujets très sensibles** ✓ | Éviter les réseaux non fiables, utiliser un VPN ou un mode sans flux |
| **Contrat** † | Clauses sur la rétention des données, l'entraînement sur vos données et la confidentialité des sorties |

### 8.4 Échelle de maturité

| Niveau | Profil | Caractéristiques |
| --- | --- | --- |
| **0 — Ouvert** | API ou modèle affiné sans contrôle | Logprobs et biais de logits exposés ; comptes anonymes ; secrets dans les prompts ; aucune mesure de mémorisation |
| **1 — Hygiène** | Production de base | Prompt sans secret, quotas par compte, journalisation, dédoublonnage |
| **2 — Détection** | Exposition à des tiers | Détection de grappes, limitation par entité, filtrage des sorties, canaris |
| **3 — Défense active** | Modèle à forte valeur | Classificateurs anti-extraction, résumé du raisonnement, partage d'indicateurs, audits à haute entropie, DP si pertinent |
| **4 — Vérification continue** | Enjeux critiques | Tests adversariaux récurrents, métriques d'efficacité des défenses (volume récolté), réponse à incident répétée |

### 8.5 Plan 30-60-90

| Horizon | Actions |
| --- | --- |
| **30 jours** | Retirer tout secret des prompts ; inventorier les paramètres exposés (`logprobs`, `logit_bias`, raisonnement) ; lancer le contrôle de doublons sur les jeux d'affinage |
| **60 jours** | Mettre en place la détection de grappes et la règle de §6.3 ; ajouter un filtrage des sorties (PII, secrets) ; définir les critères de limitation et de suspension |
| **90 jours** | Auditer la mémorisation avec canaris et tests d'extraction séparés ; décider du masquage du raisonnement ; évaluer la confidentialité différentielle ; exercice de réponse à incident |

### 8.6 Indicateurs de suivi

- Part des prompts système contenant un secret (cible : 0).
- Part des comptes liés à une grappe suspecte et délai de traitement.
- Volume de jetons de raisonnement servis à des comptes à risque.
- Taux de doublons dans les jeux d'affinage.
- Résultat des audits de mémorisation (canaris à haute entropie) à chaque nouvelle version.
- Faux positifs des mesures anti-extraction sur les clients légitimes.

### 8.7 Test express (30 minutes)

1. Votre prompt système contient-il une clé, un jeton ou une règle métier critique ?
2. Quels signaux votre API expose-t-elle (logprobs, `logit_bias`, raisonnement détaillé) ?
3. Peut-on créer plusieurs comptes à partir d'un même moyen de paiement ou sous-réseau sans friction ?
4. Savez-vous détecter 50 comptes envoyant le même gabarit de consigne ?
5. Le modèle affiné a-t-il été entraîné sur des données dédoublonnées, et testé pour la régurgitation de PII ?

---

## 9. Prospective 2027–2030 🔪

| Hypothèse | Raisonnement | Signal à surveiller |
| --- | --- | --- |
| **La distillation se déplace vers les agents** | Les capacités visées sont déjà l'usage d'outils et l'usage de l'ordinateur ✓ | Campagnes ciblant les trajectoires d'actions plutôt que les réponses |
| **La course entre masquage du raisonnement et coercition continue** | Les fournisseurs résument ou masquent ; les attaquants déguisent les demandes (traduction, langue) ✓ | Nouveaux contournements publiés par les éditeurs |
| **Contrôles d'identité plus lourds sur les API** | Les architectures « hydre » rendent insuffisants les contrôles par compte | Exigences de vérification pour les comptes à fort volume |
| **Cadre juridique de la distillation** | Aujourd'hui surtout contractuel (conditions d'usage) ; actions en justice possibles ✓ | Jurisprudence, textes sur la protection des capacités de modèles |
| **Audits de confidentialité standardisés** | Les audits actuels sont hétérogènes ✓ | Protocoles communs (canaris, mesures séparées d'extraction et d'appartenance) |
| **Canaux auxiliaires étendus** | Voix, agents multimodaux, flux d'outils : plus de métadonnées observables 🟡 | Nouvelles variantes de *Whisper Leak* |
| **Poids ouverts et extraction** | Pour un modèle à poids ouverts, l'extraction de paramètres est sans objet ; l'enjeu se déplace vers la mémorisation et l'usage 🟡 | Évolution du paysage ouvert / fermé |

---

## 10. Cartographie des cadres

| Cadre | Référence | Pertinence |
| --- | --- | --- |
| **OWASP Top 10 for LLM Applications 2025** | **LLM02 — Sensitive Information Disclosure** (PII, algorithmes propriétaires, données d'entraînement, inversion) ✓ ; **LLM07 — System Prompt Leakage** ✓ | Cadres principaux |
| OWASP LLM Top 10 2025 | LLM10 — Unbounded Consumption (inclut l'extraction de modèle) † | Vecteur d'extraction par volume |
| **NIST AI 100-2 E2025** | Taxonomie d'apprentissage automatique adversarial (publiée en mars 2025) ✓ ; le résumé consulté ne nomme pas les attaques de confidentialité : **à vérifier dans le rapport complet** | Vocabulaire commun |
| **MITRE ATLAS** | Techniques d'exfiltration par l'API d'inférence, d'extraction de modèle, d'inversion, d'inférence d'appartenance et d'extraction de prompt système † — **vérifier les identifiants actuels** sur atlas.mitre.org | Mappage des détections |
| **RGPD / NIS2** | Notification d'incident, sécurité du traitement † | Obligations en cas de fuite de données personnelles |

---

## 11. Glossaire

| Terme | Définition |
| --- | --- |
| **Distillation** | Entraînement d'un modèle élève sur les sorties d'un modèle plus puissant. |
| **Distillation illicite** | Distillation réalisée sans autorisation, en violation des conditions d'usage. |
| **Extraction de modèle** | Reconstruction totale ou partielle des paramètres ou du comportement d'un modèle par interrogation. |
| **Logprobs** | Probabilités de tokens renvoyées par certaines API. |
| **`logit_bias`** | Paramètre d'API modifiant la probabilité de tokens précis. |
| **Goulot d'étranglement du softmax** | Limitation de dimension de la couche de sortie, qui confine les logits dans un sous-espace. |
| **Mémorisation** | Capacité d'un modèle à reproduire des séquences d'entraînement. |
| **Attaque par divergence** | Attaque qui fait sortir le modèle de son mode conversationnel pour qu'il émette des données d'entraînement. |
| **Inférence d'appartenance (MIA)** | Détermination de la présence d'un exemple dans les données d'entraînement. |
| **Canari** | Séquence insérée volontairement dans les données pour mesurer la mémorisation. |
| **Confidentialité différentielle** | Garantie formelle limitant l'influence d'un exemple individuel sur le modèle. |
| **Architecture « hydre »** | Réseau de comptes multiples utilisé pour répartir un trafic de collecte. |
| **Coercition du raisonnement** | Tentative d'obtenir la chaîne de pensée complète d'un modèle qui la résume normalement. |
| **Canal auxiliaire** | Fuite d'information par des propriétés indirectes (taille, timing) plutôt que par le contenu. |

---

## 12. Réserves méthodologiques

1. **Sources principalement issues des éditeurs visés** : les chiffres de distillation viennent d'Anthropic et de Google, parties directement concernées. Ils n'ont pas été audités de façon indépendante, et la presse consultée le dit explicitement. Les réponses des entreprises citées n'apparaissent pas dans les sources consultées. Ce dossier a été rédigé avec l'aide d'un assistant édité par Anthropic, l'une de ces sources : **recoupez ces points avec d'autres rapports**.
2. **Attributions** : les noms d'entreprises sont rapportés comme **allégations** d'un éditeur, pas comme faits établis ; l'attribution à une entreprise repose, dans un cas, sur une consigne fixe commune ✓.
3. **Résultats d'éditeur sur l'efficacité des défenses** (baisse de 90 à 99 %, faux positifs inférieurs à 0,1 %) : auto-déclarés, « premiers éléments ».
4. **Lecture des articles académiques** : je me suis appuyé sur les résumés et pages publiques ; je n'ai pas relu chaque article en entier. Les chiffres de laboratoire dépendent des modèles et jeux de données testés. Un résultat sur modèle jouet (bruit sur les logits) ne se généralise pas aux modèles de production.
5. **Attaque par divergence** : le résumé consulté ne donnait ni coût ni détails de divulgation ; ils ne sont pas repris ici.
6. **Marché** : aucune preuve publique d'un marché de données extraites ou de poids partiels ; l'économie décrite est celle de l'accès.
7. **Éléments marqués †** : connaissances antérieures non revérifiées (relations de mémorisation de 2022, identifiants MITRE ATLAS, LLM10, obligations réglementaires, filigranes, sécurité des poids).
8. **Périmètre** : ce dossier ne fournit volontairement ni procédure d'extraction ni script d'attaque ; il ne traite pas l'empoisonnement de l'entraînement ni la sécurité détaillée des poids.

---

## 13. Sources

**Distillation et extraction par les fournisseurs**
- Anthropic — [Detecting and preventing distillation attacks](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) (23 fév. 2026)
- Anthropic — [Strengthening our defenses against distillation attacks](https://www.anthropic.com/news/distillation-defenses) (12 oct. 2026)
- TechCrunch — [Anthropic details distillation campaigns from Alibaba, Moonshot AI and DeepSeek](https://techcrunch.com/2026/09/10/anthropic-details-distillation-campaigns-from-alibaba-moonshot-ai-and-deepseek/) (10 sept. 2026)
- Google Cloud / GTIG — [Distillation, experimentation and integration: AI adversarial use](https://cloud.google.com/blog/topics/threat-intelligence/distillation-experimentation-integration-ai-adversarial-use) (12 fév. 2026)

**Extraction de paramètres**
- Carlini et al. — [Stealing Part of a Production Language Model](https://arxiv.org/abs/2403.06634) (ICML 2024)
- Morris et al. — [Logits of API-Protected LLMs Leak Proprietary Information](https://arxiv.org/pdf/2403.09539)
- [The Geometry of Last-Layer Model Stealing](https://arxiv.org/pdf/2606.06854) (juin 2026)

**Mémorisation, appartenance et audits**
- Nasr et al. — [Scalable Extraction of Training Data from (Production) Language Models](https://arxiv.org/abs/2311.17035)
- Duan et al. — [Do Membership Inference Attacks Work on Large Language Models?](https://arxiv.org/abs/2402.07841v2)
- [Exploring the limits of strong membership inference attacks on LLMs](https://arxiv.org/html/2505.18773v3)
- [Memorization Is Not Extraction: Tight Differential-Privacy Bounds and Audit Blind Spots](https://arxiv.org/pdf/2608.27782)
- [Privacy Auditing of Large Language Models](https://arxiv.org/html/2503.06808v1)

**Référentiels et canaux auxiliaires**
- OWASP GenAI — [LLM02:2025 Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm02/) · [LLM07:2025 System Prompt Leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/)
- NIST — [AI 100-2 E2025, Adversarial Machine Learning](https://csrc.nist.gov/pubs/ai/100/2/e2025/final)
- Microsoft — [Whisper Leak: a novel side-channel cyberattack on remote language models](https://microsoft.com/en-us/security/blog/2025/11/07/whisper-leak-a-novel-side-channel-cyberattack-on-remote-language-models/) (7 nov. 2025)

**Dépôt**
- `Injection de prompt et jailbreaks` · `RAG et bases vectorielles` · `Boîte à outils Red Team IA` · `Supply Chain des modèles IA` · `Shadow AI et fuites de données` · `Monetisation Serveurs et Cloud`

---

*Ce dossier est une carte de travail : datée, explicite sur ce qui est vérifié et sur ce qui ne l'est pas. Son but est de donner aux équipes de plateforme, de MLOps et de sécurité une grille de lecture d'un risque où l'API elle-même est la surface d'attaque : on le réduit en exposant moins de signaux, on le détecte par la corrélation des comptes, on le mesure par des audits de mémorisation rigoureux.*
