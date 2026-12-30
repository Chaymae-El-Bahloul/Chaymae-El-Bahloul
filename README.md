<p align="right"><strong>English</strong> &nbsp; <a href="./README.fr.md">Français</a></p>

<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-en-mobile.svg">
  <img src="assets/hero-en.svg" alt="Chaymae El Bahloul. I engineer the path from raw data to intelligent decisions." width="100%">
</picture>

<p align="center"><a href="#about">About</a> &nbsp;&nbsp; <a href="#thinking">Thinking</a> &nbsp;&nbsp; <a href="#work">Selected work</a> &nbsp;&nbsp; <a href="#ecosystem">Ecosystem</a> &nbsp;&nbsp; <a href="#journey">Journey</a> &nbsp;&nbsp; <a href="#direction">Direction</a> &nbsp;&nbsp; <a href="#contact">Contact</a></p>
<p align="center"><a href="https://chaymae-el-bahloul.github.io"><b>Interactive portfolio</b></a> &nbsp;&nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_EN.pdf"><b>Download CV (PDF)</b></a> &nbsp;&nbsp; <a href="https://www.linkedin.com/in/chaymae-el-bahloul-831519335"><b>LinkedIn</b></a></p>

<br>

<a name="about"></a>

## Curiosity, with an engineer’s discipline

<img align="right" src="assets/photo.png" alt="Chaymae El Bahloul" width="190">

I’m Chaymae, a Data Science student in El Kelâa des Sraghna, Morocco. My path started in physical sciences, moved into data engineering with a DUT, and continues with a Bachelor in Data Science.

That order shaped how I work. I care about what a model predicts, and just as much about the database underneath it, the interface in front of it and the person who has to act on the answer.

**I want to build intelligent systems that are useful on an ordinary working day.**

<br clear="all">

<br>

<a name="thinking"></a>

## A decision first, a model second

<img src="assets/thinking-en.svg" alt="My method: understand the decision, structure the data, build the software, then add intelligence where it helps." width="100%">
<br>

<a name="work"></a>

## Selected work

### RC Gestion

<img src="assets/work-rc-en.svg" alt="RC Gestion" width="100%">

**Problem.** In an accounting firm, one missed filing deadline (VAT, corporate tax, income tax, social security) means a penalty. What if the software could warn before the delay instead of recording it?

**Solution.** A web platform built during my 2026 internship: client files, tax filings, bookkeeping, payroll with PDF payslips and company-creation tracking, for administrators, accountants and clients.

**Architecture.** A Streamlit interface (`app.py`) over separate modules for data (`db.py`), reports (`pdf_reports.py`) and models (`ai.py`). Random Forest estimates delay risk, linear regression forecasts revenue, Isolation Forest flags unusual declared amounts.

**Technologies.** Python, Streamlit, SQLite, pandas, scikit-learn, Plotly, ReportLab, OpenPyXL

**[View the repository](https://github.com/Chaymae-El-Bahloul/RC-GESTION)**

### Smart Data Pipeline

<img src="assets/work-pipeline-en.svg" alt="Smart Data Pipeline" width="100%">

**Problem.** How can a pipeline adapt to changing data flows while staying stable and observable?

**Solution.** Our DUT final-year project, by a team of three: real-time monitoring of simulated IoT data, with anomaly detection and two views, one for the business and one for operations.

**Architecture.** Kafka ingestion, a Python consumer, Isolation Forest, a Streamlit dashboard and Prometheus with Grafana. A temperature threshold records whether Pandas or Spark should handle each message. In the current prototype, Spark execution is not yet wired into the live flow.

**Technologies.** Python, Kafka, pandas, scikit-learn, Streamlit, Prometheus, Grafana, Docker Compose

**[View the repository](https://github.com/Samah-boudallaa/smart-data-pipeline)**

### GraphGen

<img src="assets/work-graphgen-en.svg" alt="GraphGen" width="100%">

**Problem.** A first look at a data file usually requires code or a heavy tool.

**Solution.** A pair project: import a CSV or Excel file, check its quality (missing values, duplicates, correlations) and create interactive charts.

**Architecture.** Flask routes, a separate analysis layer and Jinja templates, with 12 pytest tests, GitHub Actions CI and a non-root Docker container. Uploads are deleted after 24 hours.

**Technologies.** Python, Flask, pandas, Plotly, Docker, GitHub Actions

**[View the repository](https://github.com/Chaymae-El-Bahloul/GraphGen)**

### Supermarket Dashboard

<img src="assets/work-sales-en.svg" alt="Supermarket Dashboard" width="100%">

**Problem.** Thousands of receipts, and no clear answer about where money is made, when sales happen or who buys.

**Solution.** An interactive dashboard from a data visualization course: six filters update four indicators and every chart.

**Architecture.** Sales data is filtered with pandas and drawn with Plotly inside a Streamlit app, across nine chart types.

**Technologies.** Streamlit, Plotly, pandas

**[View the repository](https://github.com/Chaymae-El-Bahloul/dashboard-supermarche)**

### Also built

**[Leave Management](https://github.com/Chaymae-El-Bahloul/Gestion-Conges)** replaces a paper circuit at the Municipality of El Kelâa des Sraghna (2025 internship). Requests move from employee to HR to director, working days and balances are computed automatically, and the interface is in French and Arabic. *Flask, SQLAlchemy, SQLite.*

**[AI ChatBot](https://github.com/Chaymae-El-Bahloul/AI-chatbot)** answers in the user’s language, including Darija, accepts voice messages and files, and keeps conversation history. Web and terminal interfaces share one core. *Python, Gemini API, Streamlit, SQLite.*

**[stadium_db](https://github.com/Chaymae-El-Bahloul/stadium_db)** is a desktop application for managing student records, built by a team of five for a C programming module. *C, GTK+ 3, MySQL.*

[All repositories](https://github.com/Chaymae-El-Bahloul?tab=repositories)

<br>

<a name="ecosystem"></a>

## Technical ecosystem

Each dot links a tool to a project where I’ve used it.

<img src="assets/ecosystem-en.svg" alt="Map of tools by project: Python, C, SQL, pandas, Kafka, scikit-learn, Gemini API, Streamlit, Flask, Plotly, Docker, Prometheus, Grafana, pytest" width="100%">

**Also in my toolbox:** R, JavaScript, PHP, HTML/CSS, Oracle SQL Developer, data warehousing, Hadoop, Spark, Power BI, data mining, Git, Ubuntu, WSL, VirtualBox, VS Code.

<br>

<a name="journey"></a>

## Academic and professional journey

<img src="assets/journey-en.svg" alt="2023-2024 Baccalaureate; 2024-2026 DUT in Data Engineering; 2025 and 2026 internships; 2026-2027 Bachelor in Data Science; 2027 final-year internship sought." width="100%">

### Certifications

- **Career Essentials in Generative AI**, Microsoft and LinkedIn Learning
- **Learning Microsoft 365 Copilot**, LinkedIn Learning
- **Master Series 4.0: Smart Factories, Hypermanufacturing & Beyond**, UNIDO and ADD Morocco, certificate of participation, 2025 ([view](certificates/attestation-unido-add.pdf))

**Languages:** Arabic (native), French (professional), English.

<br>

<a name="direction"></a>

## Where I’m heading

I’m looking for a **final-year internship (PFE) in 2027** where I can contribute in one of these directions and learn from people who ship.

**Data Engineering.** Pipelines that are reliable, observable and ready to grow.

**Data Science and Machine Learning.** Models tied to a real decision, evaluated honestly.

**Artificial Intelligence and Deep Learning.** The field I want to go deeper into next.


### This profile runs on its own data pipeline

<img src="assets/pipeline-en.svg" alt="Daily pipeline: GitHub API, Python transform, README update" width="100%">

<details>
<summary>Last run log</summary>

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

<br>

<a name="contact"></a>

## Let’s talk

<img src="assets/closing-en.svg" alt="The data is where I start. Impact is where I’m going." width="100%">

<p align="center"><a href="mailto:c.elbahloul2898@uca.ac.ma"><b>c.elbahloul2898@uca.ac.ma</b></a></p>
<p align="center"><a href="https://www.linkedin.com/in/chaymae-el-bahloul-831519335">LinkedIn</a> &nbsp;&nbsp; <a href="https://chaymae-el-bahloul.github.io">Portfolio</a> &nbsp;&nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_EN.pdf">CV in English</a></p>
<p align="center"><strong>English</strong> &nbsp; <a href="./README.fr.md">Français</a></p>
