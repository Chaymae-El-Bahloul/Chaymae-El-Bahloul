<p align="right"><a href="./README.md">English</a> &nbsp;/&nbsp; Français</p>

<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-fr-mobile.svg">
  <img src="assets/hero-fr.svg" width="100%" alt="Chaymae El Bahloul. J’ajuste les courbes. Pas aux cases.">
</picture>

<p align="center"><a href="#story">Histoire</a> &nbsp;&nbsp; <a href="#method">Méthode</a> &nbsp;&nbsp; <a href="#work">Projets</a> &nbsp;&nbsp; <a href="#ecosystem">Écosystème</a> &nbsp;&nbsp; <a href="#journey">Parcours</a> &nbsp;&nbsp; <a href="#contact">Contact</a><br><a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_FR.pdf">Curriculum vitae (PDF)</a></p>

<a name="story"></a>

## L’histoire

<img align="right" src="assets/photo.png" alt="Chaymae El Bahloul" width="180">

**Je suis Chaymae. J’ai appris comment la donnée circule avant de chercher ce qu’elle raconte. J’apprends maintenant à lui poser de meilleures questions.**

Mon point de départ, c’est la tuyauterie, au meilleur sens du terme : un DUT en Ingénierie des Données, où la donnée doit arriver, être bien stockée et rester fiable quand quelque chose change. J’y ai appris qu’un brillant modèle posé sur un pipeline fragile reste fragile.

La Data Science est la suite, avec un Bachelor en cours. Je veux comprendre ce que disent les motifs, jusqu’où se fier à une prédiction et quelle décision elle permet.

Mon projet de fin d’études de DUT, nous l’avons construit à trois, trois femmes autour d’une même architecture. La rigueur technique et la féminité ne sont pas pour moi deux choses à équilibrer. Elles sont arrivées dans la même personne.

<br clear="all">

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="method"></a>

## Ma façon de penser

| Je demande | Parce que |
| :-- | :-- |
| Quelle décision cela va-t-il servir ? | Un graphique dont personne ne fait rien est un décor. |
| D’où vient la donnée ? | La qualité se joue bien avant la modélisation. |
| Quel est le modèle honnête le plus simple ? | Ce que je ne sais pas expliquer, je ne sais pas le défendre. |
| Quelqu’un d’autre peut-il l’exécuter ? | Tests, conteneurs et README clair font partie du travail. |

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="work"></a>

## Projets choisis

### RC Gestion

<p align="center"><img src="assets/case-rc-fr.svg" alt="RC Gestion" width="100%"></p>

**Le problème.** Un cabinet comptable suit des dossiers clients, des déclarations fiscales, la comptabilité, la paie et des créations d’entreprises, et un retard coûte cher.

**L’idée.** Utiliser les données du cabinet pour signaler le risque avant l’échéance.

**La solution.** Une application web à trois rôles (administrateur, comptable, client), avec alertes, bulletins de paie, fiches clients et rapports PDF automatiques.

**Ma contribution.** Développée pendant mon stage chez RC Gestion (avril à juin 2026) : architecture en couches, calcul de la paie, bulletins et accès par rôle.

**Mise en œuvre.** Interface, logique métier, rapports et IA séparés en modules. Random Forest pour le risque de retard, régression linéaire pour le chiffre d’affaires du mois suivant, Isolation Forest pour les montants suspects.

**Technologies.** Python, Streamlit, SQLite, scikit-learn

**Dépôt.** [RC-GESTION](https://github.com/Chaymae-El-Bahloul/RC-GESTION)


### Smart Data Pipeline

<p align="center"><img src="assets/case-pipeline-fr.svg" alt="Smart Data Pipeline" width="100%"></p>

**Le problème.** Les flux de capteurs n’arrivent pas à volume constant : un seul moteur de traitement n’est pas toujours le bon.

**L’idée.** Laisser le pipeline adapter son moteur à la charge.

**La solution.** Des événements IoT simulés traversent Kafka jusqu’à un consommateur qui les traite avec Pandas ou Spark, signale les anomalies et alimente un tableau de bord supervisé.

**Ma contribution.** Co-autrice, dans une équipe de trois avec Samah Boudallaa et Khadija El Basri. Projet de fin d’études du DUT.

**Mise en œuvre.** Architecture événementielle lancée avec Docker Compose, Isolation Forest pour les anomalies, Prometheus et Grafana pour la supervision.

**Technologies.** Python, Kafka, Spark, pandas, Streamlit, Docker, Prometheus, Grafana

**Dépôt.** [smart-data-pipeline-pfe](https://github.com/Samah-boudallaa/smart-data-pipeline-pfe) · [smart-data-pipeline](https://github.com/Samah-boudallaa/smart-data-pipeline)


### GraphGen

<p align="center"><img src="assets/case-graphgen-fr.svg" alt="GraphGen" width="100%"></p>

**Le problème.** Jeter un premier regard sur un fichier demande souvent du code ou un outil lourd.

**L’idée.** Faire de l’exploration un simple dépôt de fichier.

**La solution.** Importer un CSV ou un Excel, lire valeurs manquantes, doublons et corrélations, créer six types de graphiques interactifs et les exporter en HTML.

**Ma contribution.** Co-autrice, en binôme avec Samah Boudallaa.

**Mise en œuvre.** Détection automatique du séparateur, de l’encodage et de la ligne d’en-tête Excel ; 12 tests pytest, ruff, GitHub Actions et Docker.

**Technologies.** Python, Flask, pandas, Plotly, Docker

**Dépôt.** [GraphGen](https://github.com/Chaymae-El-Bahloul/GraphGen)


| Aussi réalisés | Ce que fait le projet | Outils |
| :-- | :-- | :-- |
| [Supermarket Dashboard](https://github.com/Chaymae-El-Bahloul/dashboard-supermarche) | 6 filtres, 4 indicateurs, 9 types de visualisations | Streamlit, Plotly, pandas |
| [AI ChatBot](https://github.com/Chaymae-El-Bahloul/AI-chatbot) | Assistant multilingue sur l’API Gemini | Python |
| [stadium_db](https://github.com/Chaymae-El-Bahloul/stadium_db) | Gestion d’étudiants sur ordinateur, équipe de cinq | C, GTK+ 3, MySQL |

[Tous les dépôts](https://github.com/Chaymae-El-Bahloul?tab=repositories)

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="ecosystem"></a>

## Écosystème technique

<p align="center"><img src="assets/ecosystem-fr.svg" alt="Écosystème technique" width="100%"></p>

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="journey"></a>

## Parcours académique

<p align="center"><img src="assets/journey-fr.svg" alt="Parcours académique" width="100%"></p>

<a name="experience"></a>

## Expérience

### RC Gestion, stagiaire logiciel et IA
Avril à juin 2026. Réalisation de l’application de gestion du cabinet présentée plus haut, de la couche de données aux écrans de chaque rôle.

### Commune d’El Kelâa des Sraghna, stagiaire
Juin à juillet 2025. Réalisation d’une [application de gestion des congés](https://github.com/Chaymae-El-Bahloul/Gestion-Conges) : employés, demandes et validation hiérarchique, en français et en arabe. Flask, SQLAlchemy, SQLite.

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="certifications"></a>

## Certifications

| Certification | Délivrée par | Contenu |
| :-- | :-- | :-- |
| *Career Essentials in Generative AI* | Microsoft et LinkedIn Learning | Fondamentaux, prompts, usage responsable |
| *Learning Microsoft 365 Copilot* | LinkedIn Learning | Copilot dans Microsoft 365 |
| [*Master Series 4.0: Smart Factories, Hypermanufacturing & Beyond*](certificates/attestation-unido-add.pdf) | ONUDI et ADD Maroc | Webinaires Industrie 4.0, participation, 2025 |

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="direction"></a>

## Mon cap

Je cherche un **stage de fin d’études (PFE) en 2027** en data science, data engineering ou IA, dans une équipe où les modèles doivent fonctionner hors du notebook. La suite : approfondir le machine learning, le deep learning et l’intégration de modèles dans des pipelines fiables.

Langues : arabe (maternelle), français et anglais (professionnels). Basée à El Kelâa des Sraghna, Maroc.

<details>
<summary>Ce profil fait tourner son propre petit pipeline de données</summary>
<br>

<p align="center"><img src="assets/pipeline-fr.svg" alt="Ce profil fait tourner son propre petit pipeline de données" width="100%"></p>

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

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="contact"></a>

## Parlons-en

<p align="center"><img src="assets/closing-fr.svg" alt="Apportez-moi la question mal rangée." width="100%"></p>

<p align="center"><b>Apportez-moi la question mal rangée.</b><br><br><a href="mailto:c.elbahloul2898@uca.ac.ma">E-mail</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/chaymae-el-bahloul">LinkedIn</a> &nbsp;·&nbsp; <a href="https://chaymae-el-bahloul.github.io">Portfolio</a> &nbsp;·&nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_FR.pdf">Télécharger mon CV</a></p>
