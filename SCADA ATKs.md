# Catalogue technique des Kits d'Attaque ICS/IoT/SCADA — Architectures, vecteurs, géopolitique et détection

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Industrialisation de la menace » et « Économie souterraine des accès serveurs ». Il se concentre sur les frameworks et kits malveillants ciblant spécifiquement les environnements opérationnels (OT), les systèmes de contrôle industriel (ICS/SCADA) et les objets connectés (IoT).

**Posture** : analyse d'architecte OT et d'investigateur orientée compréhension des capacités adverses, détection des anomalies protocolaires et durcissement des architectures. **Aucun code d'exploitation de PLC, aucun payload de modification de logique, et aucune procédure de déploiement de ces kits n'est fourni.** Ce document est strictement analytique et défensif.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

La frontière entre cybercriminalité et cyberwarfare s'est effacée dans le domaine OT. Si les premières attaques ICS (ex: Stuxnet) étaient des opérations sur mesure, financées par des États et nécessitant des mois de développement, la période 2020-2026 a vu l'émergence de **frameworks modulaires et semi-commoditisés** (ex: PIPEDREAM, variants d'Industroyer, builders de ransomware OT). Ces kits abaissent la barrière à l'entrée pour obtenir un **impact cinétique** (perturbation de processus physiques). La monétisation a également évolué : du financement étatique pur, on passe à des modèles hybrides incluant le "Sabotage-as-a-Service", l'extorsion ciblée et la location de botnets IoT à des fins géopolitiques.

* * *

## 1. Périmètre et taxonomie des kits ICS/IoT

| Catégorie | Cible principale | Objectif de l'attaquant | Niveau de sophistication |
| --- | --- | --- | --- |
| **Botnets IoT Grand Public** | Routeurs, caméras IP, DVR, NAS grand public. | DDoS, minage de cryptomonnaie, point d'entrée IT. | Faible à Moyen (automatisé, basé sur dictionnaires). |
| **Frameworks ICS Modulaires** | Automates (PLC), RTU, IHM (HMI), passerelles OT. | Sabotage, perturbation de processus, espionnage industriel. | Élevé (connaissance profonde des protocoles OT : Modbus, S7comm, DNP3). |
| **Ransomware/Wipers OT** | Postes d'ingénierie (EWS), serveurs SCADA, historiques. | Extorsion financière, déni de service opérationnel, destruction de preuves. | Moyen à Élevé (ciblage spécifique des processus de sauvegarde et de contrôle). |
| **Supply Chain OT** | Logiciels de configuration (ex: Siemens TIA Portal, Rockwell Studio 5000). | Compromission en masse de toutes les cibles utilisant le logiciel compromis. | Très Élevé (nécessite un accès aux éditeurs ou intégrateurs). |

🟡 **Point d'attention** : un kit IoT (comme Mirai) et un kit ICS (comme PIPEDREAM) ne sont pas interchangeables. Le premier cherche le volume et la bande passante ; le second cherche la précision protocolaire et l'impact physique, opérant souvent après une phase de pivot IT-vers-OT.

* * *

## 2. Catalogue technique détaillé des kits majeurs (Passés et Présents)

### 2.1 Stuxnet (L'ancêtre fondateur, ~2010)
- **Contexte géopolitique** : Opération conjointe présumée (États-Unis/Israël) visant à retarder le programme nucléaire iranien (installations de Natanz).
- **Caractéristiques techniques** : Premier malware connu à cibler des PLC spécifiques (Siemens S7-300/400). Utilisait 4 zero-days (LNK, Print Spooler, 2 noyau Windows). Contenait un module de réécriture de la logique du PLC (bloc OB35) pour modifier la vitesse des centrifugeuses tout en envoyant des données normales aux capteurs (attaque "Man-in-the-Middle" au niveau capteur).
- **Vecteur de diffusion** : Clés USB infectées (air-gap bridging), propagation réseau via vulnérabilités Windows.
- **Monétisation** : Financement étatique direct. Aucun but lucratif criminel. ✓✓

### 2.2 Mirai et ses variants (Reaper, Okinawa, Moobot) (2016 → Présent)
- **Contexte géopolitique** : Origine criminelle (Russie), mais largement adopté et amélioré par des acteurs étatiques (Corée du Nord pour le financement, Russie pour des campagnes de DDoS géopolitiques).
- **Caractéristiques techniques** : Scanner d'adresses IP massif, dictionnaire de ~60+ combinaisons login/mot de passe par défaut (admin/admin, root/12345). Architecture C2 en peer-to-peer ou hiérarchique. Pas de persistance complexe (réside en mémoire, survit au redémarrage via cron ou exploitation de failles de boot).
- **Vecteur de diffusion** : Scanning Internet aléatoire, exploitation de vulnérabilités non patchées sur des appareils IoT exposés.
- **Monétisation** : Location de la puissance de feu du botnet (DDoS-for-hire / Booters), minage de cryptomonnaie, ou revente de l'accès à d'autres acteurs. ✓✓

### 2.3 Industroyer / CrashOverride (2016)
- **Contexte géopolitique** : Attaque contre le réseau électrique ukrainien (décembre 2016). Attribué au groupe Sandworm (GRU russe).
- **Caractéristiques techniques** : Premier malware conçu spécifiquement pour communiquer directement avec les équipements du réseau électrique sans avoir besoin d'un logiciel SCADA hôte. Supportait les protocoles IEC 60870-5-101/104, DNP3, IEC 61850 et OPC DA. Possédait un module "Killdisk" pour effacer les disques et un planificateur de tâches pour déclencher les coupures à des heures précises.
- **Vecteur de diffusion** : Compromission IT initiale (spear-phishing), mouvement latéral vers le réseau OT, déploiement via des outils d'administration légitimes.
- **Monétisation** : Financement étatique à des fins de déstabilisation géopolitique. ✓✓

### 2.4 PIPEDREAM / INCONTROLLER (Découvert en 2022, toujours pertinent)
- **Contexte géopolitique** : Attribué à des acteurs étatiques (fortes présomptions vers la Russie, l'Iran ou la Corée du Nord) cherchant à se pré-positionner dans les infrastructures critiques occidentales.
- **Caractéristiques techniques** : Framework hautement modulaire développé par Dragos. Cible multi-vendeurs : Schneider Electric (Modicon), Rockwell Automation (ControlLogix), Siemens (S7), et les protocoles OPC UA, DNP3, Ethernet/IP. Capable de modifier la logique des PLC, de désactiver les protections et d'arrêter les processus.
- **Vecteur de diffusion** : Nécessite un accès initial au réseau (souvent via VPN compromis ou RDP), puis déploiement via les postes d'ingénierie (Engineering Workstations - EWS).
- **Monétisation** : Pré-positionnement stratégique (espionnage et préparation au sabotage), financement étatique. ✓✓

### 2.5 C3 (Clear Energy) / Industroyer2 (2022)
- **Contexte géopolitique** : Utilisé par Sandworm lors de l'attaque contre le réseau électrique ukrainien en avril 2022.
- **Caractéristiques techniques** : Version allégée et plus furtive d'Industroyer. Se concentre exclusivement sur le protocole IEC 60870-5-104. Conçu pour être déployé rapidement et causer des coupures de courant locales, sans les modules de destruction de disque complexes de son prédécesseur.
- **Vecteur de diffusion** : Compromission d'un fournisseur de services informatique (supply chain) desservant la cible, permettant un accès direct au réseau OT.
- **Monétisation** : Guerre hybride, déstabilisation. ✓✓

### 2.6 FrostyGoop et les "OT Ransomware Builders" (2024-2026)
- **Contexte géopolitique** : Criminalité organisée (principalement Europe de l'Est), cherchant à maximiser la pression sur les victimes en ciblant directement la capacité de production.
- **Caractéristiques techniques** : Contrairement aux ransomwares IT classiques, ces kits ciblent les fichiers de projet des automates (ex: fichiers `.acd`, `.ap16`), les logiciels de supervision et les mécanismes de sauvegarde des IHM. Certains incluent des modules pour tuer des processus spécifiques aux applications industrielles avant le chiffrement.
- **Vecteur de diffusion** : Phishing ciblé vers les sous-traitants industriels, exploitation de vulnérabilités dans les passerelles VPN OT mal configurées.
- **Monétisation** : Extorsion financière (RaaS), avec des demandes adaptées à la criticité du processus arrêté (ex: usine pharmaceutique, traitement des eaux). 🔪

* * *

## 3. Anatomie d'une chaîne d'attaque ICS/IoT moderne

La chaîne de杀伤 (kill chain) dans un environnement OT diffère radicalement de l'IT en raison de la nécessité de franchir la frontière IT/OT.

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Reconnaissance & Accès Initial (IT)                         │
│     Phishing, vulnérabilité VPN, ou compromission d'un           │
│     fournisseur/mainteneur disposant d'un accès à distance.      │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Pivot et Reconnaissance OT                                  │
│     Découverte des postes d'ingénierie (EWS), des serveurs SCADA │
│     et des adresses IP des PLC. Utilisation d'outils légitimes   │
│     (nmap, bloodhound) ou de scanners OT passifs.                │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Compromission du Poste d'Ingénierie (EWS)                   │
│     L'EWS est la "clé du royaume". L'attaquant y installe des    │
│     outils de développement malveillants ou modifie les projets. │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Interaction avec le Contrôleur (PLC/RTU)                    │
│     Utilisation du kit (ex: PIPEDREAM) pour envoyer des          │
│     commandes d'écriture (ex: Modbus Function Code 05/06/15/16)  │
│     ou modifier le bloc de logique (Ladder Logic).               │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. Impact Cinétique ou Extorsion                               │
│     Arrêt du processus, modification des seuils de sécurité,     │
│     ou chiffrement des fichiers de projet pour paralyser la prod.│
└─────────────────────────────────────────────────────────────────┘
```

* * *

## 4. Vecteurs de diffusion et modèles de monétisation

### 4.1 Diffusion
- **Scanning Internet (Shodan/Censys)** : Pour les appareils IoT/SCADA exposés directement sur Internet (une erreur d'architecture critique mais encore courante).
- **Supply Chain (La voie royale)** : Compromission des éditeurs de logiciels industriels ou des intégrateurs/sociétés de maintenance. Un update signé légitimement devient un vecteur d'infection.
- **Accès à distance des fournisseurs** : Les connexions VPN ou les outils de support à distance (TeamViewer, AnyDesk) non surveillés sur les réseaux OT sont la porte d'entrée n°1 en 2026.

### 4.2 Monétisation
- **Financement étatique** : Budgets alloués par les services de renseignement. La "monétisation" est l'avantage stratégique ou géopolitique.
- **RaaS (Ransomware-as-a-Service) OT** : Émergent. Les développeurs de kits prennent 20-30 % de la rançon. La menace n'est plus seulement de chiffrer les données, mais de rendre la ligne de production inopérante (coût de l'arrêt de production > rançon).
- **Location de Botnets** : Les réseaux d'appareils IoT compromis sont loués à l'heure pour des attaques DDoS, servant parfois de diversion pour des attaques plus ciblées ailleurs.

* * *

## 5. Ingénierie de détection (SOC / OT Security)

La détection en milieu OT est contrainte : on ne peut pas installer d'agent EDR sur un automate de 1998, et le scanning actif peut faire planter des équipements sensibles. La détection doit être **passive et comportementale**.

### 5.1 Télémétrie à collecter

| Source | Signaux / Artefacts clés |
| --- | --- |
| **Réseau OT (SPAN/TAP)** | Trafic modbus/DNP3/S7comm inhabituel (ex: commandes d'écriture `Write Multiple Registers` en dehors des heures de maintenance). Communications IT vers OT sur des ports non autorisés. |
| **Postes d'Ingénierie (EWS)** | Exécution de logiciels de programmation PLC non approuvés, connexions USB non autorisées, modifications de fichiers de projet en dehors des fenêtres de changement (Change Management). |
| **Journaux des équipements** | Journaux d'événements des automates (si disponibles) indiquant des changements de mode (RUN to STOP), des modifications de logique ou des redémarrages inattendus. |
| **Périmètre IT/OT** | Connexions RDP/SSH depuis le réseau IT vers le réseau OT, surtout si elles proviennent de comptes de fournisseurs ou de comptes génériques. |

### 5.2 Logique de détection (Règles comportementales)

1. **Anomalie de commande PLC** : Alerte si un poste qui n'est pas référencé comme EWS légitime tente d'envoyer des commandes d'écriture (Function Codes > 4) à un automate critique.
2. **Mouvement latéral IT/OT** : Détection d'une connexion réseau établie depuis un sous-réseau de bureaux (VLAN IT) vers un sous-réseau de production (VLAN OT) sur des ports de gestion (3389, 22, 502, 102).
3. **Modification de projet hors maintenance** : Corrélation entre une modification de fichier (ex: `.ap16`, `.acd`) sur un EWS et l'absence d'un ticket de changement valide dans le système ITSM.
4. **Scanner IoT/OT** : Détection de balayages de ports internes provenant d'un hôte qui n'est pas un outil de gestion de vulnérabilité approuvé et planifié.

🟡 **Principe** : En OT, le contexte est roi. Une commande d'arrêt d'urgence n'est pas malveillante si elle est émise par l'opérateur via l'IHM légitime. Elle le devient si elle est émise par une adresse IP inconnue via une connexion directe au PLC.

* * *

## 6. Défense : architecture et maturité

### 6.1 Principes d'architecture

- **Modèle de Purdue et Segmentation** : Application stricte du modèle de Purdue. Séparation physique ou logique (pare-feu nouvelle génération avec inspection profonde des paquets OT) entre les niveaux Entreprise (4-3) et Supervision/Contrôle (2-1-0).
- **Passerelles unidirectionnelles (Data Diodes)** : Pour les flux de données critiques allant de l'OT vers l'IT (ex: télémétrie), l'utilisation de diodes de données garantit qu'aucun trafic de commande ne peut remonter de l'IT vers l'OT.
- **Gestion des accès à distance** : Interdiction des accès directs. Tout accès fournisseur doit passer par une solution de PAM (Privileged Access Management) avec enregistrement de session, MFA fort et validation à la demande (Just-in-Time access).
- **Inventaire passif continu** : Utilisation de sondes passives pour cartographier en temps réel tous les actifs OT, leurs adresses MAC, leurs adresses IP et les protocoles qu'ils utilisent. On ne peut pas protéger ce qu'on ne connaît pas.

### 6.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Inventaire manuel ou semi-automatisé des actifs OT.
- Changement des mots de passe par défaut sur tous les appareils IoT et ICS.
- Interdiction de la connexion directe d'appareils personnels ou de clés USB non scannées sur le réseau OT.

**Niveau 2 : Contrôle structuré**
- Segmentation réseau effective entre IT et OT (pare-feu configurés avec des règles spécifiques aux protocoles industriels).
- Déploiement de solutions de détection d'intrusion OT passives (IDS OT).
- Procédure stricte de gestion des accès à distance pour les mainteneurs et fournisseurs.

**Niveau 3 : Capacité proactive et résiliente**
- Supervision continue (SOC OT dédié ou intégré) avec corrélation des événements IT et OT.
- Capacité de "repli sécurisé" (Safe State) : conception des processus physiques pour qu'ils retournent à un état sûr en cas de perte de contrôle ou de détection d'anomalie majeure.
- Exercices réguliers de simulation de crise cyber-physique (tabletop exercises impliquant à la fois les équipes IT, OT et la direction de l'usine).

### 6.3 Test express en huit questions

1. Avez-vous une cartographie à jour et validée de tous les actifs de votre réseau OT, y compris les appareils IoT et les anciennes versions de PLC ?
2. Le trafic entre votre réseau IT et votre réseau OT est-il filtré par un pare-feu appliquant des règles spécifiques aux protocoles industriels (DPI OT) ?
3. Les accès à distance des fournisseurs sont-ils systématiquement authentifiés par MFA, enregistrés et limités dans le temps via une solution PAM ?
4. Avez-vous désactivé ou protégé tous les ports et services inutilisés sur vos équipements SCADA et IoT (ex: Telnet, HTTP non chiffré) ?
5. Votre équipe de sécurité est-elle capable de détecter une commande d'écriture anormale envoyée directement à un automate critique ?
6. Les postes d'ingénierie (EWS) sont-ils durcis (pas d'accès Internet, contrôle des ports USB, applications en liste blanche) ?
7. Disposez-vous de sauvegardes hors ligne et vérifiées des programmes des automates (PLC) et des configurations des IHM ?
8. Les équipes IT et OT ont-elles un plan de réponse à incident conjoint et testé, incluant les procédures de déconnexion d'urgence (air-gap manuel) ?

* * *

## 7. Annexes opérationnelles

### 7.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Air-gap** | Séparation physique totale entre un réseau sécurisé (OT) et un réseau non sécurisé (IT/Internet). Souvent théorique, car des ponts temporaires (clés USB, PC de maintenance) le brisent fréquemment. |
| **Data Diode (Passerelle unidirectionnelle)** | Dispositif matériel garantissant que les données ne peuvent circuler que dans un seul sens (généralement de l'OT vers l'IT), offrant une sécurité physique contre les intrusions inverses. |
| **EWS (Engineering Workstation)** | Poste de travail utilisé par les ingénieurs pour programmer, configurer et maintenir les automates (PLC) et les systèmes de contrôle. Cible privilégiée des attaquants. |
| **Impact cinétique** | Conséquence d'une cyberattaque qui se manifeste dans le monde physique (ex: arrêt d'une turbine, débordement d'un réservoir, coupure de courant), par opposition à un impact purement numérique (vol de données). |
| **Modèle de Purdue** | Modèle d'architecture de référence pour la segmentation des réseaux de contrôle industriel, allant du niveau 0 (Processus physique) au niveau 5 (Entreprise). |
| **PLC (Programmable Logic Controller)** | Automate programmable industriel. Ordinateur durci utilisé pour le contrôle de processus de fabrication ou d'infrastructures. |

### 7.2 Points à vérifier avant diffusion externe

01. **Spécificité des environnements** : Les règles de détection et les actions de réponse en milieu OT doivent toujours être validées par les ingénieurs de production. Une action de confinement IT (ex: isoler une machine) peut avoir des conséquences de sécurité physique en OT.
02. **Marquage TLP** : Ce document est TLP:CLEAR. Les signatures spécifiques (YARA, Snort) ou les IoC détaillés liés à des campagnes en cours doivent être partagés via des canaux TLP:AMBER ou TLP:RED, et de préférence via des plateformes de partage sectorielles (ISAC).
03. **Évolution rapide** : Les kits ICS modulaires (comme PIPEDREAM) reçoivent des mises à jour. La veille sur les publications des centres de recherche spécialisés (Dragos, Claroty, Nozomi) est indispensable.

---

*Ce dossier est une carte de référence technique et géopolitique : datée, structurée et explicite sur les contraintes uniques de l'environnement OT. L'objectif est de fournir aux équipes de sécurité (CISO, RSSI, Ingénieurs OT) une compréhension claire des menaces pesant sur les processus physiques pour mieux les protéger.*
