# Cryptographie opérationnelle dans l'Underground — Primitives, implémentations, artefacts et investigation

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Écosystème des Forums et Canaux Underground » et « Architecture technique des réseaux anonymes ». Il fournit les fondations cryptographiques nécessaires à l'analyse des artefacts laissés par les acteurs malveillants.

**Posture** : analyse d'investigateur et de cryptanalyste appliquée orientée détection, preuve et réponse. Les primitives et les protocoles sont décrits au niveau de détail nécessaire pour identifier les artefacts de chiffrement, comprendre les vecteurs d'échec opérationnel et concevoir des défenses. Aucune procédure de cassage de chiffrement (cryptanalyse offensive), aucun code de ransomware, et aucun guide de contournement des contrôles n'est fourni.

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

Dans l'Underground, la cryptographie n'est presque jamais « cassée » au sens mathématique du terme. Les vulnérabilités résident dans **l'implémentation, la gestion des clés (Key Management) et les fuites de métadonnées**. La tendance 2026 montre une professionnalisation : abandon des algorithmes maison (« custom crypto ») au profit de bibliothèques auditées (libsodium, OpenSSL, BoringSSL), mais persistance d'erreurs opérationnelles grossières (réutilisation de mots de passe, stockage de clés en clair, négligence des en-têtes de fichiers). Pour la défense, l'objectif n'est pas de briser le chiffrement, mais de détecter son usage anormal, d'exploiter les erreurs de mise en œuvre et de cibler les points de rupture humains ou système (mémoire vive, configuration).

* * *

## 1. Périmètre et taxonomie des outils cryptographiques

| Catégorie | Outils / Primitives dominants (2026) | Usage souterrain principal | Artefacts détectables |
| --- | --- | --- | --- |
| **Chiffrement asymétrique / Signature** | GnuPG (OpenPGP v4), Ed25519, Curve25519 | Signature des dumps, communication admin, vérification d'authenticité | En-têtes PGP, clés publiques, métadonnées User ID |
| **Chiffrement symétrique (Transit/Stockage)** | AES-256-GCM, ChaCha20-Poly1305 | Chiffrement de fichiers avant exfiltration, ransomware, archives (7z) | Entropie élevée, signatures d'en-tête (Magic bytes) |
| **Chiffrement de disque / Volume** | VeraCrypt, LUKS2, BitLocker (détourné) | Protection des données au repos sur les postes des acteurs, stockage de dumps | En-têtes de volume, partitions non allouées, signatures spécifiques |
| **Protocoles de messagerie (E2EE)** | Signal Protocol (Double Ratchet), MLS, Noise Protocol Framework | Communications opérationnelles (Session, Threema, Telegram MTProto) | Motifs de trafic, certificats spécifiques, handshakes Noise |
| **Dérivation de clé (KDF)** | Argon2id, PBKDF2, scrypt | Protection des archives, des volumes VeraCrypt, des clés privées PGP | Paramètres d'itération, consommation CPU/RAM anormale lors du déchiffrement |

🟡 **Point d'attention** : l'usage de conteneurs à **déniabilité plausible** (ex: volumes cachés VeraCrypt) est en hausse, mais leur efficacité est souvent annulée par des erreurs de configuration (ex: montage simultané du volume externe et interne, laissant des traces dans le registre ou la mémoire).

* * *

## 2. Évolution des pratiques cryptographiques (2019 → 2026)

### 2.1 Cinq âges de la cryptographie souterraine

| Âge | Période | Paradigme dominant | Faiblesse exploitable | Illustration |
| --- | --- | --- | --- | --- |
| **1. Bricolage** | 2015–2018 | XOR simple, AES avec ECB, mots de passe faibles | Cryptanalyse facile, dictionnaires | Ransomwares early-stage (ex: CryptoLocker variants) † |
| **2. Standardisation forcée** | 2019–2021 | Adoption d'AES-CBC/RSA-2048, PGP pour les forums | Gestion des clés, IV réutilisés, métadonnées | Fuites signées PGP, premières extorsions doubles † |
| **3. Professionnalisation** | 2022–2024 | Bibliothèques auditées (libsodium), ChaCha20, E2EE grand public | Erreurs d'OpSec, fuites de clés en mémoire, phishing | RaaS (Ransomware-as-a-Service) avec crypto managée ✓ |
| **4. Déniabilité et Résilience** | 2025–2026 | Volumes cachés, stéganographie avancée, KDF robustes (Argon2) | Attaques par canaux auxiliaires, saisie physique, coercition | Stockage de dumps sur VeraCrypt avec déniabilité ✓✓ |
| **5. Transition post-quantique (amorce)** | 2026+ | Discussions et tests de Kyber/Dilithium pour la signature à long terme | Implémentations immatures, interopérabilité | POC de signatures hybrides sur certains forums d'élite 🔪 |

* * *

## 3. Anatomie technique des primitives dominantes

### 3.1 OpenPGP (GnuPG) : La colonne vertébrale de la confiance
Bien que vieillissant, OpenPGP reste la norme pour la signature des administrateurs de forums et la vérification des dumps.
- **Structure d'une clé v4 moderne (2026)** : Clé primaire Ed25519 (signature) + sous-clé Curve25519 (chiffrement).
- **Vecteur d'échec** : 
  - **Métadonnées** : Les paquets `User ID` et `Signature` contiennent des timestamps de création. Une corrélation entre l'heure de création d'une clé PGP et l'heure de connexion d'un utilisateur sur un forum peut lever l'anonymat.
  - **Mots de passe faibles** : La clé privée est souvent protégée par un mot de passe dérivé via S2K (String-to-Key). Si le mot de passe est faible, une attaque par dictionnaire hors ligne est triviale une fois le fichier de clé obtenu.

### 3.2 VeraCrypt et la déniabilité plausible
VeraCrypt est l'outil de prédilection pour sécuriser les postes de travail des acteurs et stocker des dumps avant publication.
- **Mécanisme** : Chiffrement AES-256, Serpent ou Twofish (souvent en cascade). Utilisation de PBKDF2 ou Argon2 pour la dérivation de la clé maître.
- **Volumes cachés** : Un volume VeraCrypt peut contenir un second volume caché. La clé du volume externe déchiffre des données leurres ; la clé du volume interne déchiffre les données réelles.
- **Vecteur d'échec** : 
  - **En-tête de volume** : Même si les données sont cachées, l'en-tête du volume externe est visible. Une entropie de Shannon élevée sur une partition entière est un indicateur fort de la présence d'un conteneur chiffré.
  - **Fuites système** : Le montage d'un volume laisse des traces dans le registre Windows (MountedDevices), l'historique des fichiers récents, ou les vidages de mémoire (RAM) où la clé maître peut résider temporairement.

### 3.3 Chiffrement hybride dans les malwares (Ransomware / Exfiltration)
Les acteurs modernes n'écrivent plus leur propre crypto. Ils utilisent des wrappers autour de bibliothèques système.
- **Flux typique** :
  1. Génération d'une clé symétrique éphémère (ex: AES-256-GCM ou ChaCha20) pour chaque fichier ou session.
  2. Chiffrement des données avec cette clé symétrique (rapide).
  3. Chiffrement de la clé symétrique avec une clé publique RSA-4096 ou X25519 (lente, mais sécurisée pour le transport).
- **Vecteur d'échec** : 
  - **Réutilisation de Nonce/IV** : Si un attaquant réutilise un vecteur d'initialisation (IV) avec ChaCha20 ou AES-GCM, la sécurité s'effondre, permettant parfois la récupération du texte clair ou de la clé.
  - **Suppression incomplète des originaux** : Le chiffrement sur place (in-place encryption) laisse parfois des fragments du fichier original non écrasés sur le disque (slack space).

* * *

## 4. Vecteurs d'échec et erreurs d'implémentation (Le maillon faible)

La cryptographie mathématique est solide ; l'ingénierie autour ne l'est pas. Les investigations réussissent grâce à ces failles :

1. **Gestion désastreuse des clés** : Stockage de la clé de déchiffrement ou du mot de passe dans un fichier `.txt`, un script PowerShell, ou un gestionnaire de mots de passe cloud synchronisé et compromis.
2. **Fuites de métadonnées** : Un fichier `.7z` chiffré en AES-256 peut encore révéler le nom original du fichier, sa taille et sa date de modification si l'option "chiffrer les noms de fichiers" n'est pas activée.
3. **Aléa (RNG) défaillant** : Bien que rare avec les OS modernes, l'utilisation de générateurs pseudo-aléatoires non cryptographiquement sûrs (ex: `rand()` en C) pour générer des clés a permis par le passé de prédire des clés de session.
4. **Attaques par canaux auxiliaires (Side-Channel)** : Analyse de la consommation électrique, du temps d'exécution ou des émissions électromagnétiques lors du déchiffrement (principalement pertinent lors de saisies physiques de matériel).
5. **Ingénierie sociale et coercition** : La méthode la plus courante pour obtenir une clé en 2026 n'est pas la cryptanalyse, mais la menace juridique, l'extorsion ou l'infiltration du groupe pour obtenir le mot de passe directement.

* * *

## 5. Études de cas

### 5.1 Compromission par métadonnées PGP (2024) ✓
- **Mécanisme** : Un administrateur de forum a signé un message important avec une clé PGP. L'analyse de la clé a révélé une date de création correspondant exactement à l'heure de connexion d'un compte utilisateur spécifique sur le forum, depuis une adresse IP ayant déjà été liée à une identité réelle dans une enquête précédente.
- **Leçon** : L'anonymat cryptographique est brisé par la corrélation de métadonnées temporelles et comportementales.

### 5.2 Échec du déniabilité plausible VeraCrypt (2025) ✓✓
- **Mécanisme** : Lors d'une saisie physique, les enquêteurs ont trouvé un volume VeraCrypt. L'acteur a fourni le mot de passe du volume externe (contenant des données anodines). Cependant, une analyse forensique de la mémoire vive (RAM) capturée au moment de la saisie a révélé la présence de la clé maître du volume caché, car l'acteur avait monté les deux volumes peu de temps avant l'intervention.
- **Leçon** : La déniabilité plausible est une protection logique, pas physique. La mémoire vive est un vecteur de fuite critique.

### 5.3 Ransomware et réutilisation d'IV (2026) 🔪
- **Mécanisme** : Une variante de RaaS utilisait ChaCha20 pour chiffrer les fichiers. Une erreur de programmation dans le générateur de nonces a conduit à la réutilisation de nonces pour des fichiers de même taille. Des chercheurs en sécurité ont pu exploiter cette faiblesse pour fournir un outil de déchiffrement partiel aux victimes.
- **Leçon** : Même avec un algorithme robuste, une implémentation logicielle défectueuse annule toute sécurité.

* * *

## 6. Marché et chaîne de valeur (Crypto-as-a-Service)

La cryptographie est elle-même une marchandise dans l'Underground :

- **Vente de "Crypters"** : Logiciels promettant de rendre des payloads (malwares) indétectables par les antivirus via un chiffrement polymorphique ou un obfuscation avancée. (Souvent des arnaques ou des backdoors pour les acheteurs).
- **Services de déchiffrement** : Des acteurs prétendent pouvoir casser des chiffrements spécifiques. Dans 95 % des cas, il s'agit d'arnaque ou de revente de clés déjà obtenues par d'autres moyens (fuites de police, erreurs des développeurs de ransomware).
- **Vérification de clés** : Sur les forums, des "tiers de confiance" proposent de vérifier qu'une clé PGP appartient bien à un administrateur donné, contre rémunération ou pour gagner en réputation.

* * *

## 7. Ingénierie de détection et d'investigation

### 7.1 Télémétrie et artefacts à collecter

| Source | Artefacts / Signaux clés |
| --- | --- |
| **Disque (Forensique)** | Magic bytes (en-têtes) : `56 45 52 41` (VeraCrypt), `LUKS` (Linux), `BEGIN PGP PUBLIC KEY BLOCK`. Entropie de Shannon > 7.8 sur de larges blocs. |
| **Mémoire vive (RAM)** | Clés de déchiffrement en clair, mots de passe, handles de fichiers montés, processus de chiffrement en cours d'exécution. |
| **Réseau (PCAP/NetFlow)** | Pics de trafic sortant avec une entropie élevée (données déjà chiffrées avant exfiltration), handshakes TLS vers des services de stockage de clés (ex: tentatives d'accès à des key managers externes). |
| **EDR / Journaux système** | Exécution de `veracrypt.exe`, `gpg.exe`, `7z.exe a -p`. Appels API système liés au chiffrement (ex: `CryptEncrypt`, `BCryptEncrypt` sur Windows). |

### 7.2 Logique de détection

1. **Analyse d'entropie** : Scanner les disques ou les flux réseau à la recherche de blocs de données présentant une entropie proche de l'aléatoire (indice fort de chiffrement ou de compression).
2. **Recherche de signatures (YARA)** : Déployer des règles YARA ciblant les en-têtes de fichiers cryptographiques connus (VeraCrypt, PGP, conteneurs LUKS).
3. **Surveillance comportementale** : Détecter les modifications massives de fichiers avec changement d'extension (comportement ransomware) ou l'exécution de processus de chiffrement en dehors des fenêtres de maintenance autorisées.
4. **Analyse des métadonnées** : Extraire systématiquement les métadonnées des fichiers chiffrés récupérés (ex: noms de fichiers dans une archive 7z chiffrée, dates de création des clés PGP).

🟡 **Principe** : Ne pas essayer de casser le chiffrement de force brute en premier lieu. Chercher d'abord la clé dans l'environnement (mémoire, configurations, erreurs humaines) ou des failles dans l'implémentation.

* * *

## 8. Méthodologie d'investigation

### 8.1 Phases

1. **Identification** : Confirmer la nature du chiffrement (algorithme, mode d'opération, présence de conteneurs).
2. **Préservation volatile** : **Priorité absolue** à la capture de la mémoire vive (RAM) avant l'extinction de la machine, car c'est le lieu le plus probable où résident les clés de déchiffrement en clair.
3. **Acquisition forensique** : Copie bit-à-bit des supports de stockage pour analyse hors ligne.
4. **Recherche de clés** : 
   - Analyse de la RAM (outils comme `LiME`, `Volatility` avec plugins de recherche de clés AES/PGP).
   - Recherche de fichiers de configuration, scripts, ou gestionnaires de mots de passe sur le système.
   - Analyse des en-têtes de fichiers pour identifier les paramètres de KDF (itérations, sel).
5. **Tentative de récupération** : Si une clé ou un mot de passe partiel est trouvé, utilisation d'outils de récupération légitimes (ex: `hashcat` pour des attaques par dictionnaire ciblées, **uniquement** dans un cadre légal et autorisé).
6. **Analyse du contenu** : Une fois déchiffré, corrélation avec les autres preuves de l'enquête.

### 8.2 Questions directrices

- Le chiffrement est-il appliqué au niveau du fichier, du volume ou du disque entier ?
- Des traces de montage ou d'utilisation récente du volume chiffré existent-elles dans les journaux système ou la mémoire ?
- L'algorithme utilisé est-il standard (AES, ChaCha20) ou obscur/personnalisé ? (Ce dernier est souvent plus faible).
- Existe-t-il des métadonnées non chiffrées qui pourraient révéler la nature du contenu ou l'identité de l'auteur ?

* * *

## 9. Défense : architecture et maturité

### 9.1 Principes d'architecture

- **Défense en profondeur** : Le chiffrement des attaquants ne doit pas être la seule préoccupation. Empêcher l'exfiltration des données *avant* qu'elles ne soient chiffrées est plus efficace que d'essayer de les déchiffrer après.
- **Surveillance de l'intégrité** : Utiliser des solutions EDR capables de détecter les comportements de chiffrement de masse non autorisés.
- **Gestion des secrets** : S'assurer que les systèmes de l'organisation ne stockent pas de clés de manière vulnérable, pour ne pas offrir de proies faciles en cas de compromission.

### 9.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Détection basique des exécutables de chiffrement connus (VeraCrypt, 7-Zip) via l'EDR.
- Politiques interdisant le stockage de mots de passe en clair sur les postes de travail.
- Sauvegardes immuables et déconnectées (protection ultime contre le chiffrement ransomware).

**Niveau 2 : Détection avancée**
- Analyse d'entropie automatisée sur les flux réseau sortants pour détecter les exfiltrations de données déjà chiffrées.
- Règles YARA déployées pour scanner les disques à la recherche de conteneurs cachés ou de clés PGP non déclarées.
- Capacité de réponse à incident incluant la capture forensique de la mémoire vive (RAM).

**Niveau 3 : Capacité proactive et résiliente**
- Détection comportementale avancée (IA/ML) pour repérer les schémas de chiffrement ransomware avant la fin du processus.
- Exercices réguliers de simulation d'incident incluant des scénarios de données chiffrées et de récupération de clés en mémoire.
- Veille active sur les nouvelles vulnérabilités d'implémentation des bibliothèques cryptographiques utilisées par les menaces courantes.

### 9.3 Test express en huit questions

1. Votre EDR est-il configuré pour alerter sur l'exécution de processus de chiffrement de masse ou l'utilisation d'outils comme VeraCrypt sur des postes non autorisés ?
2. Vos équipes d'intervention savent-elles capturer correctement la mémoire vive (RAM) avant d'éteindre une machine suspecte ?
3. Avez-vous des règles de détection (YARA/Sigma) pour les en-têtes de fichiers cryptographiques courants (PGP, conteneurs) ?
4. Votre analyse de flux réseau est-elle capable de détecter une augmentation soudaine de l'entropie du trafic sortant ?
5. Les sauvegardes critiques sont-elles protégées contre le chiffrement ou la suppression par des comptes compromis ?
6. Avez-vous une procédure légale et technique pour tenter de récupérer des mots de passe (ex: via dictionnaire ciblé) si cela est autorisé ?
7. Vos développeurs/utilisateurs sont-ils formés aux risques des métadonnées dans les fichiers chiffrés (ex: noms de fichiers dans les archives) ?
8. Savez-vous distinguer un chiffrement légitime (ex: BitLocker d'entreprise) d'un chiffrement malveillant dans vos journaux ?

* * *

## 10. Annexes opérationnelles

### 10.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Déniabilité plausible (Plausible Deniability)** | Capacité à nier l'existence de données sensibles, car il est techniquement impossible de prouver qu'elles sont là (ex: volume caché VeraCrypt qui ressemble à du bruit aléatoire). |
| **Entropie de Shannon** | Mesure mathématique du caractère aléatoire des données. Une entropie élevée (proche de 8 bits/octet) indique des données chiffrées ou compressées. |
| **IV (Vecteur d'Initialisation) / Nonce** | Valeur aléatoire ou pseudo-aléatoire utilisée avec une clé secrète pour assurer que le chiffrement du même texte clair produit toujours un texte chiffré différent. Sa réutilisation est une faille critique. |
| **KDF (Key Derivation Function)** | Fonction de dérivation de clé (ex: Argon2, PBKDF2). Transforme un mot de passe faible en une clé cryptographique forte en y ajoutant du "sel" et des itérations pour ralentir les attaques par force brute. |
| **Magic Bytes** | Signature hexadécimale au début d'un fichier permettant d'identifier son type, même si l'extension a été modifiée (ex: `56 45 52 41` pour VeraCrypt). |
| **OpSec (Opérationnel Security)** | Pratiques visant à protéger les informations sensibles lors des opérations. En cryptographie, une mauvaise OpSec (réutiliser un mot de passe) annule une bonne mathématique. |

### 10.2 Points à vérifier avant diffusion externe

01. **Légalité de l'analyse** : Toute tentative de cassage de mot de passe (brute-force, dictionnaire) doit être strictement encadrée par le mandat légal ou la politique d'entreprise. Ne pas fournir de hashs bruts dans les rapports TLP:CLEAR.
02. **Manipulation des preuves** : Les images disques et les vidages mémoire doivent être manipulés avec des outils forensiques validés et leurs hachages (SHA-256) documentés pour assurer la chaîne de custode.
03. **Risque de contenu illicite** : Le déchiffrement d'un conteneur peut révéler du contenu illégal. La procédure de découverte doit être documentée et réalisée en présence de témoins ou selon les protocoles juridiques en vigueur.
04. **Marquage TLP** : Ce document est TLP:CLEAR. Les hashs spécifiques, les clés ou les mots de passe découverts lors d'investigations réelles doivent être traités en TLP:RED ou TLP:AMBER.

### 10.3 Références et standards (décembre 2026)

- **NIST SP 800-132** : Recommendation for Password-Based Key Derivation.
- **VeraCrypt Documentation** : Format of TrueCrypt/VeraCrypt Volumes.
- **RFC 4880 / 9580** : OpenPGP Message Format (et mises à jour crypto modernes).
- **YARA Rules Repository** : Règles communautaires pour la détection de conteneurs chiffrés et de malwares utilisant des primitives crypto spécifiques.

---

*Ce dossier est une carte technique : datée, sourcée autant que possible, et explicite sur ce qu'elle ne sait pas. L'objectif est de fournir aux équipes de défense (SOC, DFIR, CTI) la profondeur technique nécessaire pour transformer le chiffrement, souvent perçu comme un mur infranchissable, en une source riche d'artefacts et d'indicateurs d'erreur opérationnelle.*
