<p align="right"><a href="./README.md">English</a> &nbsp; <strong>Français</strong></p>

<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-fr-mobile.svg">
  <img src="assets/hero-fr.svg" alt="Chaymae El Bahloul. Je construis le chemin entre les données brutes et la décision." width="100%">
</picture>

<p align="center"><a href="#profil">Profil</a> &nbsp;&nbsp; <a href="#pensee">Méthode</a> &nbsp;&nbsp; <a href="#projets">Projets</a> &nbsp;&nbsp; <a href="#ecosysteme">Écosystème</a> &nbsp;&nbsp; <a href="#parcours">Parcours</a> &nbsp;&nbsp; <a href="#cap">Cap</a> &nbsp;&nbsp; <a href="#contacter">Contact</a></p>
<p align="center"><a href="https://chaymae-el-bahloul.github.io"><b>Portfolio interactif</b></a> &nbsp;&nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_FR.pdf"><b>Télécharger le CV (PDF)</b></a> &nbsp;&nbsp; <a href="https://www.linkedin.com/in/chaymae-el-bahloul-831519335"><b>LinkedIn</b></a></p>

<br>

<a name="profil"></a>

## La curiosité, avec la rigueur d’une ingénieure

<img align="right" src="assets/photo.png" alt="Chaymae El Bahloul" width="190">

Je suis Chaymae, étudiante en science des données à El Kelâa des Sraghna, au Maroc. Mon parcours a commencé par les sciences physiques, s’est poursuivi en ingénierie des données avec un DUT, et continue avec un Bachelor en Science des données.

Cet ordre a façonné ma manière de travailler. Je m’intéresse à ce qu’un modèle prédit, et tout autant à la base de données qui le porte, à l’interface qui le présente et à la personne qui doit agir ensuite.

**Je veux construire des systèmes intelligents utiles dans le travail de tous les jours.**

<br clear="all">

<br>

<a name="pensee"></a>

## La décision d’abord, le modèle ensuite

<img src="assets/thinking-fr.svg" alt="Ma méthode : comprendre la décision, structurer les données, construire le logiciel, puis ajouter de l’intelligence là où elle est utile." width="100%">
<br>

<a name="projets"></a>

## Projets choisis

### RC Gestion

<img src="assets/work-rc-fr.svg" alt="RC Gestion" width="100%">

**Problème.** Dans un cabinet comptable, une échéance oubliée (TVA, IS, IR, CNSS) signifie une pénalité. Et si l’application prévenait le retard au lieu de le constater ?

**Solution.** Une plateforme web réalisée pendant mon stage de 2026 : dossiers clients, déclarations fiscales, comptabilité, paie avec bulletins PDF et suivi de création d’entreprise, pour administrateurs, comptables et clients.

**Architecture.** Une interface Streamlit (`app.py`) au-dessus de modules séparés pour les données (`db.py`), les rapports (`pdf_reports.py`) et les modèles (`ai.py`). Random Forest estime le risque de retard, la régression linéaire prévoit le chiffre d’affaires, Isolation Forest signale les montants inhabituels.

**Technologies.** Python, Streamlit, SQLite, pandas, scikit-learn, Plotly, ReportLab, OpenPyXL

**[Voir le dépôt](https://github.com/Chaymae-El-Bahloul/RC-GESTION)**

### Smart Data Pipeline

<img src="assets/work-pipeline-fr.svg" alt="Smart Data Pipeline" width="100%">

**Problème.** Comment un pipeline peut-il s’adapter aux variations des flux tout en restant stable et observable ?

**Solution.** Notre projet de fin d’études du DUT, en équipe de trois : supervision en temps réel de données IoT simulées, avec détection d’anomalies et deux vues, métier et technique.

**Architecture.** Ingestion Kafka, consumer Python, Isolation Forest, tableau de bord Streamlit, Prometheus et Grafana. Un seuil de température enregistre si Pandas ou Spark doit traiter chaque message. Dans le prototype actuel, l’exécution Spark n’est pas encore branchée au flux.

**Technologies.** Python, Kafka, pandas, scikit-learn, Streamlit, Prometheus, Grafana, Docker Compose

**[Voir le dépôt](https://github.com/Samah-boudallaa/smart-data-pipeline)**

### GraphGen

<img src="assets/work-graphgen-fr.svg" alt="GraphGen" width="100%">

**Problème.** Un premier regard sur un fichier de données demande souvent du code ou un outil lourd.

**Solution.** Un projet en binôme : importer un fichier CSV ou Excel, vérifier sa qualité (valeurs manquantes, doublons, corrélations) et créer des graphiques interactifs.

**Architecture.** Routes Flask, couche d’analyse séparée et gabarits Jinja, avec 12 tests pytest, une CI GitHub Actions et un conteneur Docker non-root. Les fichiers importés sont supprimés après 24 h.

**Technologies.** Python, Flask, pandas, Plotly, Docker, GitHub Actions

**[Voir le dépôt](https://github.com/Chaymae-El-Bahloul/GraphGen)**

### Dashboard Supermarché

<img src="assets/work-sales-fr.svg" alt="Dashboard Supermarché" width="100%">

**Problème.** Des milliers de tickets, et aucune réponse claire : où gagne-t-on, quand vend-on, qui achète ?

**Solution.** Un tableau de bord interactif réalisé pour un cours de visualisation : six filtres actualisent quatre indicateurs et tous les graphiques.

**Architecture.** Les ventes sont filtrées avec pandas puis tracées avec Plotly dans une application Streamlit, en neuf types de graphiques.

**Technologies.** Streamlit, Plotly, pandas

**[Voir le dépôt](https://github.com/Chaymae-El-Bahloul/dashboard-supermarche)**

### Également réalisés

**[Gestion des congés](https://github.com/Chaymae-El-Bahloul/Gestion-Conges)** remplace un circuit papier à la Commune d’El Kelâa des Sraghna (stage de 2025). La demande passe de l’employé aux RH puis au directeur, les jours ouvrés et les soldes sont calculés automatiquement, et l’interface est en français et en arabe. *Flask, SQLAlchemy, SQLite.*

**[AI ChatBot](https://github.com/Chaymae-El-Bahloul/AI-chatbot)** répond dans la langue de l’utilisateur, darija comprise, accepte messages vocaux et fichiers, et conserve l’historique. Les interfaces web et terminal partagent le même cœur. *Python, Gemini API, Streamlit, SQLite.*

**[stadium_db](https://github.com/Chaymae-El-Bahloul/stadium_db)** est une application de bureau de gestion d’étudiants, réalisée à cinq pour un module de programmation C. *C, GTK+ 3, MySQL.*

[Tous les dépôts](https://github.com/Chaymae-El-Bahloul?tab=repositories)

<br>

<a name="ecosysteme"></a>

## Écosystème technique

Chaque point relie un outil à un projet où je l’ai utilisé.

<img src="assets/ecosystem-fr.svg" alt="Carte des outils par projet : Python, C, SQL, pandas, Kafka, scikit-learn, Gemini API, Streamlit, Flask, Plotly, Docker, Prometheus, Grafana, pytest" width="100%">

**Aussi dans ma boîte à outils :** R, JavaScript, PHP, HTML/CSS, Oracle SQL Developer, entrepôts de données, Hadoop, Spark, Power BI, data mining, Git, Ubuntu, WSL, VirtualBox, VS Code.

<br>

<a name="parcours"></a>

## Parcours académique et professionnel

<img src="assets/journey-fr.svg" alt="2023-2024 Baccalauréat ; 2024-2026 DUT Ingénierie des données ; stages en 2025 et 2026 ; 2026-2027 Bachelor Science des données ; stage de fin d’études recherché en 2027." width="100%">

### Certifications

- **Career Essentials in Generative AI**, Microsoft et LinkedIn Learning
- **Learning Microsoft 365 Copilot**, LinkedIn Learning
- **Master Series 4.0 : Smart Factories, Hypermanufacturing & Beyond**, ONUDI et ADD Maroc, attestation de participation, 2025 ([voir](certificates/attestation-unido-add.pdf))

**Langues :** arabe (maternelle), français (professionnel), anglais.

<br>

<a name="cap"></a>

## Mon cap

Je cherche un **stage de fin d’études (PFE) en 2027** pour contribuer dans l’une de ces directions et apprendre auprès d’équipes qui livrent.

**Ingénierie des données.** Des pipelines fiables, observables et prêts à grandir.

**Science des données et machine learning.** Des modèles liés à une décision réelle, évalués honnêtement.

**Intelligence artificielle et deep learning.** Le domaine que je veux approfondir ensuite.


### Ce profil a son propre pipeline de données

<img src="assets/pipeline-fr.svg" alt="Pipeline quotidien : API GitHub, transformation Python, mise à jour du README" width="100%">

<details>
<summary>Journal de la dernière exécution</summary>

<!--PIPELINE:START-->
```text
$ ./pipeline --status

[  OK  ] extraction ............ 8 dépôts, 17 appels API
[  OK  ] transformation ........ 8 langages, 11 commits sur 30 jours
[  OK  ] chargement ............ assets/pipeline-fr.svg, data/history.csv
[ INFO ] dernière exécution .... 2026-12-30 04:52 UTC (run #40)
```
<!--PIPELINE:END-->

</details>

<br>

<a name="contacter"></a>

## Échangeons

<img src="assets/closing-fr.svg" alt="Les données sont mon point de départ. L’impact est ma destination." width="100%">

<p align="center"><a href="mailto:c.elbahloul2898@uca.ac.ma"><b>c.elbahloul2898@uca.ac.ma</b></a></p>
<p align="center"><a href="https://www.linkedin.com/in/chaymae-el-bahloul-831519335">LinkedIn</a> &nbsp;&nbsp; <a href="https://chaymae-el-bahloul.github.io">Portfolio</a> &nbsp;&nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_FR.pdf">CV en français</a></p>
<p align="center"><a href="./README.md">English</a> &nbsp; <strong>Français</strong></p>
