<p align="right">English &nbsp;/&nbsp; <a href="./README.fr.md">Français</a></p>

<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-en-mobile.svg">
  <img src="assets/hero-en.svg" width="100%" alt="Chaymae El Bahloul. I fit the curve. Not the mould.">
</picture>

<p align="center"><a href="#story">Story</a> &nbsp;&nbsp; <a href="#method">Method</a> &nbsp;&nbsp; <a href="#work">Work</a> &nbsp;&nbsp; <a href="#ecosystem">Ecosystem</a> &nbsp;&nbsp; <a href="#journey">Journey</a> &nbsp;&nbsp; <a href="#contact">Contact</a><br><a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_EN.pdf">Curriculum vitae (PDF)</a></p>

<a name="story"></a>

## The story

<img align="right" src="assets/photo.png" alt="Chaymae El Bahloul" width="180">

**I’m Chaymae. I learned how data moves before asking what it can tell us. Now I’m learning to ask it better questions.**

My starting point was plumbing, in the best sense: a DUT in Data Engineering, where data has to arrive, be stored properly and stay reliable when something changes. It taught me that a brilliant model on top of a fragile pipeline is still fragile.

Data Science is where I went next, with a Bachelor now in progress. I want to know what the patterns mean, how far a prediction can be trusted, and what someone can decide with it.

My final-year DUT project was built by three of us, three women sharing one architecture. I don’t think of technical rigour and femininity as two sides to balance. They arrived in the same person.

<br clear="all">

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="method"></a>

## How I think

| I ask | Because |
| :-- | :-- |
| What decision will this serve? | A chart nobody acts on is decoration. |
| Where does the data come from? | Quality is decided long before modelling. |
| What is the simplest honest model? | If I can’t explain it, I can’t defend it. |
| Can someone else run it? | Tests, containers and a clear README are part of the work. |

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="work"></a>

## Selected work

### RC Gestion

<p align="center"><img src="assets/case-rc-en.svg" alt="RC Gestion" width="100%"></p>

**The problem.** An accounting firm has to follow client files, tax filings, bookkeeping, payroll and company creation, and a late filing is costly.

**The idea.** Use the firm’s records to flag risk before a deadline is missed.

**The solution.** A web application with three roles (administrator, accountant, client), alerts, and automatic payslips, client sheets and PDF reports.

**My contribution.** Developed during my internship at RC Gestion (April to June 2026): layered architecture, payroll calculation, payslips and role-based access.

**Implementation.** Interface, business logic, reporting and AI kept in separate modules. Random Forest for delay risk, linear regression for next month’s revenue, Isolation Forest for unusual declared amounts.

**Built with.** Python, Streamlit, SQLite, scikit-learn

**Repository.** [RC-GESTION](https://github.com/Chaymae-El-Bahloul/RC-GESTION)


### Smart Data Pipeline

<p align="center"><img src="assets/case-pipeline-en.svg" alt="Smart Data Pipeline" width="100%"></p>

**The problem.** Sensor streams do not arrive at a constant volume, so one processing engine is not always the right one.

**The idea.** Let the pipeline adapt its engine to the workload.

**The solution.** Simulated IoT events flow through Kafka to a consumer that processes them with Pandas or Spark, flags anomalies and feeds a monitored dashboard.

**My contribution.** Co-author, in a team of three with Samah Boudallaa and Khadija El Basri. DUT final-year project.

**Implementation.** Event-driven architecture run with Docker Compose, Isolation Forest for anomaly detection, Prometheus and Grafana for monitoring.

**Built with.** Python, Kafka, Spark, pandas, Streamlit, Docker, Prometheus, Grafana

**Repository.** [smart-data-pipeline-pfe](https://github.com/Samah-boudallaa/smart-data-pipeline-pfe) · [smart-data-pipeline](https://github.com/Samah-boudallaa/smart-data-pipeline)


### GraphGen

<p align="center"><img src="assets/case-graphgen-en.svg" alt="GraphGen" width="100%"></p>

**The problem.** A first look at a data file usually means writing code or opening a heavy tool.

**The idea.** Make exploration a matter of dropping in a file.

**The solution.** Upload CSV or Excel, read missing values, duplicates and correlations, build six kinds of interactive chart and export them as HTML.

**My contribution.** Co-author, in a pair with Samah Boudallaa.

**Implementation.** Automatic detection of separator, encoding and Excel header row; 12 pytest tests, ruff, GitHub Actions and Docker.

**Built with.** Python, Flask, pandas, Plotly, Docker

**Repository.** [GraphGen](https://github.com/Chaymae-El-Bahloul/GraphGen)


| Also built | What it does | Tools |
| :-- | :-- | :-- |
| [Supermarket Dashboard](https://github.com/Chaymae-El-Bahloul/dashboard-supermarche) | 6 filters, 4 indicators, 9 kinds of visualisation | Streamlit, Plotly, pandas |
| [AI ChatBot](https://github.com/Chaymae-El-Bahloul/AI-chatbot) | Multilingual assistant on the Gemini API | Python |
| [stadium_db](https://github.com/Chaymae-El-Bahloul/stadium_db) | Desktop student management, team of five | C, GTK+ 3, MySQL |

[All repositories](https://github.com/Chaymae-El-Bahloul?tab=repositories)

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="ecosystem"></a>

## Technical ecosystem

<p align="center"><img src="assets/ecosystem-en.svg" alt="Technical ecosystem" width="100%"></p>

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="journey"></a>

## Academic journey

<p align="center"><img src="assets/journey-en.svg" alt="Academic journey" width="100%"></p>

<a name="experience"></a>

## Experience

### RC Gestion, software and AI intern
April to June 2026. Built the firm’s management application described above, from the data layer to the screens each role uses.

### Municipality of El Kelâa des Sraghna, intern
June to July 2025. Built a [leave management application](https://github.com/Chaymae-El-Bahloul/Gestion-Conges): employee records, requests and hierarchical approval, in French and Arabic. Flask, SQLAlchemy, SQLite.

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="certifications"></a>

## Certifications

| Certification | Issued by | Focus |
| :-- | :-- | :-- |
| *Career Essentials in Generative AI* | Microsoft and LinkedIn Learning | Fundamentals, prompting, responsible use |
| *Learning Microsoft 365 Copilot* | LinkedIn Learning | Copilot across Microsoft 365 |
| [*Master Series 4.0: Smart Factories, Hypermanufacturing & Beyond*](certificates/attestation-unido-add.pdf) | UNIDO and ADD Morocco | Industry 4.0 webinar series, participation, 2025 |

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="direction"></a>

## Where I’m heading

I’m looking for a **final-year internship (PFE) in 2027** in data science, data engineering or AI, in a team where models have to work outside the notebook. Next on my list: deeper machine learning, deep learning, and bringing models into reliable pipelines.

Languages: Arabic (native), French and English (professional). Based in El Kelâa des Sraghna, Morocco.

<details>
<summary>This profile runs its own small data pipeline</summary>
<br>

<p align="center"><img src="assets/pipeline-en.svg" alt="This profile runs its own small data pipeline" width="100%"></p>

<!--PIPELINE:START-->
```text
$ ./pipeline --status

[  OK  ] extract ...... 8 repositories, 17 API calls
[  OK  ] transform .... 8 languages, 11 commits in 30 days
[  OK  ] load ......... assets/pipeline-en.svg, data/history.csv
[ INFO ] last run ..... 2026-12-30 04:52 UTC (run #40)
```
<!--PIPELINE:END-->

</details>

<p align="center"><img src="assets/rule.svg" alt="" width="100%"></p>

<a name="contact"></a>

## Let’s talk

<p align="center"><img src="assets/closing-en.svg" alt="Bring me the messy question." width="100%"></p>

<p align="center"><b>Bring me the messy question.</b><br><br><a href="mailto:c.elbahloul2898@uca.ac.ma">Email</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/chaymae-el-bahloul">LinkedIn</a> &nbsp;·&nbsp; <a href="https://chaymae-el-bahloul.github.io">Portfolio</a> &nbsp;·&nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_EN.pdf">Download my CV</a></p>
