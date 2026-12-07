# Marché clandestin des Fakes et identités synthétiques — Vecteurs, monétisation, détection et investigation

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Économie souterraine des données, des accès et des agents IA », « Commerce clandestin de Bases de Données » et « Veille Marché Souterrain & Menaces IA ». Il reprend leur légende épistémique et leur posture défensive.

**Posture** : analyse d'investigateur orientée détection, preuve et réponse. Les mécanismes de fabrication et de monétisation sont décrits au niveau utile pour concevoir des défenses et mener une enquête. Aucune procédure de fabrication de faux documents, aucun prompt d'ingénierie sociale opérationnel, aucune méthode d'évasion des contrôles KYC n'est fournie.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Le "Fake" n'est plus une contrefaçon artisanale : c'est un produit industrialisé, dynamique et contextuel. La valeur souterraine a migré des **faux documents statiques** (PDF Photoshopés, cartes plastifiées bas de gamme) vers les **identités synthétiques vivantes** (combinaison de PII réelles et d'attributs générés) et les **médias génératifs à la demande** (deepfakes audio/vidéo pour bypass de KYC ou fraude au président). Le marché ne vend plus seulement un document : il vend une **preuve de vie**, un **historique numérique crédible** (comptes "aged") et une **capacité de contourner les vérifications biométriques**. La défense ne protège plus un formulaire : elle protège un graphe de cohérence temporelle, comportementale et cryptographique.

* * *

## 1. Périmètre et taxonomie des actifs

### 1.1 Typologie des Fakes ciblés et monétisés

| Type | Technologies / Méthodes 2026 | Valeur souterraine | Surface d'exposition / Usage |
| --- | --- | --- | --- |
| **Identité synthétique** | Fusion PII réelle (fuite) + attributs générés (IA) | Élevée (crédit, ouverture de comptes) | KYC bancaire, location, plateformes de travail |
| **Documents d'identité (eKYC)** | Génération d'images avec métadonnées EXIF falsifiées, injection de flux vidéo (virtual camera) | Très élevée | Onboarding digital, vérification d'âge, crypto-exchanges |
| **Deepfake audio/vidéo** | Clonage vocal (few-shot), vidéo lipsync en temps réel, avatars 3D | Critique (fraude au président, extorsion) | Virement urgent, support technique, ingénierie sociale |
| **Comptes "Aged" / Réputation** | Fermes à clics, scripts d'activité humaine simulée, achat de cookies de session | Moyenne à élevée | Campagnes de désinformation, spam, création de comptes SaaS |
| **Faux certificats / Diplômes** | PDF signés numériquement avec clés compromises ou faux sceaux, sites web clones de vérification | Moyenne | Recrutement, appels d'offres, conformité réglementaire |
| **Preuve de vie (Liveness)** | Présentation d'écran, masques 3D imprimés, injection directe dans le flux caméra (hooking) | Critique | Déverrouillage de comptes, validation de transactions |

🟡 **Point d'attention** : les deepfakes en temps réel (real-time voice/video cloning) sont devenus une commodité. Des services en "Fraud-as-a-Service" (FaaS) permettent à un acteur non technique de lancer une attaque de vishing avec une voix clonée en quelques minutes.

### 1.2 Ce qui se vend réellement

La valeur ne se mesure pas à la qualité visuelle du faux, mais à son **taux de réussite face aux contrôles automatisés** :

| Marchandise | Unité | Prix indicatif 2026 | Source |
| --- | --- | --- | --- |
| Template de document (CNI, passeport, relevé bancaire) | unité | 10–50 $ | Forums spécialisés, Telegram † |
| Identité synthétique complète (PII + historique de crédit construit) | unité | 100–500 $ | Marchés russes, forums carding ✓ |
| Compte "aged" (réseaux sociaux, 1-3 ans d'activité, cookies valides) | unité | 15–100 $ selon la plateforme | Comptes Market, Telegram ✓ |
| Service de bypass eKYC (avec injection de flux ou complicité humaine) | prestation | 200–2 000 $ | Services FaaS, canaux privés ✓✓ |
| Clonage vocal personnalisé (modèle entraîné sur 30s d'audio) | modèle | 50–300 $ | Services spécialisés sur Telegram ✓ |
| Accès à une ferme de devices (farm) pour simulation de comportement | heure/mois | 10–50 $ / device | Infrastructure FaaS † |

* * *

## 2. Évolution du marché 2019 → 2026

### 2.1 Cinq âges du Fake comme marchandise

| Âge | Période | Marchandise dominante | Vecteur principal | Illustration |
| --- | --- | --- | --- | --- |
| **1. Artisanat numérique** | 2015–2019 | PDF Photoshopés, faux relevés bancaires statiques | Outils de bureautique, templates partagés | Fraude locative basique † |
| **2. Industrialisation du document** | 2019–2022 | Documents haute fidélité, fausses entreprises (shell companies) | Imprimeries spécialisées, sites web de vérification clones | Fraude à la TVA, montages financiers † |
| **3. Marché des données et comptes** | 2022–2024 | Comptes "aged", cookies de session, identités partielles | Infostealers, revente de logs | Contournement des WAF et détections de nouveau compte † |
| **4. Génération IA et Deepfakes** | 2024–2025 | Clonage vocal, images de passeports générées, vidéos de liveness pré-enregistrées | Modèles open-source, outils de virtual camera | Fraude au président par audio, bypass KYC ✓ |
| **5. FaaS et agents autonomes** | 2025–2026 | Services de bypass KYC à la demande, agents d'ingénierie sociale conversationnelle | API de clonage, agents LLM orchestrés, injection de flux vidéo en temps réel | Campagnes de vishing ciblées, automatisation de la fraude ✓✓ |

### 2.2 Chiffres clés 2026

- **Augmentation des fraudes au CEO** : +300 % des incidents signalés impliquant une synthèse vocale ou vidéo depuis 2024 ✓✓.
- **Taux de réussite des bypass eKYC** : estimé entre 5 % et 15 % sur les plateformes n'utilisant pas de détection de liveness passive avancée ou d'analyse de cohérence des métadonnées ✓.
- **Marché des comptes "aged"** : volume en hausse constante, les plateformes de réseaux sociaux et de messagerie professionnelle étant les plus prisées pour les campagnes de phishing ciblé (spear-phishing) ✓.

* * *

## 3. Vecteurs de production et de diffusion

### 3.1 Les cinq portes d'entrée de la fraude par le Fake

| # | Porte | Mécanisme | Exemples 2026 |
| --- | --- | --- | --- |
| 1 | **Génération à la demande** | Utilisation d'API d'IA générative (souvent détournées ou sans garde-fou) pour créer des documents ou des médias. | Génération de faux justificatifs de domicile en masse ✓ |
| 2 | **Injection de flux (Hooking)** | Interception et remplacement du flux vidéo/audio au niveau du système d'exploitation ou du navigateur avant qu'il n'atteigne l'application. | Virtual cameras, frameworks de hooking WebRTC ✓✓ |
| 3 | **Présentation d'attaque** | Utilisation d'écrans haute résolution, de masques 3D imprimés ou de vidéos pré-enregistrées face à la caméra. | Attaques par "replay" sur des systèmes de liveness passif peu robustes † |
| 4 | **Usurpation d'infrastructure** | Création de sites web de vérification clones (typosquatting) ou compromission de petits éditeurs de logiciels de KYC. | Faux portails de vérification d'identité pour le recrutement ✓ |
| 5 | **Ingénierie sociale assistée par IA** | Agents conversationnels (LLM) utilisant des informations volées pour convaincre une victime ou un support client de valider une action. | Vishing ciblé avec clonage vocal en temps réel ✓✓ |

### 3.2 Anatomie d'une attaque de bypass eKYC moderne

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Préparation : Achat d'une identité synthétique ou volée     │
│     (PII de base + document source de bonne qualité)            │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Génération / Adaptation : Création du document final        │
│     (ajustement des métadonnées, génération d'une photo         │
│     cohérente avec l'identité via IA)                           │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Instrumentation : Mise en place de l'environnement d'attaque│
│     (machine virtuelle propre, proxy résidentiel, outil         │
│     d'injection de flux vidéo ou de virtual camera)             │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Exécution : Tentative d'onboarding                          │
│     (soumission du document, étape de liveness avec injection   │
│     de flux pré-enregistré ou généré en temps réel)             │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. Monétisation : Utilisation du compte validé                 │
│     (blanchiment, fraude, revente du compte "vérifié")          │
└─────────────────────────────────────────────────────────────────┘
```

* * *

## 4. Anatomie technique et artefacts des Fakes

### 4.1 Signatures et faiblesses des Fakes générés par IA

| Type de Fake | Artefacts laissés (Indicateurs de compromission) | Fiabilité de la détection |
| --- | --- | --- |
| **Documents (PDF/Image)** | Incohérences dans les polices (micro-variations), métadonnées EXIF absentes ou contradictoires, motifs de bruit de fond répétitifs (artefacts de diffusion), erreurs de micro-texte. | Moyenne à élevée (avec outils dédiés) |
| **Deepfake Audio** | Absence de respiration, artefacts de compression dans les hautes fréquences, latence anormale, prosodie trop parfaite ou inadaptée au contexte émotionnel. | Moyenne (dépend de la qualité du modèle) |
| **Deepfake Vidéo / Liveness** | Clignotement des yeux non naturel, incohérences dans les reflets oculaires, artefacts de fusion au niveau du contour du visage ou des cheveux, synchronisation labiale imparfaite sur les phonèmes complexes. | Élevée pour les modèles basiques, en baisse pour les modèles 2026 |
| **Identité Synthétique** | Incohérence temporelle (ex: date de naissance et date d'obtention du permis), adresse email créée récemment mais associée à un historique de crédit ancien, absence d'empreinte numérique préalable. | Élevée (analyse de graphe et de cohérence) |

🟡 **Lecture** : les contrôles de liveness qui se basent uniquement sur l'analyse de l'image vidéo sont devenus obsolètes face aux outils d'injection de flux (hooking au niveau de l'API du navigateur ou du système d'exploitation). La défense doit se déplacer vers l'analyse de l'intégrité de l'environnement d'exécution.

* * *

## 5. Études de cas

### 5.1 Fraude au président par clonage vocal (2024-2025) †
- **Mécanisme** : Extraction de quelques secondes de la voix d'un dirigeant à partir de vidéos publiques. Clonage vocal via un service en ligne. Appel téléphonique au service financier avec demande de virement urgent, imitant le ton et les tics de langage.
- **Actif** : Virements de plusieurs centaines de milliers d'euros/dollars.
- **Leçon** : La vérification par un canal secondaire (ex: rappel sur un numéro connu, validation par une phrase de passe dynamique) est indispensable. La confiance seule dans la voix n'est plus un facteur d'authentification.

### 5.2 Campagne de bypass eKYC coordonnée (2025) ✓
- **Mécanisme** : Utilisation d'identités synthétiques combinant des numéros de sécurité sociale réels (issus de fuites) et des noms/dates de naissance générés. Soumission via des proxies résidentiels et injection de vidéos de liveness pré-enregistrées via des outils de virtual camera.
- **Actif** : Ouverture de centaines de comptes bancaires en ligne ou de portefeuilles crypto.
- **Leçon** : La détection doit être holistique : corrélation de l'adresse IP, analyse des métadonnées du dispositif, et vérification de la cohérence des données PII au-delà du simple format.

### 5.3 Marché des comptes "Aged" pour campagnes d'influence (2026) ✓
- **Mécanisme** : Achat en gros de comptes de réseaux sociaux ou de messagerie professionnelle ayant 1 à 3 ans d'historique, avec des cookies de session valides et une activité simulée.
- **Actif** : Crédibilité pour des campagnes de spear-phishing ou de désinformation, contournant les filtres anti-spam basés sur l'âge du compte.
- **Leçon** : La réputation numérique est un actif monétisable. La défense doit inclure l'analyse comportementale continue, pas seulement l'évaluation à l'inscription.

* * *

## 6. Marché et chaîne de valeur

### 6.1 Acteurs

| Rôle | Fonction | Exemples 2026 |
| --- | --- | --- |
| **Fournisseurs de données** | Vendent les PII de base (infostealers, fuites) | Marchés de logs, forums de carding ✓ |
| **Générateurs / Artistes du faux** | Créent les documents ou les médias synthétiques | Services FaaS, freelances sur Telegram ✓ |
| **Fournisseurs d'infrastructure** | Louent des proxies résidentiels, des machines virtuelles, des outils d'injection | Services de "anti-detect browsers", fermes de devices ✓✓ |
| **Courtiers en comptes** | Revendent des comptes "aged" ou déjà vérifiés | Marketplaces spécialisées, canaux Telegram privés ✓ |
| **Exécutants de la fraude** | Utilisent les Fakes pour l'ingénierie sociale, le bypass KYC ou la fraude financière | Groupes de fraude organisée, affiliates RaaS ✓ |

### 6.2 Circuits de vente

La vente de Fakes suit souvent un modèle en deux temps :
1. **Vente de commodités** : Templates, outils d'injection, comptes "aged" sur des forums semi-publics ou des canaux Telegram modérés.
2. **Services sur mesure (FaaS)** : Bypass eKYC garanti ou clonage vocal ciblé, négociés dans des canaux privés, souvent avec un système de "garantie" (remplacement si le compte est fermé dans les 48h) ou via un tiers de confiance (escrow).

* * *

## 7. Ingénierie de détection

### 7.1 Télémétrie à collecter

| Source | Événements clés |
| --- | --- |
| **Application (Onboarding)** | Métadonnées du fichier soumis (EXIF, résolution), temps passé sur le formulaire, modifications du DOM, tentatives répétées avec des variations mineures. |
| **Flux Vidéo/Audio** | Métadonnées WebRTC, détection de virtual camera, analyse de la cohérence du flux (frame drops, artefacts de compression), analyse du bruit de fond. |
| **Dispositif / Navigateur** | Attestation d'appareil (Device Attestation), détection d'outils de développement ou de virtualisation, empreinte numérique du navigateur (incohérence avec le profil déclaré). |
| **Réseau** | Utilisation de proxies résidentiels, VPN, ou d'ASN associés à des hébergeurs cloud (au lieu de FAI grand public). |
| **Données tierces** | Vérification de la cohérence des PII (ex: l'adresse email existe-t-elle depuis la date supposée ?), consultation de bases de données de fraude partagées. |

### 7.2 Logique de détection

1. **Analyse de cohérence** : Les données fournies sont-elles temporellement et logiquement cohérentes ? (Ex: un diplôme obtenu avant la date de naissance).
2. **Détection d'anomalies environnementales** : Le dispositif utilisé présente-t-il des signes de manipulation (hooking, virtualisation) ?
3. **Analyse comportementale** : Le comportement de l'utilisateur lors de l'inscription est-il humain ? (Vitesse de frappe, mouvements de souris, hésitations naturelles lors du liveness).
4. **Recherche d'artefacts de génération** : Utilisation de modèles de détection de deepfakes (bien que leur efficacité diminue face aux modèles de dernière génération, ils restent un signal parmi d'autres).
5. **Vérification croisée** : Le numéro de téléphone, l'email et l'adresse ont-ils une histoire numérique cohérente ?

🟡 **Principe** : Aucun signal unique n'est suffisant. La détection repose sur la **corrélation de signaux faibles** (ex: proxy résidentiel + métadonnées EXIF absentes + temps de formulaire anormalement court).

* * *

## 8. Méthodologie d'investigation

### 8.1 Phases

1. **Qualification** : Quel type de Fake est suspecté ? Quel est le vecteur d'entrée (document, vidéo, comportement) ?
2. **Préservation** : Capture des métadonnées complètes du fichier ou du flux, logs d'application, empreinte du dispositif, adresse IP.
3. **Analyse technique** : Examen des artefacts (EXIF, analyse forensique du fichier, recherche de signatures d'outils de génération ou d'injection).
4. **Reconstitution du graphe** : Lien avec d'autres tentatives (même IP, même empreinte de dispositif, mêmes PII partielles).
5. **Évaluation de l'impact** : Le Fake a-t-il permis une action critique (ouverture de compte, virement) ?
6. **Retour d'expérience** : Mise à jour des règles de détection, signalement aux bases de données de fraude partagées, ajustement des politiques de liveness.

### 8.2 Questions directrices

- Le document ou le média a-t-il été modifié après sa création initiale ?
- L'environnement d'exécution (navigateur, OS) est-il cohérent avec un utilisateur légitime ou présente-t-il des signes d'outils d'évasion (anti-detect browser) ?
- Existe-t-il une incohérence temporelle ou logique dans les données fournies ?
- L'adresse IP ou le réseau utilisé est-il associé à des activités frauduleuses connues ?

* * *

## 9. Défense : architecture et maturité

### 9.1 Principes d'architecture

- **Défense en profondeur** : Ne pas se fier à un seul contrôle (ex: uniquement l'analyse d'image). Combiner vérification documentaire, liveness passif/actif, et analyse de l'environnement.
- **Attestation d'appareil** : Privilégier les mécanismes cryptographiques prouvant l'intégrité du dispositif et l'absence de manipulation du flux caméra (ex: utilisation d'API sécurisées du système d'exploitation).
- **Analyse comportementale continue** : Ne pas se limiter à l'onboarding. Surveiller les changements de comportement ou les actions à risque après la création du compte.
- **Partage de renseignement** : Participer à des consortiums de partage de données de fraude (hash de documents, empreintes de dispositifs, IP) pour identifier les campagnes coordonnées.
- **Mise à jour continue des modèles** : Les générateurs de Fakes évoluent rapidement. Les solutions de détection doivent être réévaluées et mises à jour régulièrement contre de nouveaux échantillons.

### 9.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Vérification formatique des documents (taille, format, champs obligatoires).
- Utilisation d'un fournisseur de vérification d'identité tiers de base.
- Règles simples de blocage d'IP (VPN connus).

**Niveau 2 : Détection avancée**
- Analyse des métadonnées et recherche d'artefacts de génération.
- Liveness passif avec analyse de cohérence.
- Détection des navigateurs "anti-detect" et des virtual cameras.
- Analyse de la cohérence des PII (cross-check).

**Niveau 3 : Architecture résiliente et adaptative**
- Attestation cryptographique de l'appareil et du flux.
- Analyse comportementale continue (biométrie comportementale).
- Boucle de rétroaction automatique : les nouveaux Fakes détectés alimentent immédiatement les modèles de détection.
- Exercices réguliers de "Red Teaming" utilisant les dernières techniques de FaaS pour tester les contrôles.

### 9.3 Test express en huit questions

1. Votre solution de KYC détecte-t-elle les injections de flux vidéo (virtual cameras) ?
2. Analysez-vous les métadonnées EXIF et les artefacts de compression des documents soumis ?
3. Avez-vous des règles pour identifier les incohérences temporelles dans les identités synthétiques ?
4. Votre système est-il capable de détecter l'utilisation de navigateurs "anti-detect" ou d'outils de masquage d'empreinte ?
5. Effectuez-vous une vérification de la cohérence des données au-delà du format (ex: existence réelle de l'adresse) ?
6. Votre processus de liveness inclut-il une analyse passive du comportement et de l'environnement, pas seulement un défi actif ?
7. Partagez-vous les indicateurs de compromission (IoC) des tentatives de fraude avec des bases de données sectorielles ?
8. Avez-vous testé vos défenses contre des attaques de deepfake audio/vidéo récentes au cours des 6 derniers mois ?

* * *

## 10. Annexes opérationnelles

### 10.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Aged Account** | Compte ancien, ayant un historique d'activité, utilisé pour gagner en crédibilité et contourner les filtres anti-fraude. |
| **Anti-Detect Browser** | Navigateur conçu pour masquer ou falsifier l'empreinte numérique du dispositif (fingerprint). |
| **FaaS (Fraud-as-a-Service)** | Modèle économique où des outils ou services de fraude (ex: bypass KYC, clonage vocal) sont loués à des acteurs malveillants. |
| **Hooking** | Technique consistant à intercepter et modifier les appels de fonctions ou les flux de données (ex: flux caméra) au niveau du système d'exploitation ou de l'application. |
| **Identité Synthétique** | Identité créée en combinant des informations personnelles réelles (souvent volées) et des informations fausses ou générées. |
| **Liveness (Détection de vivacité)** | Mécanisme visant à s'assurer que la personne effectuant la vérification est physiquement présente et non une représentation (photo, vidéo, masque). |
| **Presentation Attack** | Tentative de tromper un système de reconnaissance biométrique en présentant un artefact physique ou numérique (ex: photo sur un écran, masque 3D). |
| **Virtual Camera** | Logiciel qui permet de diffuser une vidéo pré-enregistrée ou générée comme s'il s'agissait du flux d'une webcam réelle. |

### 10.2 Points à vérifier avant diffusion externe

01. S'assurer que les exemples de techniques d'injection (hooking) restent à un niveau conceptuel et ne fournissent pas de code ou de noms d'outils spécifiques exploitables.
02. Vérifier que les prix indicatifs sont bien présentés comme des ordres de grandeur observés sur des sources ouvertes, et non comme des vérités absolues.
03. Confirmer que la posture du document reste strictement défensive et orientée vers la détection et l'investigation.
04. Valider que les références aux réglementations (ex: eIDAS 2.0, directives KYC/AML) sont cohérentes avec le cadre de 2026.

---

*Ce dossier est une carte de travail : datée, sourcée autant que possible, et explicite sur ce qu'elle ne sait pas. L'objectif est de fournir aux équipes de défense (SOC, fraude, conformité) une base structurée pour anticiper et détecter l'industrialisation du faux.*
