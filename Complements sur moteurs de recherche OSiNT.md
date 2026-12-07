Voici un tableau comparatif complet des principaux moteurs de recherche OSINT (Open Source Intelligence) orientés infrastructure et surface d'attaque. Ce tableau est conçu pour aider à choisir le bon outil en fonction des besoins, notamment dans le contexte de la cartographie des écosystèmes IA, LLM et MCP.

---

### 🌐 Tableau Comparatif des Moteurs de Recherche OSINT

| Moteur de Recherche | Spécialisation / Données Accessibles | Syntaxe de Requête (Exemples) | Modèle de Licence & Coût | Limites (Tier Gratuit) | Pertinence pour l'Écosystème IA / MCP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Shodan** | Bannières de services, ports ouverts, IoT, ICS, composants web. Le "Google des objets connectés". | `port:11434`<br>`http.title:"Ollama"`<br>`product:"vLLM"` | Freemium<br>(Free, Member ~59$/mois, Enterprise) | 100 résultats max/page. Pas de filtres API avancés. 100 crédits de requête/mois. | **Excellente**. Référence pour trouver des ports d'inférence (11434, 7860, 8000) et des services non authentifiés. |
| **Censys** | Certificats TLS/SSL (très puissant), hôtes, sites web, systèmes autonomes. Approche très structurée (JSON). | `services.port: 11434`<br>`services.http.response.body: "Model Context Protocol"` | Freemium<br>(Free, Essentials ~15$/mois, Pro ~299$/mois) | 250 requêtes/mois. Données historiques limitées. | **Très haute**. Idéal pour tracer des serveurs MCP ou LLM via les métadonnées de leurs certificats SSL ou le corps de réponse HTTP. |
| **GreyNoise** | "Bruit de fond" d'Internet. Différencie les scanners de masse (benins ou malveillants) des attaques ciblées. | `ip:1.2.3.4`<br>`classification:malicious`<br>`metadata.product:ollama` (via API) | Freemium<br>(Community gratuit, Enterprise sur devis) | Community : nombre limité de lookups/jour. Pas d'API de recherche en masse. | **Complémentaire**. Ne sert pas à *trouver* des ports ouverts, mais à savoir si votre serveur Qdrant/Ollama exposé est activement scanné par des botnets. |
| **Hunter.how** | Moteur chinois récent, très riche en données web, IP, domaines et certificats. Interface moderne. | `port="11434"`<br>`web.body="Ollama"`<br>`protocol="http"` | Freemium<br>(Gratuit généreux, Pro ~100$/mois) | 5000 crédits/mois (1 requête = 1 crédit). Limite de 100 résultats par page. | **Haute**. Alternative très viable et gratuite à Shodan pour cartographier massivement les bases vectorielles ou serveurs d'inférence. |
| **FOFA** | Moteur chinois majeur. Excellente couverture en Asie, très fort sur les composants web et appareils spécifiques. | `port="11434"`<br>`body="Ollama"`<br>`protocol="http"` | Freemium<br>(Free limité, Pro ~100-300$/mois) | 100 résultats/page. Quota de requêtes journalier limité en gratuit. | **Moyenne à Haute**. Utile si vous suspectez des déploiements d'IA dans des infrastructures hébergées en Asie ou utilisant des stacks spécifiques. |
| **ZoomEye** | Cartographie du cyberspace, empreintes digitales d'appareils (device fingerprinting) et composants web. | `port:11434`<br>`app:"Ollama"`<br>`device:"AI"` | Freemium<br>(Free, Basic, Professional) | ~30 à 50 requêtes/mois en gratuit. Résultats limités. | **Moyenne**. Bon pour l'identification de versions spécifiques d'appliances IA ou de routeurs mal configurés hébergeant des services. |
| **LeakIX** | Services mal configurés, fuites de données, bases de données ouvertes, APIs sans authentification. | `port:6333`<br>`service: qdrant`<br>`keyword: "vector"` | Gratuit (Community) & API Payante | API gratuite avec rate limiting (quelques centaines de requêtes/jour). | **Excellente pour le RAG**. Spécialisé dans la découverte de bases de données (Qdrant, Milvus, Elastic) laissées ouvertes sans mot de passe. |
| **Criminal IP** | Threat Intelligence, IP malveillantes, mapping de CVEs, phishing, et réputation de domaine. | `port:11434`<br>`keyword:"vLLM"`<br>`vulnerability: "CVE-2024-XXXX"` | Freemium<br>(30 crédits/jour gratuits, Abonnements) | 30 crédits/jour. Accès limité aux données historiques. | **Haute pour la défense**. Permet de vérifier si une instance IA exposée est déjà connue pour héberger des charges malveillantes ou être compromise. |
| **Netlas** | Données de domaine, Whois, certificats, et empreintes web. Approche orientée "Attack Surface Management". | `port:11434`<br>`body:"Model Context Protocol"`<br>`certificate.issuer:"Let's Encrypt"` | Freemium<br>(Free limité, Pro ~100$/mois) | 100 requêtes/jour en gratuit. | **Haute**. Très bon pour corréler un serveur MCP exposé avec son propriétaire (Whois) et ses autres actifs. |
| **PublicWWW** | Moteur de recherche de **code source** (HTML, JS, CSS). Trouve des sites web contenant un snippet de code spécifique. | `"Model Context Protocol"`<br>`".cursorrules"`<br>`"api_key="` | Freemium<br>(Free limité, Pro ~15$/mois) | Aperçu des snippets limité. 1 export/mois en gratuit. | **Spécifique**. Utile pour trouver des démos IA (Gradio/Streamlit) qui auraient laissé traîner des clés API ou des configurations MCP dans le code frontend. |
| **ONYPHE** | Moteur de cyberdéfense français. Corrèle données de surface d'attaque, géolocalisation et renseignement sur les menaces. | `port:11434`<br>`category:web`<br>`product:ollama` | Freemium<br>(Free, Community, Enterprise) | Requêtes limitées, pas de données historiques en gratuit. | **Moyenne**. Bonne alternative européenne (souveraineté des données) pour la cartographie défensive. |

---

### 🎯 Guide d'Utilisation par Scénario (Écosystème IA & MCP)

Pour maximiser l'efficacité de vos recherches OSINT dans le cadre du rapport de Threat Intelligence, voici comment combiner ces outils :

1. **Cartographie des Serveurs d'Inférence Exposés (Ollama, vLLM)**
   - *Outil principal* : **Shodan** ou **Hunter.how** (pour le volume).
   - *Requête* : `port:11434` OU `http.title:"Ollama"`
   - *Objectif* : Identifier les instances accessibles publiquement sans authentification.

2. **Détection de Bases Vectorielles (RAG) Mal Configurées**
   - *Outil principal* : **LeakIX** ou **Censys**.
   - *Requête* : `port:6333` (Qdrant) OU `port:19530` (Milvus) OU `port:8000` (Chroma).
   - *Objectif* : Trouver les bases de données qui répondent sans exigence de mot de passe, risquant l'empoisonnement (LLM05) ou l'exfiltration (LLM02).

3. **Chasse aux Serveurs MCP (Model Context Protocol)**
   - *Outil principal* : **Censys** ou **Netlas** (recherche dans le corps HTTP ou les certificats).
   - *Requête* : `services.http.response.body: "Model Context Protocol"` OU `services.http.response.body: "mcp"`
   - *Objectif* : Détecter les implémentations SSE (Server-Sent Events) ou JSON-RPC exposées sur Internet, potentiellement vulnérables au *Tool Poisoning* ou au *Rug Pull*.

4. **Analyse du Risque et du "Bruit" Malveillant**
   - *Outil principal* : **GreyNoise**.
   - *Action* : Une fois une IP de serveur IA identifiée, la passer dans GreyNoise.
   - *Objectif* : Déterminer si cette IP est scannée par des acteurs malveillants connus (ex: recherche de failles dans des démos Hugging Face ou des serveurs Jupyter). Si `classification: malicious`, la priorité de remédiation est critique.

5. **Recherche de Fuites de Configuration Agentique**
   - *Outil principal* : **PublicWWW** ou **GitHub (via API/Recherche avancée)**.
   - *Requête* : `".cursorrules"` OU `"copilot-instructions.md"` OU `"mcp.json"`
   - *Objectif* : Identifier les dépôts ou sites web exposant des règles de comportement d'agent qui pourraient être empoisonnées (ASI06).

---

### ⚠️ Bonnes Pratiques et Limitations Légales

- **Usage Défensif Uniquement** : Ces moteurs sont conçus pour la cartographie *passive*. Scanner activement ou tenter d'authentifier des services découverts via ces outils sur des infrastructures qui ne vous appartiennent pas est illégal (lois type Computer Fraud and Abuse Act aux USA, ou articles 323-1 et suivants du Code pénal en France).
- **Fraîcheur des Données** : Les moteurs gratuits ont souvent un décalage de plusieurs semaines/mois. Une machine peut avoir été sécurisée depuis son indexation.
- **Faux Positifs** : Un port `11434` ouvert n'est pas toujours Ollama (cela peut être un autre service). Toujours valider par une analyse passive du certificat ou de la bannière HTTP avant de conclure.
- **Rate Limiting** : Respectez scrupuleusement les limites d'API des versions gratuites pour éviter le bannissement de votre adresse IP. Pour des besoins professionnels récurrents, un abonnement "Member" (Shodan) ou "Pro" (Censys/Hunter) est fortement recommandé.
