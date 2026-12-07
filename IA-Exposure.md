Voici une analyse structurée du document fourni, traduite en un ensemble de requêtes OSINT (Open Source Intelligence) ciblées. L'objectif est d'identifier les infrastructures exposées sur Internet qui correspondent aux vecteurs d'attaque décrits dans le rapport : **serveurs d'inférence LLM, serveurs MCP (Model Context Protocol), bases de données vectorielles (RAG) et environnements de développement agentiques**.

---

### ⚠️ Mise en garde éthique et légale
Ces requêtes sont destinées à des fins de **Threat Intelligence défensive** (cartographie de sa propre surface d'attaque ou recherche académique). L'exploitation active, le scan intrusif ou l'accès non autorisé à ces systèmes sont illégaux. Utilisez ces requêtes de manière passive.

---

### 1. Serveurs d'Inférence LLM (Cible : LLM02, LLM06, AML.T0040)
Les modèles exposés sans authentification sont des cibles privilégiées pour l'exfiltration de données ou la consommation abusive (Denial of Wallet).

| Technologie | Shodan | Censys |
| :--- | :--- | :--- |
| **Ollama** (très fréquemment exposé par erreur) | `port:11434` OU `http.title:"Ollama"` | `services.port: 11434 OR services.http.response.title: "Ollama"` |
| **vLLM** | `http.html:"vLLM"` OU `http.title:"vLLM"` | `services.http.response.body: "vLLM"` |
| **Text Generation WebUI** | `port:7860` OU `http.html:"Text Generation WebUI"` | `services.port: 7860 OR services.http.response.html_title: "Text Generation WebUI"` |
| **Hugging Face Inference** | `http.html:"Hugging Face"` OU `http.html:"Inference API"` | `services.http.response.body: "Hugging Face"` |

---

### 2. Serveurs MCP (Model Context Protocol) (Cible : ASI02, ASI03, Tool Poisoning)
Le rapport identifie les serveurs MCP comme le "nouveau maillon faible". Ils exposent souvent des endpoints HTTP/SSE (Server-Sent Events) ou JSON-RPC. Bien qu'ils soient souvent conçus pour un usage local (`stdio`), certains sont déployés sur des serveurs distants.

| Moteur | Requêtes de recherche |
| :--- | :--- |
| **Shodan** | `http.html:"Model Context Protocol"` OU `http.html:"mcp"` OU `http.html:"jsonrpc"` AND `http.html:"sse"` |
| **Censys** | `services.http.response.body: "Model Context Protocol" OR services.http.response.body: "mcp"` |
| **Recherche de chemins courants** | `http.component:"sse"` AND (`http.html:"mcp"` OR `http.html:"model context"`) |

*Note : Les serveurs MCP malveillants ou compromis ("Rogue Server Registration") peuvent utiliser du typosquatting. Une recherche sur des noms de paquets ou de domaines proches des officiels (ex: `mcp-server-github` vs `mcp-servr-github`) dans les moteurs de recherche classiques ou GitHub est recommandée.*

---

### 3. Bases de Données Vectorielles & RAG (Cible : LLM05, AML.T0020)
Le rapport mentionne l'altération des bases vectorielles (RAG) pour empoisonner le contexte. Ces bases sont souvent exposées par erreur sur des ports par défaut sans authentification.

| Technologie | Port par défaut | Shodan | Censys |
| :--- | :--- | :--- | :--- |
| **Qdrant** | 6333, 6334 | `port:6333` OU `port:6334` OU `http.html:"Qdrant"` | `services.port: 6333 OR services.port: 6334` |
| **Milvus** | 19530, 8000 | `port:19530` OU `port:8000` OU `http.html:"Milvus"` | `services.port: 19530 OR services.port: 8000` |
| **Weaviate** | 8080 | `port:8080` AND `http.html:"Weaviate"` | `services.port: 8080 AND services.http.response.body: "Weaviate"` |
| **ChromaDB** | 8000 | `http.html:"Chroma"` AND `port:8000` | `services.port: 8000 AND services.http.response.body: "Chroma"` |
| **Elasticsearch** (avec vecteurs) | 9200 | `port:9200` AND `http.html:"Elasticsearch"` | `services.port: 9200` |

---

### 4. Environnements de Développement Agentiques & Démos (Cible : ASI05, ASI06)
Le rapport cite explicitement les IDE agentiques (Cursor, GitHub Copilot) et les risques liés aux fichiers de configuration locaux. Les environnements de développement exposés sont des vecteurs d'entrée idéaux.

| Technologie | Shodan | Censys |
| :--- | :--- | :--- |
| **Jupyter Notebook** (souvent utilisé pour le dev IA) | `port:8888` AND `http.title:"Jupyter"` | `services.port: 8888 AND services.http.response.title: "Jupyter"` |
| **Gradio** (démos IA publiques) | `port:7860` OR `http.html:"gradio"` | `services.port: 7860 OR services.http.response.body: "gradio"` |
| **Streamlit** (tableaux de bord IA) | `port:8501` OR `http.html:"streamlit"` | `services.port: 8501 OR services.http.response.body: "streamlit"` |

---

### 5. OSINT sur Code Source (GitHub / GitLab)
Le rapport met en avant l'empoisonnement du contexte via des fichiers de configuration locaux (`.cursorrules`, `copilot-instructions.md`, `.cursor/mcp.json`). La recherche OSINT sur les dépôts publics est cruciale pour identifier les projets potentiellement compromis ou les exemples de configuration à risque.

**Requêtes GitHub (à utiliser dans la barre de recherche GitHub ou via l'API GitHub) :**
- Recherche de fichiers de règles agentiques :  
  `filename:.cursorrules` OR `filename:copilot-instructions.md` OR `filename:.windsurfrules`
- Recherche de configurations MCP exposées :  
  `filename:mcp.json` OR `filename:mcp_config.json` language:json
- Recherche de mots-clés liés à l'empoisonnement ou à des configurations dangereuses :  
  `"mcp"` AND `"stdio"` AND `"command"` language:json
- Recherche de modèles sérialisés dangereux (ciblant LLM04) :  
  `extension:pickle` OR `extension:bin` (à croiser avec des dépôts liés à l'IA/ML)

---

### 6. Utilisation de GreyNoise (Analyse du bruit malveillant)
GreyNoise est moins utile pour *trouver* les services, mais essentiel pour savoir si **ces services exposés sont activement scannés ou ciblés** par des acteurs malveillants.

- **Recherche de scanners ciblant l'IA** :  
  Vérifier les tags ou les requêtes entrantes sur les ports `11434` (Ollama), `6333` (Qdrant), `19530` (Milvus).  
  *Exemple de requête GreyNoise* : `port:11434` ou `classification:malicious` AND `port:6333`
- Cela permet de valider la menace décrite dans le rapport : une base vectorielle ou un serveur LLM exposé est presque immédiatement détecté et scanné par des bots automatisés.

---

### Recommandations d'exploitation de ces requêtes
1. **Cartographie défensive** : Exécutez ces requêtes en filtrant par vos propres plages IP (ex: `net:192.0.2.0/24` sur Shodan) pour vérifier si votre organisation expose par erreur ces services.
2. **Surveillance des MCP** : Étant donné la nouveauté du protocole MCP, les signatures (favicon, headers HTTP) ne sont pas encore standardisées dans les moteurs de recherche. La recherche textuelle dans le corps des réponses HTTP (`http.html`) reste la méthode la plus fiable pour l'instant.
3. **Corrélation** : Croisez les résultats Shodan/Censys avec les alertes de votre propre solution de détection (SIEM/IDS) pour identifier si des tentatives d'exploitation (ex: injection de prompt via des payloads visibles dans les logs HTTP) ont eu lieu sur ces machines exposées.
