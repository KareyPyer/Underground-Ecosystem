# Veille Underground — Dossier de mise en œuvre SOC (CAC40/FTSE100/DAX)

Nov 26, 2026 · @November-Squad

## 1. Synthèse pour la direction

**Recommandation : créer en 12 mois un service de veille « underground » rattaché au SOC, passif et défensif, qui produit des actions (révoquer, bloquer, corriger, notifier) et non des bulletins seuls.** La collecte sur les espaces criminels est confiée à des fournisseurs sous contrat. L'effort interne porte sur la corrélation avec les actifs du groupe et sur la réponse.

L'ébauche constitue un bon catalogue de départ, mais elle n'est pas déployable telle quelle dans un grand groupe. Plusieurs outils « gratuits » qu'elle cite sont limités ou payants en usage professionnel (section 2).

**Décisions demandées au comité sécurité**

- [ ] Désigner un sponsor (RSSI groupe) et un responsable de service CTI.
- [ ] Valider par écrit la posture : aucune interaction avec les acteurs, aucun achat de données, aucun téléchargement de fuites par le SOC.
- [ ] Faire instruire le cadre juridique (juridique, DPO, conformité) avant la première collecte nominative.
- [ ] Ouvrir le budget d'un fournisseur de renseignement sur identifiants volés et revendications (section 12).
- [ ] Fixer qui peut révoquer des sessions et des clés 24 h/24, filiales comprises.

**Cibles à 12 mois** (proposées, à calibrer sur 3 mois de mesure)

| Résultat | Cible |
| --- | --- |
| Session ou clé exposée confirmée, jusqu'à sa révocation | moins de 1 h |
| Alerte critique, jusqu'à sa qualification | moins de 30 min, 24 h/24 |
| Revendication visant le groupe, jusqu'à la première évaluation écrite | moins de 4 h |
| Domaines du groupe et des filiales sous surveillance | 100 % |
| Alertes critiques jugées utiles par leurs destinataires | plus de 70 % |

**Hypothèses retenues, faute d'indication** : groupe international avec filiales, SOC 24/7 et SIEM existants, secteur non précisé, entité probablement soumise à NIS2. Les volets finance (DORA), produits numériques (CRA) et crypto sont signalés comme conditionnels.

## 2. Analyse du dépôt et de l'ébauche

Le dépôt fournit un socle de connaissances solide et défensif ; il reste à le transposer à l'échelle d'un grand groupe et à son SOC. L'archive reçue (`underground-main`) contient six documents rédigés en français.

### 2.1 Ce que contient le dépôt

| Document | Apport principal | Utilité pour le SOC |
| --- | --- | --- |
| Veille Marché Souterrain & Menaces IA (dossier de travail) | Audit de 30 affirmations, état au 22/11/2026, 10 besoins en renseignement, architecture, backlog | Très forte : base de ce dossier |
| L'économie souterraine des données, des accès et des agents IA | Surfaces d'accès, détection du LLMjacking, agents et MCP, plan 30-60-90 | Forte |
| Commerce clandestin de bases de données | Exfiltration, signaux, canaris, preuve d'appartenance | Forte |
| Commerce clandestin des codes source et modèles d'IA | Télémétrie, règles, honeytokens, enquête | Forte si le groupe développe des modèles |
| Marché noir des données cryptographiques | Chemin de signature, blanchiment | Faible hors activité crypto |
| Outils d'exploration des réseaux P2P | Mesure de réseaux, biais, éthique | Très faible : recherche, à tenir hors du SOC |

### 2.2 Limites du dépôt pour un groupe du CAC40/FTSE100/DAX

- **Échelle** : le cahier de lancement suppose une ETI de 500 à 5 000 salariés et un analyste CTI.
- **Construire avant d'exploiter** : il prévoit une plateforme développée en interne. Un grand SOC doit d'abord brancher la veille sur son SIEM, son SOAR et son outil de tickets.
- **Angles absents ou brefs** : filiales et fusions-acquisitions, fraude et marque, protection des dirigeants, systèmes industriels, astreinte 24/7, gestion de crise.
- **Incohérence interne** : les « cinq surfaces d'accès » ont deux définitions différentes selon le document. La section 3 en fixe une seule.
- **Date à corriger** : le dossier de travail date le vote du Sénat sur la loi Résilience de mars 2026. Les sources consultées indiquent [mars 2025](https://www.pilote-nis2.fr/guides/loi-resilience-nis2-france).
- **Preuves** : de nombreux chiffres viennent de presse spécialisée ou d'éditeurs. Le dépôt le signale lui-même ; ils sont à revérifier avant toute diffusion.

### 2.3 Corrections à apporter à l'ébauche

| Point de l'ébauche | Constat | Action |
| --- | --- | --- |
| Ransomware.live « open source et gratuit » | L'API v2 [n'est pas destinée à l'usage en entreprise](https://www.ransomware.live/api). Les [conditions](https://www.ransomware.live/t&c) interdisent l'usage commercial sans accord écrit | Demander l'accord, puis utiliser l'API PRO (clé gratuite) |
| TheHive présenté comme open source | TheHive 5 est [distribué commercialement](https://docs.strangebee.com/thehive/installation/licenses/about-licenses/) ; la [licence gratuite](https://strangebee.com/thehive) est très limitée. Cortex reste libre | Licence payante, ou outil de tickets existant |
| OpenCTI | Édition communautaire sous [Apache 2.0](https://docs.opencti.io/latest/administration/enterprise/) ; SSO avancé, audit et gestion des PIR relèvent de l'[édition payante](https://filigran.io/products/opencti) | Budgéter l'édition entreprise |
| Valhalla, règles YARA « gratuites » | L'accès libre est un [jeu de démonstration](https://www.nextron-systems.com/?p=3008) ; le flux complet est un abonnement | Compléter avec [YARA Forge](https://github.com/YARAHQ/yara-forge/releases) |
| Have I Been Pwned | Les données de logs d'infostealers exigent un [abonnement Pro](https://haveibeenpwned.com/Subscription) | Souscrire et vérifier les domaines |
| Intelligence X | Compte gratuit [très limité](https://bellingcat.gitbook.io/toolkit/more/all-tools/intelx.io) ; l'intégration commerciale exige une [licence](https://raw.githubusercontent.com/IntelligenceX/SDK/master/README.md) | Mettre en concurrence avec les fournisseurs CTI |
| Dehashed | Offre gratuite incertaine (sources divergentes) ; restitue des données personnelles de tiers | Écarter tant que le DPO n'a pas validé |
| « The CyberWire Daily » attribué à The Record | C'est un média distinct (N2K CyberWire) | Corriger |
| Télécharger un log ou un échantillon dans une VM | Risque juridique et technique pour un SOC | Interdire les logs volés ; échantillons réservés au laboratoire d'analyse |
| Flux abuse.ch (absent de l'ébauche, présent dans le dépôt) | Gratuit sous [conditions d'usage raisonnable](https://abuse.ch/terms-of-use/) ; offre [commerciale](https://www.spamhaus.com/data-access/abusech-api/) distincte | Faire qualifier l'usage du groupe |

Manquent aussi à l'ébauche : les besoins en renseignement, la qualification des alertes, les playbooks, les rôles, les indicateurs et le budget.

## 3. Périmètre et besoins en renseignement

Tout ce qui est collecté doit se rattacher à un besoin prioritaire (PIR) qui soutient une décision ; le reste n'est pas collecté.

### 3.1 Définitions et surfaces surveillées

« Underground » désigne ici les forums et places de marché criminels, les canaux de messagerie, les sites de revendication, les marchés de logs et les registres piégés. La veille porte sur ce qui s'y dit **du groupe, de ses tiers et de ses technologies**.

| Surface | Ce que vise l'attaquant | Signal défensif |
| --- | --- | --- |
| S1. Poste et identité humaine | Mots de passe, cookies, jetons SSO | Présence dans des logs, rejeu de session |
| S2. Identité machine | Clés d'API et cloud, jetons CI et OAuth | Usage hors profil, secret retrouvé publiquement |
| S3. Infrastructure exposée | VPN, équipements de bordure, services d'IA ou MCP sans authentification | Offre d'accès, scan de sa propre surface |
| S4. Chaîne d'approvisionnement | Paquets, actions CI, prestataires, SaaS, skills | Avis de compromission, revendication citant un tiers |
| S5. Personnes et marque | Dirigeants, salariés recrutés, clients fraudés | Faux domaines, faux profils, offres de complicité |

### 3.2 Inventaire des actifs à surveiller

Cet inventaire est le prérequis le plus long : sans lui, la veille ne sait pas ce qui la concerne.

- Domaines de messagerie et web, filiales et entités acquises comprises.
- Plages IP, numéros d'AS, portails d'accès distant, fournisseurs d'identité.
- Comptes cloud, organisations de dépôts de code, registres, fournisseurs d'IA.
- Marques, produits, noms de projets sensibles (liste à diffusion restreinte).
- Fournisseurs critiques, infogérants, éditeurs SaaS ayant accès aux données.
- Dirigeants et fonctions exposées, avec information préalable des personnes.
- Marqueurs synthétiques (comptes, clés, documents canaris) propres à chaque emplacement.

### 3.3 Besoins prioritaires en renseignement

| PIR | Question | Décision soutenue | Cadence |
| --- | --- | --- | --- |
| PIR-01 | Nos identifiants ou sessions figurent-ils dans des logs ou des fuites récentes ? | Révoquer, réinitialiser, isoler le poste | Continu |
| PIR-02 | Un accès à notre SI est-il proposé à la vente ? | Ouvrir un incident, chasser la compromission | Continu |
| PIR-03 | Une revendication nous visant est-elle crédible ? | Activer ou non la cellule de crise | À l'événement |
| PIR-04 | Une clé, un secret ou un service d'IA est-il exposé ou abusé ? | Révoquer, plafonner, fermer | Continu |
| PIR-05 | Un tiers critique est-il compromis ? | Couper les flux, changer les secrets partagés | Continu |
| PIR-06 | Une dépendance, une action CI ou un skill utilisé est-il piégé ? | Geler, épingler, faire tourner les secrets | Continu |
| PIR-07 | Quelles failles exploitées touchent notre parc ? | Prioriser les correctifs | Quotidien |
| PIR-08 | Quels acteurs visent notre secteur et nos pays ? | Adapter détections et exercices | Hebdomadaire |
| PIR-09 | Prépare-t-on une fraude, une usurpation ou un DDoS contre nous ? | Retirer le domaine, alerter, protéger | Continu |
| PIR-10 | Des salariés ou prestataires sont-ils sollicités comme complices ? | Saisir la sûreté et les RH, sans enquête sauvage | À l'événement |
| PIR-11 | Quelles évolutions du marché ou du droit changent nos priorités ? | Arbitrer investissements et conformité | Mensuel |

**Fiche PIR à tenir** : propriétaire, actifs concernés, sources, seuil d'alerte, destinataires, délai attendu, date de revue.

**Hors périmètre** : infiltration, contact avec des vendeurs, achat, riposte, cartographie de réseaux P2P, surveillance de salariés.

## 4. Cadre juridique, éthique et sécurité opérationnelle

La veille est licite sous conditions, et la CNIL fournit un cadre directement applicable : sa fiche sur la [recherche sur Internet de fuites d'informations](https://cnil.fr/fr/la-recherche-sur-internet-de-fuites-dinformations-rifi) (RIFI, janvier 2022). Cette section n'est pas un avis juridique.

### 4.1 Exigences tirées de la fiche CNIL

| Sujet | Règle à appliquer |
| --- | --- |
| Base légale | Intérêt légitime possible, après analyse au cas par cas de la nécessité et de la proportionnalité |
| Mots-clés | Liés à la finalité ; éviter les données personnelles réelles, préférer des marqueurs synthétiques ; pas de données sensibles |
| Minimisation | Ne garder que ce qui correspond ; filtrer, pseudonymiser en cas de doute |
| Fichiers d'un autre organisme | Suppression dès identification |
| Conservation | Durée définie ; suppression très rapide des faux positifs |
| Prestataire | Sous-traitant au sens de l'article 28 du RGPD, contrat obligatoire |
| Accès | Habilitations restreintes, confidentialité renforcée, chiffrement |
| Personnes | Information (charte, politique de confidentialité) et exercice des droits |
| Limites | Aucune faille exploitée, aucune protection contournée, aucun mot de passe cassé, aucun identifiant usurpé |

Un domaine ou un e-mail professionnel est souvent le seul mot-clé efficace pour les logs. Cet écart avec la recommandation sur les données réelles doit être justifié et documenté avec le DPO.

### 4.2 Autres textes à instruire

| Texte | Enjeu pour la veille | État |
| --- | --- | --- |
| Code pénal, art. 323-1 à 323-8 | Atteintes aux systèmes ; détention de données ou d'outils | À cadrer par le juridique |
| Code pénal, art. 321-1 (recel) | Détention de données volées | À cadrer par le juridique |
| RGPD, art. 33 et 34 | Notification à la CNIL sous 72 h, information des personnes si risque élevé | En vigueur |
| NIS2 et loi Résilience | Alerte précoce 24 h, notification 72 h, rapport à un mois ([art. 23](https://advisera.com/fr/nis2/obligations-dinformation/)) | Loi [adoptée en première lecture le 17/11/2026](https://www.channelnews.fr/lassemblee-nationale-adopte-la-loi-resilience-en-premiere-lecture-160239) ; commission mixte paritaire et promulgation attendues |
| DORA (entités financières) | Notification initiale [4 h après classification, 24 h après détection au plus](https://www.dlapiper.com/en-at/insights/publications/derisk-newsletter/2025/seconds-matter-understanding-dora-s-real-time-response-requirements) | En vigueur |
| CRA (fabricants de produits numériques) | Signalement des failles activement exploitées et incidents graves via la [plateforme ENISA](https://www.enisa.europa.eu/cra-srp/) | Applicable depuis le 11/09/2026 |
| Droit du travail, CSE | Surveillance pouvant concerner des salariés | Consultation à vérifier avec les RH |
| Droit des pays des filiales | Collecte et transferts de données | Revue pays par pays |

### 4.3 Lignes rouges

1. Aucun achat de données, d'accès ou de « services de retrait » à un acteur.
2. Aucun message, négociation ou réaction : la négociation relève de la direction de crise et de ses conseils.
3. Aucun test d'un identifiant ou d'une clé qui n'appartient pas au groupe.
4. Aucun téléchargement d'une archive de fuite ou d'un log par le SOC. Un échantillon utile à la preuve passe par le juridique et un prestataire mandaté.
5. Aucun compte sous fausse identité sur un espace fermé sans décision écrite du juridique et de la direction. Le recours à un fournisseur spécialisé est la règle.
6. Aucune personne nommée sur la seule foi d'une revendication.

### 4.4 Sécurité opérationnelle des analystes

- Poste et sortie réseau dédiés, non attribuables au groupe, sans accès au SI de production.
- Navigateur jetable ; aucune session personnelle ou professionnelle ouverte.
- Captures et liens traités comme hostiles ; pas d'ouverture de fichier hors laboratoire.
- Les requêtes envoyées à un service tiers révèlent vos centres d'intérêt : ne jamais y saisir un nom de projet secret ou un mot de passe.
- Rotation des analystes exposés à des contenus pénibles et soutien disponible ; procédure de signalement immédiat des contenus illicites.
- Marquage TLP 2.0 de tout livrable (CLEAR, GREEN, AMBER, AMBER+STRICT, RED).

## 5. Organisation et gouvernance

La CTI qualifie, le SOC agit 24/7, et les propriétaires d'actifs remédient ; aucune alerte n'existe sans propriétaire.

### 5.1 Rôles et effectifs

Les effectifs sont une estimation de dimensionnement, à ajuster au volume mesuré.

| Rôle | Mission | ETP |
| --- | --- | --- |
| Responsable CTI | PIR, fournisseurs, restitution à la direction | 1 |
| Analystes CTI | Qualification, enquêtes, bulletins | 3 à 4 |
| Ingénieur plateforme et automatisation | Connecteurs, SOAR, qualité des données | 1 à 2 |
| Ingénieur détection | Règles issues de la veille | 1 |
| SOC niveaux 1 et 2 (existant) | Tri hors heures ouvrées, exécution des playbooks | Quote-part |
| Référents IAM, cloud, DevSecOps, fraude | Remédiation | Quote-part, nommés |
| DPO et juriste référents | Validation, notifications | Quote-part, nommés |

Hors heures ouvrées, le SOC exécute les playbooks et appelle une astreinte CTI pour les cas P1 ambigus.

### 5.2 RACI

R réalise, A rend compte, C consulté, I informé.

| Activité | RSSI | CTI | SOC | CSIRT | IT/IAM | Juridique/DPO | Communication |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fixer les PIR | A | R | C | C | C | C | I |
| Choisir les fournisseurs | A | R | C | I | I | C | I |
| Qualifier une alerte | I | A/R | R | C | I | I | I |
| Révoquer sessions et clés | I | C | A | C | R | I | I |
| Évaluer une revendication | I | R | C | A | C | C | C |
| Notifier les autorités | A | C | I | C | I | R | C |
| Parler à l'extérieur | C | C | I | C | I | C | A/R |
| Créer une détection | I | C | A/R | C | C | I | I |

### 5.3 Instances

| Instance | Fréquence | Objet |
| --- | --- | --- |
| Point de tri CTI-SOC | Quotidien, 15 min | Alertes ouvertes, blocages |
| Revue de menace | Hebdomadaire | Faits marquants, détections à créer, correctifs |
| Comité de pilotage | Mensuel | Indicateurs, fournisseurs, écarts de couverture |
| Comité sécurité groupe | Trimestriel | Tendances, scénarios, arbitrages |
| Revue juridique et DPO | Semestrielle | Finalités, durées, accès, registre des traitements |

### 5.4 Filiales et partage externe

- Un correspondant et un contact d'astreinte par filiale, avec droit de révocation clair.
- Une entité acquise entre dans l'inventaire dès la signature, avant tout raccordement réseau.
- Partage avec l'ANSSI/CERT-FR, l'InterCERT France, le CERT ou l'ISAC sectoriel, selon des règles TLP écrites.
- Dépôt de plainte préparé à l'avance. La loi LOPMI conditionne l'indemnisation assurantielle à une plainte sous 72 h : à confirmer avec le courtier.

## 6. Sources de collecte

Combiner quatre cercles : télémétrie interne, autorités, fournisseurs sous contrat, sources ouvertes. Le gratuit complète, il ne couvre pas seul les PIR critiques.

### 6.1 Catalogue

Cote : A source primaire ; B analyste reconnu avec méthode ; C presse ou agrégateur ; D non sourcé ; E revendication d'acteur.

| Source | Cote | PIR | Accès et réserve |
| --- | --- | --- | --- |
| Journaux IdP, EDR, proxy, cloud, facturation IA | A | 01, 02, 04 | Interne ; à brancher en premier |
| Honeytokens et canaris | A | 01, 04, 06 | Interne ; signal très fiable |
| [CERT-FR](https://www.cert.ssi.gouv.fr) (alertes, avis, indicateurs) | A | 07, 08 | Flux RSS publics |
| CERT-EU, ENISA, Europol, MITRE ATT&CK et ATLAS | A | 08, 11 | Public |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), avec EPSS et OSV | A/B | 07, 06 | API et fichiers publics |
| [Have I Been Pwned](https://haveibeenpwned.com/API/v3) | B | 01 | Domaines vérifiés ; abonnement pour les logs |
| Fournisseur « logs et identifiants » | B | 01 | Payant ; critère le plus structurant |
| Fournisseur CTI « forums, marchés, courtiers d'accès » | B | 02, 08, 10 | Payant ; couverture à tester |
| Fournisseur « marque et domaines » | B | 09 | Payant ; retrait inclus |
| Notation de surface et des tiers | B/C | 05 | Payant ; ne remplace pas la CTI |
| [Ransomware.live](https://www.ransomware.live/api) | E (revendications) | 03, 05, 08 | API PRO, accord écrit pour l'usage en entreprise |
| [MISP](https://www.misp-project.org) et communautés | B/C | 08 | Libre ; filtrer avant détection |
| AlienVault OTX, Maltiverse | C | 08 | Enrichissement ; conditions à vérifier |
| abuse.ch (URLhaus, ThreatFox, MalwareBazaar) | B | 08 | Clé requise, usage raisonnable |
| Registres PyPI, npm, GitHub Advisory | A/B | 06 | Public |
| Rapports d'éditeurs (Mandiant, Unit 42, Sophos, Sekoia, Intrinsec…) | B | 08, 11 | Public ; sources intéressées |
| BleepingComputer, The Record, LeMagIT, Risky Business | C | 11 | Détection précoce, jamais seule |
| The DFIR Report | B | 08 | Modes opératoires utiles à la détection |

### 6.2 Trois mesures à ne jamais confondre

- **Discussions de forums** : des intentions et des offres.
- **Revendications de sites de fuite** : des annonces non vérifiées.
- **Télémétrie** : des machines infectées et des identifiants observés.

L'ANSSI estime, selon le dépôt (Panorama 2025), que 65 % des revendications de vol relevaient du bluff ou du recyclage. À reconfirmer dans le [Panorama](https://cyber.gouv.fr/actualites/panorama-de-la-cybermenace-2025/) avant citation.

### 6.3 Grille de sélection des fournisseurs

Candidats à consulter, sans recommandation ni évaluation de ma part : Recorded Future, Intel 471, Flashpoint, KELA, Flare, SOCRadar, Group-IB, CrowdStrike, Sekoia, Intrinsec.

| Critère | Poids | Test pendant l'essai (30 jours) |
| --- | --- | --- |
| Couverture des logs sur nos domaines | 25 % | Nombre d'expositions réelles et inédites |
| Fraîcheur | 20 % | Délai entre infection et alerte |
| Précision | 15 % | Part de doublons et de recyclé |
| Licéité et RGPD | 15 % | Méthode de collecte, localisation, sous-traitants, article 28 |
| Intégration | 10 % | API, STIX/TAXII, SOAR |
| Analyse humaine et langues | 10 % | Réponse à une demande d'enquête |
| Coût total et réversibilité | 5 % | Export des données, clauses de sortie |

Comparer au moins deux fournisseurs en parallèle sur le même périmètre et la même période.

### 6.4 Fiche source

Nom, type, cote, PIR, durée de validité, conditions d'usage validées, coût, propriétaire, cadence, dernier contrôle. Une source sans validation juridique reste désactivée.

## 7. Architecture et outillage

Assembler plutôt que construire : une plateforme de renseignement au centre, reliée au SIEM, au SOAR et à l'inventaire. Le développement interne se limite à la corrélation avec les actifs du groupe.

&#91;embedded content: architecture de la veille · des sources à l'action\]

### 7.1 Composants

| Fonction | Option de référence | Remarque |
| --- | --- | --- |
| Plateforme de renseignement | OpenCTI (édition entreprise) | Graphe STIX 2.1, connecteurs, PIR |
| Partage d'indicateurs | MISP | Communautés et filiales |
| Corrélation et détection | SIEM existant | Règles au format Sigma |
| Orchestration | SOAR existant | Actions de révocation avec garde-fous |
| Suivi des cas | ITSM ou module incident existant ; TheHive sous licence | Éviter un troisième outil de tickets |
| Analyse d'observables | Cortex, bac à sable interne | Ne pas soumettre de fichier interne à un service public |
| Détection d'artefacts | YARA (signature-base, YARA Forge, flux payant) | Tester avant production |
| Secrets | Coffre-fort et scan des dépôts | Blocage à la publication |
| Preuves | Stockage objet immuable, empreinte SHA-256 | Chiffré, accès journalisé |

### 7.2 Modèle de données minimal

| Objet | Champs indispensables | Équivalent STIX 2.1 |
| --- | --- | --- |
| Source | Cote, conditions, validité | identity |
| Élément brut | Date, adresse, empreinte, TLP | observed-data, artifact |
| Affirmation | Énoncé, confiance, preuves, date de péremption | report, opinion, note |
| Acteur, outil, campagne | Alias, statut daté | threat-actor, intrusion-set, malware, campaign |
| Indicateur | Valeur, score, expiration | indicator |
| Actif du groupe | Propriétaire, criticité, filiale | Extension interne |
| Alerte | PIR, gravité, actions, horodatages | Objet du SOAR |

Les secrets découverts ne sont jamais stockés en clair : conserver une empreinte, un masque partiel et la référence du compte.

### 7.3 Priorité d'un élément

```latex
P = R \times A \times F \times C
```

R : pertinence pour nos actifs ; A : action possible ; F : fraîcheur ; C : crédibilité de la source (A = 1 ; B = 0,8 ; C = 0,6 ; D = 0,3 ; E = 0,1). Seuils de départ du dépôt : alerte à partir de 0,6 ; bulletin de 0,3 à 0,6 ; archive en dessous.

Ce score a un défaut : une revendication (cote E) citant le groupe ne dépasserait jamais 0,1. **Règle de contournement obligatoire** : toute mention directe d'un actif du groupe est examinée par un analyste, quel que soit le score. De même pour tout déclenchement de honeytoken.

### 7.4 Exigences de sécurité de la chaîne

- SSO, MFA résistant à l'hameçonnage, rôles minimaux, journal d'accès.
- Cloisonnement de la zone de collecte ; aucune exécution de contenu collecté.
- Dépendances et actions CI épinglées par empreinte, nomenclature logicielle (SBOM).
- Tout modèle de langage qui lit du contenu collecté travaille sans outils, sans secrets et sans accès réseau.
- Chaque phrase générée cite un extrait vérifiable ; relecture humaine avant diffusion.
- Aucune donnée personnelle ou secrète envoyée à un modèle externe non contractualisé.

## 8. Processus opérationnels et qualification

Chaque élément suit le même chemin : correspondance avec un actif, qualification, gravité, action, retour d'expérience.

### 8.1 Qualification en six questions

1. Quel actif du groupe est concerné, et qui en est propriétaire ?
2. L'information est-elle nouvelle, ou recyclée d'une fuite connue ?
3. Que vaut la source (cote A à E) et existe-t-il une seconde source ?
4. Les journaux internes confirment-ils ou contredisent-ils ?
5. L'accès ou le secret est-il encore valide (vérifié chez nous, sans l'utiliser contre un tiers) ?
6. Quelle action, par qui, avant quand ?

Noter séparément la **probabilité** (peu probable, probable, très probable) et la **confiance** dans l'analyse (faible, moyenne, élevée).

### 8.2 Gravité et délais

| Niveau | Exemples | Prise en charge | Première action |
| --- | --- | --- | --- |
| P1 critique | Session d'administrateur dans un log ; accès au SI en vente ; honeytoken utilisé ; secret de production exposé | 15 min, 24/7 | 1 h |
| P2 haute | Compte standard dans un log récent ; tiers critique revendiqué ; faille exploitée sur un actif exposé | 1 h, 24/7 | 4 h |
| P3 moyenne | Domaine usurpateur sans contenu actif ; ancienne fuite avec comptes encore actifs | 1 jour ouvré | 5 jours |
| P4 information | Tendance, rapport, acteur du secteur | Bulletin | Revue hebdomadaire |

Un doute entre deux niveaux se tranche vers le plus grave pendant la première heure.

### 8.3 Rythme de travail

| Quand | Tâches |
| --- | --- |
| En continu | Alertes automatiques, honeytokens, coûts d'IA |
| Chaque matin | File des alertes, KEV et CERT-FR, nouvelles revendications (secteur, tiers), santé des collecteurs |
| Chaque semaine | Bulletin, détections à créer, relance des remédiations, domaines suspects |
| Chaque mois | Rapport de direction, statuts des forums et groupes, exactitude de 10 affirmations |
| Chaque trimestre | PIR, fournisseurs, scénarios, exercice, accès et purges |

### 8.4 Péremption des informations

| Information | Validité avant relecture |
| --- | --- |
| Statut d'un forum ou d'un groupe, prix | 1 mois |
| Texte juridique, calendrier | 3 mois |
| Cadre d'analyse | 12 mois |
| Indicateur technique (IP, domaine, empreinte) | Expiration par type, courte pour les IP |

### 8.5 Livrables

| Livrable | Cadence | Destinataires |
| --- | --- | --- |
| Alerte P1 ou P2 | Immédiat | SOC, CSIRT, propriétaire |
| Flash | Moins de 24 h | RSSI, DSI, filiales concernées |
| Bulletin technique | Hebdomadaire | SOC, IT, développement |
| Note de direction | Mensuelle | RSSI, comité sécurité |
| Revue de menace et scénarios | Trimestrielle | Direction |

Chaque livrable commence par sa conclusion, puis donne les faits sourcés, la confiance, l'action attendue et ce qui reste inconnu.

## 9. Playbooks de réponse

Huit playbooks couvrent l'essentiel ; chacun doit être testé avant la mise en astreinte.

### PB-01 Compte ou session dans un log d'infostealer (PIR-01)

1. Identifier la personne, le poste, la date d'infection supposée et les services visés.
2. Révoquer toutes les sessions et jetons, **avant** de réinitialiser le mot de passe.
3. Vérifier les méthodes MFA, les appareils enregistrés, les consentements OAuth et les règles de messagerie.
4. Isoler et réinstaller le poste. S'il s'agit d'un poste personnel, bloquer son accès et accompagner la personne.
5. Faire tourner les secrets présents sur le poste : clés, jetons de dépôts, VPN, coffres.
6. Chasser le rejeu dans les journaux depuis la date d'infection.
7. Évaluer la violation de données avec le DPO.

**Piège** : changer le mot de passe sans nettoyer le poste redonne la nouvelle session au voleur.

### PB-02 Accès au SI proposé à la vente (PIR-02)

1. Conserver l'annonce (capture datée, empreinte) sans répondre.
2. Recouper les indices : secteur, pays, taille, technologie, niveau de privilège.
3. Ouvrir un incident P1 si la correspondance est plausible.
4. Chasser sur les accès distants, comptes récents, outils de prise en main, volumes sortants.
5. Révoquer et durcir les accès suspects ; informer le CERT-FR.

### PB-03 Revendication d'extorsion ou de fuite (PIR-03)

1. Enregistrer la revendication, cotée E.
2. Vérifier le recyclage et l'antériorité.
3. Faire comparer l'échantillon disponible aux formats, identifiants internes et canaris, par une personne habilitée.
4. Confronter dates et volumes aux journaux ; les geler avant rotation.
5. Rendre un avis : crédible, recyclé, non étayé. Indiquer la confiance.
6. Activer la crise, la communication et les notifications selon le cas.

### PB-04 Secret ou clé exposé, abus de capacité d'IA (PIR-04)

1. Révoquer la clé ; poser ou abaisser le plafond de dépense chez le fournisseur.
2. Chercher les clés, comptes de service et ressources créés avec elle.
3. Vérifier que la journalisation n'a pas été modifiée.
4. Trouver la fuite d'origine : dépôt, journal de CI, poste, service exposé.
5. Chiffrer le coût, ouvrir la contestation avec le fournisseur, prévenir l'assureur.

### PB-05 Tiers critique compromis (PIR-05)

1. Lister les flux, comptes, jetons et données partagés avec lui.
2. Suspendre ou restreindre les interconnexions ; faire tourner les secrets partagés.
3. Exiger par écrit indicateurs, périmètre et chronologie.
4. Surveiller l'usurpation : faux messages du fournisseur, changements de RIB.

### PB-06 Paquet, action CI ou extension piégé (PIR-06)

1. Chercher la version dans les SBOM, dépôts, pipelines et postes.
2. Geler les déploiements concernés et revenir à une version saine.
3. Faire tourner **tous** les secrets accessibles à l'environnement qui l'a exécuté.
4. Chasser la sortie réseau ; épingler par empreinte.

### PB-07 Usurpation, faux domaine, kit de phishing (PIR-09)

1. Capturer les preuves ; bloquer au proxy, au DNS et à la messagerie.
2. Demander le retrait à l'hébergeur et au bureau d'enregistrement.
3. Chercher les clics et les saisies d'identifiants ; appliquer PB-01 si besoin.
4. Alerter la fraude, le service client et, le cas échéant, déposer plainte.

### PB-08 Sollicitation de complice ou menace visant une personne (PIR-10)

1. Restreindre la diffusion (TLP:RED) et saisir sûreté et juridique.
2. En cas de danger physique, contacter les forces de l'ordre sans délai.
3. Ne lancer aucune enquête sur un salarié hors procédure validée.
4. Renforcer les contrôles sur les fonctions visées sans désigner de suspect.

## 10. Détection et intégration au SOC

Une information de veille n'a de valeur que si elle devient une règle, un blocage, une chasse ou une correction.

### 10.1 Cas d'usage prioritaires

| Cas d'usage | Journaux | Logique | ATT&CK |
| --- | --- | --- | --- |
| Rejeu de session | IdP, proxy | Même session, appareil ou réseau incohérent | T1539 |
| Compte exposé réutilisé | IdP, VPN | Connexion d'un compte de la liste exposée | T1078 |
| Exécution induite par faux CAPTCHA (ClickFix) | EDR | Interpréteur lancé par l'utilisateur avec adresse distante | T1204 |
| Vol de secrets sur poste | EDR | Processus inhabituel lisant bases de navigateur ou fichiers de clés | T1555.003, T1552.001 |
| Honeytoken utilisé | Cloud, IdP | Toute utilisation | T1078 |
| Abus d'IA | Audit cloud, usage | Nouveau principal, modèle ou région ; journalisation modifiée | T1496, T1078.004 |
| Exfiltration de base | Base, cloud, proxy | Lecture massive suivie d'une sortie nouvelle | T1530, T1567 |
| Compromission CI | Journaux CI, réseau | Nouvelle destination sortante, action non épinglée | T1195.002 |
| Préparation d'un rançongiciel | EDR, AD | Suppression de sauvegardes, outils d'administration inattendus | T1490 |

### 10.2 Exemples de règles Sigma

Ébauches à tester et ajuster avant production.

```yaml
title: Utilisation d'une cle AWS leurre
status: experimental
logsource:
  product: aws
  service: cloudtrail
detection:
  selection:
    userIdentity.accessKeyId:
      - 'AKIA_REMPLACER_PAR_LA_CLE_LEURRE'
  condition: selection
level: critical
```

```yaml
title: Interpreteur lance depuis l'explorateur avec une adresse distante
status: experimental
logsource:
  product: windows
  category: process_creation
detection:
  selection:
    ParentImage|endswith: '\explorer.exe'
    Image|endswith:
      - '\powershell.exe'
      - '\pwsh.exe'
      - '\mshta.exe'
    CommandLine|contains:
      - 'http://'
      - 'https://'
  condition: selection
falsepositives:
  - Scripts d'administration lances a la main
level: high
```

```yaml
title: Modification de la journalisation des appels de modeles Bedrock
status: experimental
logsource:
  product: aws
  service: cloudtrail
detection:
  selection:
    eventSource: 'bedrock.amazonaws.com'
    eventName:
      - 'PutModelInvocationLoggingConfiguration'
      - 'DeleteModelInvocationLoggingConfiguration'
  condition: selection
level: high
```

### 10.3 Honeytokens

- Un leurre unique par emplacement : poste développeur, dépôt, wiki, pipeline, base, base vectorielle.
- Aucun droit réel ; alerte P1 directe ; inventaire tenu à diffusion restreinte.
- Tester chaque mois le déclenchement (cible : alerte en moins de 15 min, selon le délai de journalisation).

### 10.4 Automatisation par le SOAR

| Action | Mode |
| --- | --- |
| Enrichir, dédupliquer, ouvrir un ticket | Automatique |
| Révoquer les sessions d'un compte standard exposé et confirmé | Automatique après période d'observation |
| Bloquer un domaine usurpateur confirmé | Automatique avec liste d'exclusion |
| Comptes à privilèges, comptes de service, clés de production | Validation humaine |
| Notification externe, communication | Jamais automatique |

### 10.5 Boucle de retour

Chaque incident alimente la veille (nouveaux marqueurs, tiers, techniques). Chaque alerte close porte un verdict : utile, doublon, recyclée, faux positif. Ces verdicts servent à noter les sources.

## 11. Menaces IA et agents

L'IA ajoute trois sujets à la veille : des clés revendues, des composants d'agents piégés et des agents internes détournables.

| Menace | Ce que rapporte le dépôt (état au 22/11/2026) | Contrôle prioritaire |
| --- | --- | --- |
| Détournement de capacité d'IA (LLMjacking) | Revente d'accès volés via des passerelles ; coûts pouvant approcher 1 M$ chez une victime (rapport Google/Mandiant du 02/11/2026) | Plafonds durs, clés courtes à portée limitée, alerte sur l'usage |
| Services d'IA exposés | Environ 175 000 serveurs Ollama exposés (SentinelLABS, Censys) | Inventaire externe, proxy authentifiant |
| Skills et serveurs MCP piégés | 341 skills malveillants sur ClawHub (Koi Security) | Liste autorisée, revue, épinglage, bac à sable |
| Agents internes détournés | Injection d'instructions par un contenu lu | Ne pas réunir données privées, contenu non fiable et action externe sans validation humaine |
| Outils d'IA falsifiés | Chaîne du vol Binance partie d'un installateur falsifié | Catalogue logiciel interne, postes sensibles isolés |
| Chaîne CI et passerelles d'IA | Campagne TeamPCP (Trivy, KICS, LiteLLM) ayant touché la Commission européenne | Épinglage, secrets éphémères, filtrage sortant |

Le vol Binance d'environ 6,3 Md$ est confirmé par le [post-mortem de la plateforme](https://www.binance.com/square/post/384314395829022) et la [presse](https://cointelegraph.com/news/binance-fake-job-interviews-compromised-ai-tool-hack). Sa leçon vaut hors crypto : identifier qui peut déclencher une action irréversible, et depuis quel poste. Les autres faits de ce tableau sont repris du dépôt sans nouvelle vérification.

**Mesures à lancer dans les 90 jours**

- [ ] Inventorier clés d'IA, passerelles, agents, serveurs MCP et extensions, avec un propriétaire chacun.
- [ ] Poser des plafonds de dépense chez chaque fournisseur et vérifier qu'ils bloquent réellement.
- [ ] Donner à chaque agent une identité propre, des droits minimaux et un arrêt d'urgence.
- [ ] Journaliser les appels d'outils des agents dans le SIEM.
- [ ] Ajouter au programme de veille les mentions des fournisseurs d'IA et outils utilisés par le groupe.

**Références** : [MITRE ATLAS](https://atlas.mitre.org), OWASP Top 10 pour les applications LLM et pour les applications agentiques.

## 12. Indicateurs, budget et risques

Le service se juge sur les expositions neutralisées à temps, pas sur le volume d'alertes.

### 12.1 Indicateurs

| Famille | Indicateur | Cible à 12 mois |
| --- | --- | --- |
| Réactivité | Délai médian et au 90e centile entre alerte et révocation | Médiane sous 1 h pour P1 |
| Réactivité | Part des P1 prises en charge en 15 min | Plus de 95 % |
| Qualité | Alertes jugées utiles | Plus de 70 % |
| Qualité | Affirmations publiées à double source | Plus de 90 % |
| Couverture | PIR couverts par au moins deux sources | Plus de 80 % |
| Couverture | Filiales dans l'inventaire | 100 % |
| Couverture | Actions CI critiques épinglées | Plus de 90 % |
| Couverture | Clés d'IA sous plafond | 100 % |
| Impact | Détections créées à partir de la veille, par mois | 4 ou plus |
| Santé | Disponibilité des collecteurs | Plus de 95 % |

### 12.2 Budget indicatif annuel

Ordres de grandeur de ma part, **sans devis ni source**, à remplacer par les offres reçues. Le coût du SOC existant est exclu.

| Poste | Socle | Étendu |
| --- | --- | --- |
| Équipe dédiée (6 à 8 ETP) | 600 à 900 k€ | 900 k€ à 1,2 M€ |
| Fournisseurs CTI et identifiants | 150 à 300 k€ | 300 à 700 k€ |
| Marque, domaines, retraits | 30 à 80 k€ | 80 à 200 k€ |
| Plateforme (licences, hébergement) | 50 à 150 k€ | 150 à 300 k€ |
| Juridique, exercices, formation | 40 à 80 k€ | 80 à 150 k€ |
| **Total** | **0,87 à 1,51 M€** | **1,51 à 2,55 M€** |

### 12.3 Registre des risques du projet

| Risque | Parade |
| --- | --- |
| Fatigue d'alerte | Seuils, regroupement, verdicts, revue mensuelle des sources |
| Alertes sans propriétaire | Inventaire avec propriétaire obligatoire |
| Information périmée présentée comme actuelle | Dates de péremption |
| Surinterprétation d'une revendication | PB-03, cote E |
| Mise en cause juridique | Posture passive, validation écrite, purges |
| Plateforme de veille compromise | Cloisonnement, secrets au coffre, honeytokens |
| Injection d'instructions via un contenu collecté | Modèle isolé, sortie contrainte, tests |
| Dépendance à un fournisseur | Deux sources sur les PIR critiques, réversibilité |
| Départ d'une personne clé | Binômes, documentation |
| Dérive vers des actions offensives | Lignes rouges, contrôle du comité de pilotage |

## 13. Feuille de route

Quatre phases sur douze mois, chacune fermée par un jalon de décision.

| Phase | Période | Travaux | Jalon de sortie |
| --- | --- | --- | --- |
| 0. Cadrer | Semaines 1 à 6 | Sponsor, PIR, avis juridique et DPO, inventaire des domaines, essais fournisseurs | Posture et traitements validés |
| 1. Protéger | Mois 2 à 4 | Fournisseur d'identifiants, HIBP, KEV et CERT-FR, PB-01, 03 et 04, premiers honeytokens | PB-01 exécuté en moins de 1 h en exercice |
| 2. Industrialiser | Mois 5 à 8 | OpenCTI, SIEM et SOAR, tiers critiques, marque, huit playbooks, astreinte | Couverture 24/7 tenue un mois |
| 3. Optimiser | Mois 9 à 12 | Chaîne logicielle, agents IA, automatisations, filiales restantes, audit externe | Cibles de la section 12 mesurées |

**Les 30 premiers jours**

- [ ] Vérifier les domaines du groupe sur Have I Been Pwned.
- [ ] Brancher KEV et CERT-FR sur l'inventaire des actifs exposés.
- [ ] Écrire et tester la révocation d'urgence des sessions et des clés.
- [ ] Demander l'accord d'usage à Ransomware.live.
- [ ] Lancer l'essai comparatif de deux fournisseurs, contrat article 28 signé avant toute donnée.
- [ ] Ouvrir le registre des sources et le registre des traitements.

**Exercices à planifier**

| Exercice | Question testée | Quand |
| --- | --- | --- |
| Session d'administrateur dans un log, un dimanche | Qui révoque, en combien de temps ? | Mois 3 |
| Revendication d'extorsion médiatisée | L'avis de crédibilité sort-il en 4 h ? | Mois 5 |
| Clé d'IA abusée, coût qui s'envole | Le plafond bloque-t-il ? | Mois 7 |
| Action CI compromise un vendredi à 17 h | Sait-on quels secrets changer ? | Mois 9 |
| Contenu collecté contenant des instructions piégées | L'isolation du modèle tient-elle ? | Mois 11 |

## 14. Annexes

### A. Gabarit d'alerte

```markdown
[TLP:AMBER] P_ - Titre en une phrase (conclusion)
PIR :            Actif :            Propriétaire :
Observé le :     Détecté le :       Source et cote :
Faits :          (datés, sourcés, sans secret en clair)
Probabilité :    Confiance :
Actions :        (qui, quoi, avant quand)
Inconnu :        (ce qui reste à établir)
Verdict final :  utile / doublon / recyclé / faux positif
```

### B. Registre de surveillance (exemple fictif)

```csv
type,valeur,filiale,criticite,proprietaire,pir
domaine,exemple-groupe.example,Siege,haute,equipe-iam,PIR-01
marque,ProduitFictif,Filiale-A,moyenne,equipe-fraude,PIR-09
tiers,InfogerantFictif,Groupe,haute,direction-achats,PIR-05
canari,svc-leurre-042,Groupe,haute,equipe-soc,PIR-01
```

### C. Questions au fournisseur

1. Comment les données sont-elles obtenues ? Achetez-vous des données ou des accès ?
2. Interagissez-vous avec des acteurs, et sous quel encadrement ?
3. Quel délai médian entre publication et alerte ?
4. Où sont stockées les données, et pendant combien de temps ?
5. Les mots de passe sont-ils masqués par défaut ?
6. Quels sous-traitants, quelles notifications en cas d'incident chez vous ?

### D. Glossaire

| Terme | Définition |
| --- | --- |
| PIR | Besoin prioritaire en renseignement |
| Infostealer, log | Logiciel voleur de secrets ; le log est son butin pour un poste |
| IAB | Courtier d'accès initial |
| Site de fuite | Site où un groupe publie ses revendications et les données volées |
| Honeytoken, canari | Leurre dont toute utilisation ou apparition alerte |
| LLMjacking | Usage frauduleux de capacité d'IA avec les accès d'autrui |
| MCP | Protocole reliant un modèle à des outils |
| STIX, TAXII | Format et transport d'échange de renseignement |
| TLP | Marquage des règles de diffusion |
| KEV | Catalogue des failles activement exploitées |

### E. Méthode, limites et sources

Ce dossier s'appuie sur les six documents du dépôt, votre ébauche et des vérifications web ciblées faites le 26/11/2026. Les pages liées dans le texte n'ont pas toutes été ouvertes : plusieurs constats reposent sur des extraits de recherche. Les liens de référence généraux (CERT-FR, KEV, MISP, ATLAS) sont donnés pour accès, sans relecture.

**À vérifier avant diffusion** : conditions d'usage et tarifs de chaque fournisseur, articles du Code pénal et LOPMI, état de la loi Résilience, chiffres repris du dépôt, noms des événements journalisés dans les règles.
