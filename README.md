## Méthodologie & Périmètre de Veille

Cette veille technique est structurée autour d'une routine quotidienne de **30 minutes** visant à surveiller les menaces actives, suivre les évolutions d'architecture réseau/système et maintenir une culture générale sur l'ingénierie logicielle et l'IA.

### 1. Piliers thématiques et répartition du temps

* **Cybersécurité (45 % — ~13 min/jour)**
  * *Focus :* Vulnérabilités critiques (CVE) sur les systèmes et équipements réseau, techniques d'attaque courantes (Active Directory, Web, Infrastructure), durcissement (*hardening*), détection et retours techniques sur les cyberattaques majeures visant les grandes entreprises.
* **Réseau, Cloud & Automatisation (30 % — ~10 min/jour)**
  * *Focus :* Modèle OSI et pile TCP/IP, protocoles fondamentaux (BGP, DNS, TLS, IPv6), sécurité réseau (pare-feu, VPN, segmentation), architecture Cloud/Conteneurs (Linux, Docker/Kubernetes) et automatisation d'infrastructure (Python, scripting, CI/CD).
* **Tech Générale : IA, Dev & Logiciel (25 % — ~7 min/jour)**
  * *Focus :* Évolutions de l'IA appliquée à l'ingénierie et la sécurité, outils de développement, mises à jour majeures des systèmes et logiciels.

### 2. Règles d'exclusion (Filtrage du bruit)
Sont systématiquement écartés du flux de lecture :
* Les actualités commerciales, communiqués marketing et levées de fonds.
* Les faits divers sans analyse technique exploitable.
* Les polémiques ou guerres d'ego entre dirigeants de la tech.
* Les gadgets grand public et l'actualité télécoms grand public.

### 3. Grille de qualification et livrables

| Niveau | Critères de déclenchement | Action associée |
| :--- | :--- | :--- |
| **Niveau 1 : Critique / Majeur** | Faille activement exploitée, score CVSS élevé sur une technologie clé, nouvelle technique d'attaque/défense ou changement d'architecture majeur. | Rédaction d'une **fiche d'analyse structurée** (contexte, vecteur/mécanisme, impact, remédiation). |
| **Niveau 2 : Approfondissement** | Évolution protocolaire, nouvel outil d'automatisation, avancée IA/dev pertinente ou attaque d'entreprise riche en enseignements. | Mise en réserve pour la **synthèse hebdomadaire** ou réalisation d'un **livrable pratique**. |
| **Niveau 3 : Hors périmètre** | Sujet correspondant aux critères d'exclusion ou sans valeur technique directe. | Ignoré immédiatement. |

### 4. Engagement de production
* **Rythme d'analyse :** 2 fiches techniques documentées par semaine.
* **Livrable pratique hebdomadaire :** 1 réalisation concrète en environnement de lab isolé (script d'automatisation ou de vérification, règle de durcissement système/réseau, ou POC technique).