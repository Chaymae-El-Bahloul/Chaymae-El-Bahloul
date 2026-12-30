<p align="right"><a href="./README.md">English</a> &nbsp; <b>Français</b></p>

<img src="./assets/hero-fr.svg" width="100%" alt="Chaymae El Bahloul. De la donnée brute à la décision raisonnée.">

<p align="center"><a href="#story">Histoire</a> &nbsp; <a href="#work">Projets</a> &nbsp; <a href="#stack">Écosystème</a> &nbsp; <a href="#path">Parcours</a> &nbsp; <a href="#next">La suite</a> &nbsp; <a href="#contact">Contact</a></p>

Étudiante en Data Science, je suis arrivée dans ce domaine par l’ingénierie des données. Avant de demander ce qu’un modèle prédit, je demande d’où viennent ses données, si le système qui l’entoure tiendra, et qui utilisera la réponse.

<a name="story"></a>

## Mon histoire

<img src="./assets/photo.png" align="right" width="170" alt="Chaymae El Bahloul">

Mon parcours commence par les Sciences Physiques, qui m’ont appris à éprouver une explication avant d’y croire. Le DUT en Ingénierie des Données m’a ensuite montré tout ce qui précède une analyse : collecter, stocker, nettoyer et faire circuler les données.

La Licence en Data Science est la couche suivante. Après avoir construit les canaux, je veux bien mieux raisonner sur ce qui y circule : statistiques, machine learning, deep learning.

L’IA m’intéresse surtout là où elle doit mériter sa place. Combiner texte et image détecte-t-il vraiment mieux la désinformation ? Une stratégie d’audit élaborée bat-elle vraiment une simple ? J’aime les questions qu’une expérience peut trancher, même quand la réponse n’est pas celle que j’espérais.

Je veux devenir une data scientist capable de mener un problème d’une source désordonnée à un outil réellement utilisé, et de dire clairement jusqu’où l’on peut se fier au résultat.

<a name="mindset"></a>

## Ma façon de penser

<img src="./assets/mindset-fr.svg" width="100%" alt="Quatre couches : comprendre les données, construire des systèmes fiables, ajouter de l’intelligence, rendre utile.">

<a name="work"></a>

## Mes projets parlent

<img src="./assets/blastradius-fr.svg" width="100%" alt="BlastRadius+ : risque des dépendances npm. Protection en aval avec 5 % d’audit : popularité 87,2 %, centralité 83,7 %, risque pondéré 81,0 %, aléatoire 6,6 %.">

**Le problème.** Une faille dans un paquet npm peut toucher des projets qui ne le citent jamais, et personne ne peut tout auditer.

**L’idée.** Traiter les dépendances comme un graphe et comparer quatre stratégies d’audit à budget égal.

**La solution.** Simulation Monte Carlo de la propagation d’une compromission et de son correctif, avec une API et une interface web. Équipe de trois, module Big Data, d’octobre 2026 à janvier 2027, en cours.

**Ma contribution.** Backend et interface : l’API FastAPI, l’interface web, les visualisations et l’intégration. Je relis aussi la partie graphe.

**Approche.** PageRank pour la position dans le graphe, cascades répétées 500 fois avec une graine fixée, intervalles bootstrap à 95 %.

**Technologies.** Python, Polars, Parquet, scikit-learn, FastAPI, Vite, Sigma.js

**Choix d’ingénierie.** Les résultats sont donnés avec leur incertitude. Les trois stratégies informées battent nettement le hasard, mais leurs intervalles se chevauchent : notre hypothèse d’une victoire du risque pondéré n’est **pas confirmée**.

**[Explorer le dépôt: BlastRadius+](https://github.com/Chaymae-El-Bahloul/BlastRadius-Plus)**

<br>

<img src="./assets/fakeshield-fr.svg" width="100%" alt="FakeShield AI : fusion texte et image. Macro-F1 préliminaire : image 0,805, texte 0,837, fusion 0,884.">

**Le problème.** Un titre et une photo peuvent être authentiques et tromper une fois réunis.

**L’idée.** Lire les deux, puis mesurer si cela aide réellement.

**La solution.** Un prototype de recherche avec explications et une interface Streamlit de sept pages. Il détecte des motifs appris ; ce n’est pas un vérificateur de faits.

**Ma contribution.** Mon projet personnel, du chargement des données à l’entraînement, l’évaluation et l’interface.

**Approche.** Encodeurs BERT et ResNet50, trois stratégies de fusion, découpage stratifié 70/15/15 de Fakeddit avec graine fixée.

**Technologies.** Python, PyTorch, BERT, ResNet50, Streamlit, GitHub Actions

**Choix d’ingénierie.** Les deux références à une seule modalité passent d’abord. Après avoir trouvé des images vides dans les données, je les ai filtrées et marqué les premiers chiffres comme préliminaires jusqu’à la réexécution.

**[Explorer le dépôt: FakeShield AI](https://github.com/Chaymae-El-Bahloul/FakeShield-AI)**

<br>

<img src="./assets/rcgestion-fr.svg" width="100%" alt="RC Gestion : trois modèles pour le risque de retard, la prévision du chiffre d’affaires et les montants inhabituels.">

**Le problème.** Dans un cabinet comptable, une échéance fiscale manquée coûte une pénalité.

**L’idée.** Passer du constat des retards à leur anticipation.

**La solution.** Une application web : dossiers clients, déclarations, comptabilité simplifiée, paie, création d’entreprise et rapports PDF.

**Ma contribution.** Je l’ai conçue et développée pendant mon stage (avril à juin 2026).

**Approche.** Interface, logique métier, rapports et modèles séparés en modules.

**Technologies.** Python, Streamlit, SQLite, scikit-learn

**Choix d’ingénierie.** Trois rôles, chaque client n’accédant qu’à ses données. Chaque modèle répond à une question précise.
```mermaid
flowchart LR
    U["Admin, comptable, client"] --> A[app.py]
    A --> D[db.py] --> S[(SQLite)]
    A --> P[pdf_reports.py]
    A --> I[ai.py] --> D
```


**[Explorer le dépôt: RC Gestion](https://github.com/Chaymae-El-Bahloul/RC-GESTION)**

<br>

<img src="./assets/pipeline-fr.svg" width="100%" alt="Smart Data Pipeline : des mesures IoT simulées passent par Kafka vers Pandas ou Spark, puis la détection d’anomalies.">

**Le problème.** Un flux de données ne demande pas toujours la même puissance de traitement.

**L’idée.** Laisser le pipeline choisir son moteur.

**La solution.** Une plateforme de streaming pour des données IoT simulées, avec détection d’anomalies et deux niveaux de supervision.

**Ma contribution.** Co-auteure dans une équipe de trois ; notre projet de fin de DUT, soutenu en juin 2026.

**Approche.** Ingestion Kafka, traitement Pandas ou Spark, Isolation Forest, conteneurs avec Docker Compose.

**Technologies.** Python, Kafka, Spark, Docker, Streamlit, Prometheus, Grafana

**Choix d’ingénierie.** La bascule repose sur un seuil simple appliqué à la mesure reçue : facile à expliquer et à observer, à la place d’une vraie adaptation à la charge. Tests en local, pas sur un cluster.

**[Explorer le dépôt: Smart Data Pipeline](https://github.com/Samah-boudallaa/smart-data-pipeline)**

### Également réalisés

| Projet | Ce qu’il fait | Réalisé avec |
|---|---|---|
| [GraphGen](https://github.com/Chaymae-El-Bahloul/GraphGen) | Transforme un fichier CSV ou Excel en analyse exploratoire et graphiques, avec tests et CI. En binôme. | Flask, pandas, Plotly, Docker |
| [Tableau de bord supermarché](https://github.com/Chaymae-El-Bahloul/dashboard-supermarche) | Six filtres et neuf visualisations pour interroger les ventes. | Streamlit, Plotly |
| [Gestion des congés](https://github.com/Chaymae-El-Bahloul/Gestion-Conges) | Validation RH puis Directeur pour une commune. Stage. | Flask, SQLAlchemy |
| [AI ChatBot](https://github.com/Chaymae-El-Bahloul/AI-chatbot) | Assistant multilingue : voix, fichiers, historique et modèles de secours. | Gemini API, Streamlit, SQLite |
| [stadium_db](https://github.com/Chaymae-El-Bahloul/stadium_db) | Gestion d’étudiants sur bureau. Projet d’équipe. | C, GTK+ 3, MySQL |

<a name="stack"></a>

## Écosystème technique

<img src="./assets/ecosystem-fr.svg" width="100%" alt="Écosystème technique en sept domaines, distinguant les projets des cours.">

<a name="path"></a>

## Parcours académique

<img src="./assets/journey-fr.svg" width="100%" alt="Parcours de 2023 à 2027.">

<a name="learning"></a>

## Certifications et apprentissage continu

| Certification | Délivrée par | Ce qu’elle m’apporte |
|---|---|---|
| Master Series 4.0: Smart Factories, Hypermanufacturing & Beyond ([attestation](./certificates/attestation-unido-add.pdf)) | UNIDO, ADD | Industrie 4.0 et transformation digitale, juin à septembre 2025 |
| Career Essentials in Generative AI | Microsoft, LinkedIn Learning | Bases de l’IA générative et usage responsable |
| Learning Microsoft 365 Copilot | LinkedIn Learning | L’assistance IA au quotidien |

<a name="next"></a>

## La suite

| Cap | La prochaine étape concrète |
|---|---|
| Démarche de recherche | Relancer FakeShield sur les données filtrées avec plusieurs graines, puis le tester sur un second jeu de données |
| Deep learning | Explorer CLIP, puis les contenus en arabe et en darija |
| Data engineering | Terminer BlastRadius+ en équipe et approfondir le traitement distribué |
| Métier | Un stage de fin d’études (PFE) en 2027 : ingénierie des données, IA, développement logiciel |

<a name="contact"></a>

## Contact

<img src="./assets/closing-fr.svg" width="100%" alt="D’abord une bonne question. Puis de quoi y répondre.">

Si votre équipe a une question à laquelle les données pourraient répondre, ou un système à construire pour y parvenir, parlons-en.

<p align="center"><a href="mailto:c.elbahloul2898@uca.ac.ma">E-mail</a> &nbsp; <a href="https://www.linkedin.com/in/chaymae-el-bahloul">LinkedIn</a> &nbsp; <a href="https://chaymae-el-bahloul.github.io">Portfolio</a> &nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_FR.pdf">CV (PDF)</a></p>

<p align="center"><sub>Arabe (langue maternelle), français, anglais et notions d’espagnol.</sub></p>

<p align="right"><a href="./README.md">English</a> &nbsp; <b>Français</b></p>
