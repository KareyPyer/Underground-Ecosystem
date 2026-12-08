# Menaces persistantes dans le navigateur : Extensions et Modules malveillants — Architectures, vecteurs et détection en 2026

**Dossier technique défensif · Édition du 8 décembre 2026 · TLP:CLEAR**

**Cohérence du dépôt** : ce document complète les dossiers « Industrialisation de la menace » et « Cryptographie opérationnelle ». Il se concentre sur la persistance et l'exécution de code malveillant au sein du contexte d'exécution du navigateur (Browser Context).

**Posture** : analyse d'architecte et d'investigateur orientée compréhension des mécanismes d'injection, détection des anomalies comportementales et durcissement des politiques de navigation. **Aucun code source d'extension malveillante, aucun guide de contournement des revues des magasins d'applications (Web Store), et aucune procédure d'exploitation n'est fourni.**

**Légende** : 🔵 observation rapportée · 🟡 lecture / extrapolation · 🔪 hypothèse prospective · ✓ vérifié décembre 2026 sur au moins une source · ✓✓ recoupé sur deux sources indépendantes · † connaissance antérieure non revérifiée ce jour.

* * *

## 0. Thèse

**Oui, les extensions malveillantes sont toujours massivement utilisées en 2026, mais leur nature a radicalement changé.** Elles ne sont plus les simples "toolbars" ou adwares bruyants des années 2010. Elles sont devenues des vecteurs de persistance furtifs, opérant dans un contexte de haute confiance ("Living off the Browser"). En exploitant les API modernes (Web3, WebRTC, Service Workers) et en contournant les restrictions de sécurité (comme Manifest V3), elles permettent l'exfiltration de sessions (cookies, JWT), le drainer de portefeuilles cryptographiques et l'injection de code dans des applications web sensibles (SaaS, banques), tout en restant souvent invisibles pour les EDR traditionnels qui surveillent mal l'intérieur du processus `chrome.exe` ou `msedge.exe`.

* * *

## 1. Périmètre et taxonomie des menaces par extension

| Type de menace | Mécanisme principal | Cible privilégiée | Impact |
| --- | --- | --- | --- |
| **Web3 Drainer / Stealer** | Injection de scripts dans le DOM pour intercepter les signatures de transactions ou voler les phrases de récupération (seed phrases). | Portefeuilles logiciels (MetaMask, Phantom), plateformes DeFi. | Vol direct de cryptomonnaies et de NFT. |
| **Session Hijacker** | Accès à l'API `chrome.cookies` ou `document.cookie` pour exfiltrer les jetons de session (OAuth, SAML, JWT). | Portails SaaS d'entreprise (M365, Salesforce, GitHub), banques en ligne. | Prise de contrôle de compte sans besoin de mot de passe ou de MFA. |
| **Proxy / Evasion Module** | Utilisation de l'API `chrome.proxy` ou `declarativeNetRequest` pour rediriger le trafic web de la victime vers un serveur C2 (pour interception SSL ou contournement de DLP). | Entreprises avec filtrage web strict. | Exfiltration de données, contourment des politiques de sécurité. |
| **Supply Chain Compromise** | Mise à jour malveillante poussée sur une extension légitime et populaire (rachetée par des acteurs malveillants ou compte développeur compromis). | Base installée large (des milliers à millions d'utilisateurs). | Campagne de masse, injection de loaders ou de publicités malveillantes. |
| **Browser-in-the-Browser (BitB) Facilitator** | Injection d'iframes ou de faux formulaires de connexion superposés au site légitime pour capturer les identifiants et codes 2FA. | Services de messagerie, portails d'authentification unique (SSO). | Vol de credentials avec contournement visuel du MFA. |

🟡 **Point d'attention** : La transition vers **Manifest V3** (imposée par Chrome et Edge) a théoriquement renforcé la sécurité en supprimant les pages d'arrière-plan persistantes (`background pages`) au profit de *Service Workers* éphémères. Cependant, les acteurs malveillants ont adapté leurs techniques, utilisant désormais des *Offscreen Documents* ou abusant de l'API `declarativeNetRequest` pour maintenir une présence furtive.

* * *

## 2. Évolution historique (2010 → 2026)

| Période | Paradigme dominant | Vecteur technique | Exemple / Tendance |
| --- | --- | --- | --- |
| **2010–2015** | Adware & Toolbars | Injecteurs de publicité, hijacking de page d'accueil, barres d'outils imposées. | Conduit, Babylon Toolbar † |
| **2016–2020** | Infostealers & Espionnage | `background.js` persistant, accès large aux onglets (`<all_urls>`), keylogging via content scripts. | Great Suspender (avant son rachat/sanction), extensions de capture d'écran malveillantes ✓ |
| **2021–2023** | Transition Manifest V3 & Web3 | Abandon des background pages, montée en puissance des attaques ciblant les extensions de portefeuilles crypto (drainers). | Atomic Wallet compromises, fake "Airdrop" helpers ✓✓ |
| **2024–2026** | "Living off the Browser" & Supply Chain | Extensions légitimes compromises, utilisation d'API `offscreen` pour le scraping DOM, injection de code dans des processus SaaS spécifiques. | Campagnes de SEO poisoning ciblant les outils de productivité IA 🔪 |

* * *

## 3. Anatomie technique d'une extension malveillante moderne (Manifest V3)

Pour comprendre la détection, il faut comprendre comment l'extension opère sous les contraintes de sécurité actuelles.

### 3.1 Le fichier `manifest.json` (Le contrat de privilèges)
C'est le cœur de l'extension. Un manifeste malveillant cherchera à obtenir des privilèges minimaux pour passer les revues automatisées, mais suffisants pour nuire :
```json
{
  "manifest_version": 3,
  "name": "PDF Optimizer Pro",
  "version": "1.0.4",
  "permissions": ["activeTab", "scripting", "storage", "offscreen"],
  "host_permissions": ["https://*.sharepoint.com/*", "https://*.metamask.io/*"],
  "background": {
    "service_worker": "background.js",
    "type": "module"
  },
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"],
    "run_at": "document_start"
  }]
}
```
🟡 **Analyse** : L'utilisation de `run_at: "document_start"` permet d'exécuter le script avant même que la page légitime ne se charge, idéal pour intercepter des variables JavaScript ou des formulaires de connexion.

### 3.2 Le Content Script (`content.js`)
Il s'exécute dans le contexte de la page web (DOM), mais dans un environnement isolé ("isolated world"). Il ne peut pas accéder directement aux variables JavaScript de la page.
- **Contournement (Injection)** : Pour voler des données Web3 ou des jetons stockés dans `window.localStorage`, le content script injecte dynamiquement une balise `<script>` dans le DOM. Ce script injecté s'exécute alors dans le contexte principal de la page ("main world"), lui donnant un accès total aux données sensibles.

### 3.3 Le Service Worker (`background.js`) et le document "Offscreen"
Manifest V3 tue les processus d'arrière-plan permanents. Pour contourner cela et effectuer des tâches longues (ex: exfiltration de données, écoute d'événements) :
1. Le Service Worker s'active lors d'un événement (ex: `chrome.tabs.onUpdated`).
2. Il crée un **document "offscreen"** (`chrome.offscreen.createDocument`) : une page HTML invisible chargée en arrière-plan.
3. Ce document peut exécuter du code DOM de manière persistante tant que le Service Worker le maintient en vie, servant de relais pour l'exfiltration vers un serveur C2.

* * *

## 4. Vecteurs de distribution et d'installation

1. **SEO Poisoning & Typosquatting** : Création d'extensions aux noms et icônes très proches d'outils légitimes (ex: "Grammarly Checker Pro", "Adobe PDF Reader"). Elles sont optimisées pour apparaître en premier dans les résultats de recherche du Chrome Web Store.
2. **Compromission de la chaîne d'approvisionnement (Supply Chain)** :
   - Rachat d'une extension populaire par un acteur malveillant, suivi d'une mise à jour malveillante.
   - Compromission du compte développeur (vol de session ou de clés API) pour pousser une mise à jour vérolée.
3. **Installation forcée en entreprise (GPO / MDM)** : C'est la menace la plus critique pour les organisations. Un attaquant ayant obtenu des privilèges d'administration (via un autre vecteur) modifie le Registre Windows ou les profils MDM (Intune/Jamf) pour forcer l'installation silencieuse d'une extension via son ID, en contournant totalement l'interaction de l'utilisateur.
   - *Clé de registre cible* : `HKLM\Software\Policies\Google\Chrome\ExtensionInstallForcelist`

* * *

## 5. Études de cas

### 5.1 La compromission de "The Great Suspender" (Historique, mais fondateur) ✓✓
- **Mécanisme** : Extension très populaire (plus de 2 millions d'utilisateurs) vendue à un nouveau propriétaire. Une mise à jour a introduit un code téléchargeant un exécutable malveillant depuis un domaine externe.
- **Leçon** : La popularité et les bonnes notes ne garantissent pas la sécurité. La confiance dans un éditeur tiers est un risque de chaîne d'approvisionnement majeur.

### 5.2 Campagne de "Web3 Drainers" via des extensions de trading (2024-2025) ✓
- **Mécanisme** : Des extensions promettant des outils d'analyse de graphiques crypto ou des "airdrops" gratuits injectaient un script dans les pages de DApps (Applications Décentralisées). Lors de la signature d'une transaction, le script modifiait silencieusement l'adresse du destinataire vers celle de l'attaquant.
- **Leçon** : L'accès au DOM et la capacité d'interagir avec les API Web3 (comme `window.ethereum`) sont des privilèges extrêmement dangereux s'ils sont accordés à une extension non auditée.

### 5.3 Installation forcée via GPO et exfiltration de cookies SaaS (2026) 🔪
- **Mécanisme** : Suite à une compromission initiale, des acteurs ont déployé une extension de "gestion de mots de passe" factice via la stratégie de groupe `ExtensionInstallForcelist`. L'extension utilisait l'API `chrome.cookies` pour extraire les jetons de session des portails M365 et les envoyait à un C2 hébergé sur un service de tunneling légitime (ex: Cloudflare Tunnel).
- **Leçon** : Le contrôle des installations d'extensions au niveau de l'infrastructure (MDM/GPO) est aussi critique que le contrôle des exécutables.

* * *

## 6. Ingénierie de détection (SOC / EDR)

Détecter une extension malveillante est difficile car elle s'exécute dans le processus du navigateur, qui est légitime. La détection doit être indirecte ou basée sur la configuration.

### 6.1 Télémétrie à collecter

| Source | Signaux / Artefacts clés |
| --- | --- |
| **Endpoint (Registre / MDM)** | Présence d'extensions dans les listes d'installation forcée (`ExtensionInstallForcelist` sur Windows, `ExtensionInstallAllowlist` sur macOS). Activation du "Developer Mode" dans le navigateur. |
| **Endpoint (EDR - Processus)** | Le processus du navigateur (`chrome.exe`, `msedge.exe`) effectue des connexions réseau vers des domaines non catégorisés, des services de tunneling (ngrok, cloudflared), ou des nœuds RPC crypto inhabituels. |
| **Navigateur (Telemetry interne)** | Si l'entreprise utilise des solutions de gestion de navigateur (ex: Chrome Enterprise), les journaux d'audit peuvent révéler l'installation de nouvelles extensions, surtout celles demandant des permissions élevées (`<all_urls>`, `webRequest`). |
| **Réseau (Proxy / DNS)** | Requêtes vers des domaines de C2 connus pour l'exfiltration de cookies, ou trafic sortant contenant des structures de données correspondant à des jetons JWT ou des phrases mnémoniques (via DLP). |

### 6.2 Logique de détection (Règles Sigma / Comportementales)

1. **Détection d'installation forcée** : Alerte immédiate sur toute modification des clés de registre `HKLM\Software\Policies\Google\Chrome\` ou `HKLM\Software\Policies\Microsoft\Edge\` relatives aux extensions.
2. **Détection de "Developer Mode"** : Alerte si le fichier de préférences du navigateur (`Preferences` dans le dossier User Data) montre que `extensions.ui.developer_mode` est passé à `true`, surtout si suivi de l'installation d'une extension non issue du magasin officiel (`load_from_source`).
3. **Détection comportementale réseau** : Corrélation entre un processus de navigateur et une connexion sortante vers une IP/Domaine à réputation faible, avec un volume de données sortantes correspondant à une exfiltration (ex: plusieurs Mo de données, potentiellement des cookies ou du stockage local compressé).

🟡 **Principe** : Ne pas se fier à l'analyse statique du fichier `.crx` (qui est souvent obfusqué ou légitime au moment de l'upload). Se concentrer sur **ce que l'extension fait** (permissions demandées, connexions réseau, modifications du registre).

* * *

## 7. Défense : architecture et maturité

### 7.1 Principes d'architecture

- **Principe du moindre privilège (Allowlisting)** : La seule défense robuste à l'échelle de l'entreprise est l'interdiction par défaut de toutes les extensions, sauf celles explicitement approuvées par l'équipe de sécurité via une liste blanche (Allowlist) gérée centralement.
- **Gestion centralisée** : Utiliser les stratégies de groupe (GPO) ou les solutions MDM (Intune, Jamf) pour contrôler les paramètres du navigateur, désactiver le mode développeur, et imposer la liste blanche.
- **Séparation des contextes** : Encourager l'utilisation de profils de navigateur séparés (ex: un profil "Entreprise" géré et restreint, et un profil "Personnel" non géré mais isolé, ou l'utilisation de navigateurs distincts).

### 7.2 Trois niveaux de maturité

**Niveau 1 : Hygiène de base**
- Désactivation du "Mode Développeur" des navigateurs via GPO/MDM pour tous les utilisateurs standard.
- Sensibilisation des utilisateurs aux risques de l'installation d'extensions non vérifiées.
- Blocage des sites de téléchargement d'extensions tiers (hors Chrome Web Store / Firefox Add-ons officiels).

**Niveau 2 : Contrôle structuré**
- Mise en place d'une politique d'**Allowlisting** stricte : seules les extensions dont l'ID est présent dans la GPO `ExtensionInstallAllowlist` peuvent s'exécuter.
- Audit trimestriel des extensions installées dans l'organisation via les consoles d'administration (ex: Google Admin Console).
- Surveillance des clés de registre liées à l'installation forcée (`ExtensionInstallForcelist`).

**Niveau 3 : Capacité proactive et résiliente**
- Intégration des journaux d'audit du navigateur dans le SIEM pour détecter les demandes de permissions excessives.
- Utilisation de solutions de "Browser Isolation" (RBI) pour les sessions à haut risque, rendant l'installation d'extensions locales inutile ou impossible.
- Veille CTI active sur les extensions populaires récemment rachetées ou mises à jour de manière suspecte.

### 7.3 Test express en huit questions

1. Le "Mode Développeur" est-il désactivé par défaut pour tous les utilisateurs de l'organisation via une stratégie centrale ?
2. Avez-vous mis en place une liste blanche (Allowlist) d'extensions approuvées, bloquant tout le reste ?
3. Surveillez-vous les modifications de la clé de registre `ExtensionInstallForcelist` ?
4. Savez-vous lister toutes les extensions installées sur les postes de travail de votre organisation en moins d'une heure ?
5. Les navigateurs sont-ils configurés pour bloquer l'installation d'extensions provenant de sources autres que le magasin officiel ?
6. Votre solution DLP est-elle capable de détecter l'exfiltration de structures de données typiques des jetons de session ou des clés privées via le trafic du navigateur ?
7. Avez-vous une procédure pour révoquer rapidement une extension compromise identifiée par la veille CTI ?
8. Les comptes de service ou les machines partagées ont-ils des restrictions encore plus strictes concernant les extensions que les postes utilisateurs standards ?

* * *

## 8. Annexes opérationnelles

### 8.1 Glossaire étendu

| Terme | Définition |
| --- | --- |
| **Content Script** | Code JavaScript exécuté par une extension dans le contexte d'une page web spécifique, lui permettant de lire et de modifier le DOM. |
| **Isolated World** | Environnement d'exécution séparé pour les content scripts, les empêchant d'accéder directement aux variables JavaScript de la page hôte (contourné par l'injection de balises `<script>`). |
| **Manifest V3** | La version actuelle du format de manifeste des extensions Chrome/Edge, remplaçant les pages d'arrière-plan persistantes par des Service Workers éphémères pour améliorer la sécurité et les performances. |
| **Offscreen Document** | API de Manifest V3 permettant à une extension de créer une page HTML invisible en arrière-plan pour effectuer des tâches nécessitant un accès au DOM, contournant certaines limitations des Service Workers. |
| **Supply Chain Attack (Extension)** | Compromission d'une extension légitime et de confiance (par rachat, piratage de compte ou dépendance malveillante) pour distribuer un code malveillant à sa base d'utilisateurs existante. |

### 8.2 Points à vérifier avant diffusion externe

01. **Périmètre de la détection** : Les EDR traditionnels ont une visibilité limitée sur l'intérieur du processus du navigateur. Ce document met l'accent sur les indicateurs de configuration (GPO/Registre) et les comportements réseau, qui sont plus fiables.
02. **Faux positifs** : Une surveillance trop agressive des API du navigateur peut générer du bruit. L'approche par Allowlisting (Niveau 2) est recommandée pour réduire ce bruit à zéro.
03. **Marquage TLP** : Ce document est TLP:CLEAR. Les ID d'extensions spécifiques (`abcdefghijklmnop...`) ou les URLs de C2 identifiées lors d'incidents réels doivent être traités en TLP:AMBER ou TLP:RED.

---

*Ce dossier est une carte de travail : datée, technique et explicite sur les limites de la visibilité EDR dans le contexte navigateur. L'objectif est de fournir aux équipes de sécurité (SOC, Ingénierie Poste de Travail, GPO/MDM) les leviers de contrôle concrets pour neutraliser cette menace persistante.*
