# Moteurs de recherche OSINT et outils de reconnaissance

Dec 11, 2026 · @Genovefa

Ce document recense les moteurs de recherche d'actifs exposés sur Internet et les outils OSINT associés, classés par usage. Shodan et Censys restent les références, les autres moteurs se distinguent par leur couverture géographique, leur modèle d'accès ou leur spécialité.

## 1. Moteurs d'actifs Internet et IoT

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [Shodan](https://www.shodan.io) | Moteur historique d'indexation des bannières de services (ports, protocoles, IoT, ICS/SCADA, caméras, bases exposées). | Filtres riches (`port:`, `product:`, `vuln:`, `country:`), CLI et API, Shodan Monitor pour l'alerte, InternetDB gratuit pour une consultation rapide d'une IP. | Gratuit limité, payant (abonnement ou crédits) |
| [Censys](https://search.censys.io) | Scan Internet complet avec forte expertise sur TLS et certificats, hôtes et services, plateforme ASM. | Requêtes structurées (CenQL), historique des hôtes, certificats, très bon pour la reconnaissance d'infrastructure. | Gratuit limité, payant |
| [FOFA](https://fofa.info) | Moteur d'actifs et cartographie du cyberespace, très utilisé pour l'Asie. | Couverture chinoise et asiatique forte, recherche par empreinte (icône, titre, en-tête). | Gratuit limité, payant |
| [ZoomEye](https://www.zoomeye.ai) | Développé par Knownsec, découverte d'actifs réseau et surfaces d'exposition. | Complément de FOFA sur l'Asie, recherche par composant et application. | Gratuit limité, payant |
| [Netlas](https://netlas.io) | Plateforme de scan Internet couvrant la majorité des services publics. | Interface moderne, API souple, bon niveau gratuit, DNS et WHOIS intégrés. | Gratuit limité, payant |
| [ONYPHE](https://www.onyphe.io) | « Big Data pour la cyberdéfense » : gestion de surface d'attaque (ASM) et renseignement sur les menaces (CTI). | Données corrélées (scan, DNS, fuites, honeypots), éditeur français, API et requêtes SQL-like. | Gratuit limité, payant |
| [Criminal IP](https://www.criminalip.io) | Moteur d'actifs et de réputation d'IP, orienté menaces. | Score de risque d'IP, détection de VPN, proxy, Tor et domaines suspects. | Gratuit limité, payant |
| [LeakIX](https://leakix.net) | Moteur d'actifs exposés centré sur les fuites et les mauvaises configurations. | Détection de bases ouvertes, de fichiers sensibles et de services mal protégés, plugins de détection ouverts. | Gratuit limité, payant |
| [Hunter.how](https://hunter.how) | Moteur de recherche d'actifs d'inspiration FOFA/Shodan. | Complément asiatique, filtres par technologie et par domaine. | Gratuit limité, payant |
| [Quake (360)](https://quake.360.net) | Moteur d'actifs de 360 Security (Chine). | Couverture chinoise très dense, empreintes d'applications. | Compte requis, gratuit limité |
| [BinaryEdge](https://www.binaryedge.io) | Scan Internet et détection de surfaces d'attaque. | API et données de scan orientées risque cyber. | Disponibilité à vérifier |
| [Driftnet](https://driftnet.io) | Moteur de recherche d'actifs et de relations entre ressources. | Corrélation entre hôtes, certificats et domaines. | Disponibilité à vérifier |

## 2. Surface d'attaque externe et vulnérabilités

Ces outils partent d'un domaine ou d'une organisation pour cartographier ce qui est exposé, puis le relient à des vulnérabilités connues.

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [FullHunt](https://fullhunt.io) | Plateforme de renseignement sur l'exposition externe. | Filtrage par port ouvert, service, technologie ou CVE, découverte de sous-domaines. | Gratuit limité, payant |
| [Shodan Monitor / Trends](https://monitor.shodan.io) | Surveillance d'un périmètre d'IP et de réseaux. | Alertes sur nouveaux ports, services ou vulnérabilités. | Payant |
| [Censys ASM](https://censys.com) | Gestion de surface d'attaque d'entreprise. | Inventaire continu, détection d'actifs inconnus (shadow IT). | Payant |
| [Netlas](https://netlas.io) | Recherche d'actifs filtrée par CVE et technologie. | Utile pour mesurer l'exposition à une faille donnée. | Gratuit limité, payant |
| [CVE Details](https://www.cvedetails.com) | Base de consultation des CVE par produit et éditeur. | Statistiques et historique de vulnérabilités. | Gratuit |
| [Vulners](https://vulners.com) | Moteur de recherche de vulnérabilités et d'exploits. | Agrège avis éditeurs, exploits et bulletins. | Gratuit limité, payant |
| [NVD (NIST)](https://nvd.nist.gov) | Base nationale américaine des vulnérabilités. | Source officielle des CVE et des scores CVSS. | Gratuit |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Catalogue des vulnérabilités activement exploitées. | Sert à prioriser les correctifs. | Gratuit |
| [Exploit-DB](https://www.exploit-db.com) | Archive publique d'exploits et de preuves de concept. | Recherche par CVE, plateforme ou auteur, lien avec `searchsploit`. | Gratuit |

## 3. Réputation d'IP et bruit de fond Internet

GreyNoise sert à savoir si une IP scanne massivement Internet sans cibler votre organisation, ce qui permet de trier les alertes. Les autres outils de cette section complètent avec la réputation et le contexte de menace.

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [GreyNoise](https://www.greynoise.io) | Capteurs répartis qui observent le trafic de scan et d'exploitation à l'échelle d'Internet. | Classe une IP en bruit bénin, malveillant ou inconnu, associe des tags et des CVE exploitées, réduit les faux positifs du SOC. | Visualizer et Community API gratuits, offres payantes |
| [AbuseIPDB](https://www.abuseipdb.com) | Base collaborative de signalements d'IP abusives. | Score de confiance, catégories d'abus, API simple. | Gratuit limité, payant |
| [AlienVault OTX](https://otx.alienvault.com) | Plateforme communautaire d'indicateurs de compromission (IoC). | Pulses partagés, corrélation IP, domaine, hash. | Gratuit |
| [VirusTotal](https://www.virustotal.com) | Analyse de fichiers, URL, domaines et IP par de nombreux moteurs. | Relations entre artefacts, historique DNS, API. | Gratuit limité, payant |
| [URLhaus / MalwareBazaar / ThreatFox](https://abuse.ch) | Projets abuse.ch pour URL malveillantes, échantillons et IoC. | Flux ouverts et exploitables en automatisation. | Gratuit |
| [Spamhaus](https://www.spamhaus.org) | Listes de blocage d'IP et domaines (spam, botnets). | Références pour le filtrage de messagerie et réseau. | Gratuit pour usage limité, payant |
| [IPQualityScore](https://www.ipqualityscore.com) | Score de fraude et détection de proxy, VPN, bots. | Utile pour l'anti-fraude. | Gratuit limité, payant |
| [Pulsedive](https://pulsedive.com) | Agrégateur de renseignement sur les menaces. | Enrichissement d'IoC, flux communautaires. | Gratuit limité, payant |
| [Cisco Talos Intelligence](https://talosintelligence.com) | Réputation d'IP, domaines et URL par Cisco Talos. | Recherche rapide de réputation. | Gratuit |

## 4. Données compromises et archives

Ces services permettent de vérifier si une adresse, un identifiant ou un domaine apparaît dans une fuite ou une archive. Ils s'utilisent dans un cadre légal : audit de son propre périmètre, enquête autorisée, sensibilisation.

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [Intelligence X](https://intelx.io) | Moteur de recherche et archive de données : web classique, dark web, fuites, documents historiques. | Préservation des informations, recherche par sélecteur (e-mail, IP, domaine, hash). | Gratuit limité, payant |
| [DeHashed](https://dehashed.com) | Recherche de données compromises, identifiants et fuites. | Vérifier si une information précise a été exposée. | Payant |
| [Have I Been Pwned](https://haveibeenpwned.com) | Vérification d'adresses e-mail et de mots de passe dans des fuites connues. | Notifications de domaine, API « Pwned Passwords » avec k-anonymat. | Gratuit, API payante |
| [LeakCheck](https://leakcheck.io) | Recherche de comptes compromis. | API de vérification d'e-mails et de pseudonymes. | Payant |
| [Snusbase](https://snusbase.com) | Moteur de recherche de bases de données fuitées. | Recherche par champ (e-mail, IP, nom d'utilisateur). | Payant |
| [Wayback Machine](https://web.archive.org) | Archives du web de l'Internet Archive. | Retrouver des pages et fichiers supprimés, API CDX. | Gratuit |
| [archive.today](https://archive.ph) | Instantanés de pages web à la demande. | Preuve de contenu à un instant donné. | Gratuit |
| [Ahmia](https://ahmia.fi) | Moteur de recherche des services onion (Tor). | Indexation du dark web orientée recherche. | Gratuit |

## 5. Moteurs spécialisés : mobile, code, certificats, DNS

Chaque outil ci-dessous couvre une source de données précise, utile pour trouver des sous-domaines, des secrets exposés ou des applications liées à une cible.

| Outil | Catégorie | Description | Accès |
| --- | --- | --- | --- |
| [BeVigil](https://bevigil.com) | Mobile | Premier moteur de recherche de sécurité dédié aux applications mobiles : métadonnées, sous-domaines, configurations exposées (Android et iOS). | Gratuit limité, payant |
| [crt.sh](https://crt.sh) | Certificats | Interroge les journaux Certificate Transparency pour trouver sous-domaines et infrastructures oubliées. | Gratuit |
| [Censys Certificates](https://search.censys.io/certificates) | Certificats | Recherche de certificats par nom, émetteur ou empreinte. | Gratuit limité |
| [Grep.app](https://grep.app) | Code | Recherche de chaînes (clés d'API, tokens) dans des millions de dépôts Git publics. | Gratuit |
| [GitHub Code Search](https://github.com/search) | Code | Recherche de code, de fichiers de configuration et de secrets dans les dépôts publics (dorks `filename:`, `org:`). | Gratuit |
| [SearchCode](https://searchcode.com) | Code | Recherche de code source dans plusieurs forges. | Gratuit |
| [PublicWWW](https://publicwww.com) | Code web | Recherche par fragment de code HTML, JS ou CSS dans le code source de pages web. | Gratuit limité, payant |
| [BuiltWith](https://builtwith.com) | Technologies | Identifie les technologies utilisées par un site et les sites utilisant une technologie. | Gratuit limité, payant |
| [Wappalyzer](https://www.wappalyzer.com) | Technologies | Détection de technologies web, extension de navigateur et API. | Gratuit limité, payant |
| [SecurityTrails](https://securitytrails.com) | DNS | Historique DNS, sous-domaines, WHOIS et relations entre domaines. | Gratuit limité, payant |
| [DNSDumpster](https://dnsdumpster.com) | DNS | Cartographie DNS d'un domaine : enregistrements, hôtes, graphe. | Gratuit |
| [ViewDNS.info](https://viewdns.info) | DNS | Boîte à outils : DNS inversé, historique d'IP, WHOIS. | Gratuit |
| [RiskIQ / Microsoft Defender TI](https://ti.defender.microsoft.com) | DNS et menaces | Données passives de DNS, de certificats et de pages web. | Payant |
| [URLScan.io](https://urlscan.io) | Pages web | Analyse et capture d'une URL, requêtes réseau, technologies. | Gratuit limité, payant |
| [GrayhatWarfare](https://buckets.grayhatwarfare.com) | Stockage cloud | Recherche de buckets S3, Azure et GCP exposés publiquement. | Gratuit limité, payant |
| [WiGLE](https://wigle.net) | Wi-Fi | Cartographie mondiale de points d'accès Wi-Fi et de réseaux cellulaires. | Gratuit |

## 6. Outils et projets open source

Ces projets s'exécutent localement et s'intègrent aux moteurs ci-dessus par leurs API. Ils servent à automatiser la reconnaissance, à scanner soi-même et à corréler les résultats.

| Projet | Catégorie | Description |
| --- | --- | --- |
| [Nmap](https://nmap.org) | Scan réseau | Scanner de ports et de services de référence, moteur de scripts NSE. |
| [Masscan](https://github.com/robertdavidgraham/masscan) | Scan réseau | Scanner de ports asynchrone capable de balayer Internet très rapidement. |
| [ZMap / ZGrab2](https://github.com/zmap/zmap) | Scan Internet | Scanner mono-port à l'échelle d'Internet, ZGrab2 pour la collecte applicative. Base technique de Censys. |
| [RustScan](https://github.com/RustScan/RustScan) | Scan réseau | Scanner de ports rapide qui relaie les résultats vers Nmap. |
| [Naabu](https://github.com/projectdiscovery/naabu) | Scan réseau | Scanner de ports de ProjectDiscovery. |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Vulnérabilités | Scanner basé sur des modèles YAML communautaires, couvre CVE et mauvaises configurations. |
| [httpx](https://github.com/projectdiscovery/httpx) | Web | Sonde HTTP : statut, titre, technologies, empreintes. |
| [Subfinder](https://github.com/projectdiscovery/subfinder) | Sous-domaines | Énumération passive de sous-domaines via de multiples sources et API. |
| [Amass (OWASP)](https://github.com/owasp-amass/amass) | Sous-domaines | Cartographie de surface d'attaque et découverte DNS active et passive. |
| [Assetfinder](https://github.com/tomnomnom/assetfinder) | Sous-domaines | Recherche rapide de domaines et sous-domaines liés. |
| [dnsx](https://github.com/projectdiscovery/dnsx) | DNS | Outil de requêtes DNS en masse. |
| [Katana](https://github.com/projectdiscovery/katana) | Crawl | Crawler web pour la reconnaissance. |
| [Gau / Waybackurls](https://github.com/lc/gau) | Archives | Extraction d'URL connues depuis Wayback Machine, Common Crawl et OTX. |
| [Spiderfoot](https://github.com/smicallef/spiderfoot) | Framework OSINT | Automatisation de la collecte OSINT sur domaines, IP, e-mails, avec plus de 200 modules. |
| [theHarvester](https://github.com/laramies/theHarvester) | Framework OSINT | Collecte d'e-mails, sous-domaines, hôtes et noms depuis des sources publiques. |
| [Recon-ng](https://github.com/lanmaster53/recon-ng) | Framework OSINT | Framework modulaire de reconnaissance en ligne de commande, style Metasploit. |
| [Maltego (CE)](https://www.maltego.com) | Corrélation | Graphes de relations entre entités, version communautaire gratuite (non entièrement open source). |
| [OSINT Framework](https://osintframework.com) | Référentiel | Arborescence de liens d'outils OSINT par catégorie. |
| [Sherlock](https://github.com/sherlock-project/sherlock) | Identités | Recherche d'un pseudonyme sur des centaines de réseaux sociaux. |
| [Maigret](https://github.com/soxoj/maigret) | Identités | Dossier de comptes à partir d'un pseudonyme, plus riche que Sherlock. |
| [Holehe](https://github.com/megadose/holehe) | Identités | Teste si une adresse e-mail est inscrite sur de nombreux sites. |
| [PhoneInfoga](https://github.com/sundowndev/phoneinfoga) | Téléphone | Informations publiques sur un numéro de téléphone. |
| [ExifTool](https://exiftool.org) | Médias | Lecture et édition des métadonnées de fichiers et d'images. |
| [Trufflehog](https://github.com/trufflesecurity/trufflehog) | Secrets | Recherche de secrets dans les dépôts Git, buckets et autres sources. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Secrets | Détection de secrets dans le code et l'historique Git. |
| [Shodan CLI / Censys CLI](https://github.com/achillean/shodan-python) | Clients API | Clients officiels en ligne de commande pour interroger Shodan et Censys. |
| [Uncover](https://github.com/projectdiscovery/uncover) | Méta-moteur | Interroge Shodan, Censys, FOFA, ZoomEye, Netlas et d'autres depuis une seule commande. |
| [Natlas](https://github.com/natlas/natlas) | Scan Internet | Alternative open source à Shodan pour scanner et indexer son propre réseau. |
| [OpenCTI](https://github.com/OpenCTI-Platform/opencti) | CTI | Plateforme de gestion de renseignement sur les menaces, compatible STIX. |
| [MISP](https://github.com/MISP/MISP) | CTI | Plateforme de partage d'indicateurs de compromission. |
| [TheHive / Cortex](https://github.com/TheHive-Project) | Réponse à incident | Gestion de cas et analyseurs automatisés d'observables, dont GreyNoise et Shodan. |
| [Wazuh](https://github.com/wazuh/wazuh) | Détection | Plateforme de supervision et de détection, enrichissable avec des flux de renseignement. |
| [T-Pot](https://github.com/telekom-security/tpotce) | Honeypots | Plateforme de honeypots multiples pour observer les attaques, à la manière de GreyNoise. |
| [Cowrie](https://github.com/cowrie/cowrie) | Honeypots | Honeypot SSH et Telnet qui enregistre les attaques et les sessions. |
| [OpenVAS / Greenbone](https://github.com/greenbone/openvas-scanner) | Vulnérabilités | Scanner de vulnérabilités open source complet. |
| [Wireshark](https://www.wireshark.org) | Réseau | Analyse de paquets de référence. |
| [Zeek](https://github.com/zeek/zeek) | Réseau | Analyse du trafic réseau et production de journaux structurés. |
| [Suricata](https://github.com/OISF/suricata) | Réseau | Détection d'intrusion et analyse réseau open source. |
| [Ghunt](https://github.com/mxrch/GHunt) | Identités | Informations publiques liées à un compte Google. |
| [Photon](https://github.com/s0md3v/Photon) | Crawl | Crawler OSINT extrayant URL, e-mails, fichiers et clés. |

## 7. Conseils pour choisir

Commencez par Shodan et Censys, puis ajoutez un moteur selon la zone ou le besoin : le recoupement de plusieurs sources donne une vue plus fiable qu'un seul index.

- **Couverture mondiale de base** : Shodan et Censys. Leurs scans diffèrent (fréquence, ports, protocoles), donc interrogez les deux.
- **Asie** : FOFA, ZoomEye, Hunter.how et Quake sont souvent plus complets que Shodan sur cette zone.
- **Interface moderne et accès gratuit** : Netlas, avec une API souple.
- **Tri des alertes** : GreyNoise indique si une IP fait du bruit de fond, ce qui évite d'escalader des scans opportunistes.
- **Surface d'attaque et CVE** : FullHunt, ONYPHE et Censys ASM.
- **Fuites et dark web** : Intelligence X, DeHashed, Have I Been Pwned.
- **Requêter plusieurs moteurs d'un coup** : Uncover, de ProjectDiscovery.
- **Surveillance continue de son propre périmètre** : Shodan Monitor, Censys ASM ou un scan auto-hébergé (Nmap, Nuclei, Natlas).

## Note d'usage

Cette liste est rédigée de mémoire, sans vérification en ligne à la date du 2026-12-11. Les offres gratuites, les prix, les noms de domaine et la disponibilité de certains services (BinaryEdge, Driftnet, Snusbase) changent souvent : vérifiez avant de vous appuyer dessus. Utilisez ces outils uniquement sur des actifs que vous avez le droit d'analyser, et respectez la législation sur les données personnelles pour les moteurs de fuites.
