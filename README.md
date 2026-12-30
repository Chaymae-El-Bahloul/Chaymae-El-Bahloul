<p align="right"><a href="./README.md"><img src="./assets/lang-en-on.svg" alt="English (current language)" height="24"></a><a href="./README.fr.md"><img src="./assets/lang-fr-off.svg" alt="Lire en français" height="24"></a></p>

<img src="assets/hero.svg" alt="Chaymae El Bahloul. I build the path from raw data to a decision. Data Science, AI and Data Engineering." width="100%">

<p align="center"><a href="#selected-work">Work</a> &nbsp;|&nbsp; <a href="#toolkit">Toolkit</a> &nbsp;|&nbsp; <a href="#journey">Journey</a> &nbsp;|&nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_EN.pdf">CV (PDF)</a> &nbsp;|&nbsp; <a href="#contact">Contact</a></p>

<img align="right" src="assets/photo.png" alt="Portrait of Chaymae El Bahloul" width="110">

I study **Data Science** at EST El Kelaa des Sraghna, after a DUT in Data Engineering. I like the questions a model score leaves open: does the image really help the text? Is this audit strategy actually better, or only better on one run? I build the data work, then the API and interface that let someone use it.

**Looking for a 2027 final-year internship (PFE)** in data engineering, AI or software development.

<br clear="right">

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### [BlastRadius+](https://github.com/Chaymae-El-Bahloul/BlastRadius-Plus)
<img src="assets/blastradius.svg" alt="Workflow: npm data, graph, simulation, FastAPI, web interface" width="100%">

**Problem:** you cannot audit every npm dependency. Which ones first?<br>
**System:** simulates how a compromise spreads across 68,262 nodes and 151,597 links, then compares four audit strategies.<br>
**Result:** at a 5% budget, informed strategies protect 81 to 87% downstream, against 6.6% for random. None is shown to beat the others.<br>
**My part:** FastAPI backend, web interface, visualizations, integration (team of three).

<sub>Python, Polars, PySpark, Neo4j, FastAPI, Vite, Sigma.js</sub>

</td>
<td width="50%" valign="top">

### [FakeShield AI](https://github.com/Chaymae-El-Bahloul/FakeShield-AI)
<img src="assets/fakeshield.svg" alt="Workflow: BERT and ResNet50 joined by gated fusion to classify real or fake" width="100%">

**Problem:** a true photo can carry a false caption.<br>
**System:** reads text and image together, compares three fusion methods and explains predictions (Integrated Gradients, Grad-CAM).<br>
**Preliminary result:** macro-F1 0.884 with gated fusion, 0.837 with text alone. One run, being re-run on cleaned data.<br>
**My part:** author of the repository. Research prototype, not a fact-checker.

<sub>PyTorch, Transformers, Captum, Streamlit, GitHub Actions</sub>

</td>
</tr>
</table>

| Project | What it does | Built with |
| :-- | :-- | :-- |
| **[RC Gestion](https://github.com/Chaymae-El-Bahloul/RC-GESTION)**<br><sub>Solo, internship</sub> | Runs an accounting firm's client files, tax filings and payroll. Three models flag delay risk, forecast revenue and detect unusual amounts. | Streamlit, SQLite, scikit-learn |
| **[Smart Data Pipeline](https://github.com/Samah-boudallaa/smart-data-pipeline)**<br><sub>Team of three, DUT final project</sub> | IoT stream that picks Pandas or Spark automatically and detects anomalies. My work included the Docker setup. | Kafka, Spark, Docker, Prometheus, Grafana |
| **[GraphGen](https://github.com/Chaymae-El-Bahloul/GraphGen)**<br><sub>Pair project</sub> | Turns a CSV or Excel file into exploratory analysis and interactive charts, no code needed. | Flask, pandas, Plotly, Docker |

<details><summary>More projects</summary>

- [Supermarket Dashboard](https://github.com/Chaymae-El-Bahloul/dashboard-supermarche): filters, indicators and interactive charts (Streamlit, Plotly).
- [Leave Management](https://github.com/Chaymae-El-Bahloul/Gestion-Conges): bilingual French and Arabic approval workflow, 2025 internship (Flask, SQLite).
- [AI ChatBot](https://github.com/Chaymae-El-Bahloul/AI-chatbot): multilingual chatbot on the Gemini API.
- [stadium_db](https://github.com/Chaymae-El-Bahloul/stadium_db): desktop student management, team of five (C, GTK+, MySQL).

</details>

## Toolkit

| Area | Tools |
| :-- | :-- |
| Languages | Python, SQL, R, C, JavaScript, PHP |
| Data science and ML | scikit-learn, PyTorch, Transformers, pandas |
| Data engineering | Spark, Kafka, Hadoop, Polars, Parquet |
| Databases | MySQL, SQLite, Oracle, Neo4j |
| Apps and visualization | FastAPI, Flask, Streamlit, Plotly, Power BI, Sigma.js |
| Development | Git, GitHub Actions, Docker, Linux (Ubuntu, WSL), VS Code |

## Activity

<img src="assets/pipeline-en.svg" alt="Public GitHub figures, rebuilt daily by this repository's own data pipeline" width="100%">

<details><summary>Contribution graph and last pipeline run</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/output/github-contribution-grid-snake-dark.svg">
  <img alt="Contribution graph" src="https://raw.githubusercontent.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/output/github-contribution-grid-snake.svg" width="100%">
</picture>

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

## Journey

| When | What |
| :-- | :-- |
| 2026 to 2027 | Bachelor in Data Science, EST El Kelaa des Sraghna (in progress) |
| Apr to Jun 2026 | Internship: RC Gestion |
| Jun to Jul 2025 | Internship: leave management, Municipality of El Kelaa des Sraghna |
| 2024 to 2026 | DUT in Data Engineering, Cadi Ayyad University |

**Current focus:** re-running FakeShield on filtered data with several seeds, then cross-dataset tests.

<sub>Certificates: Career Essentials in Generative AI (Microsoft and LinkedIn), Learning Microsoft 365 Copilot (LinkedIn Learning), <a href="certificates/attestation-unido-add.pdf">Industry 4.0 Master Series (UNIDO and ADD)</a>. Languages: Arabic (native), French and English (professional).</sub>

## Contact

**[Email](mailto:c.elbahloul2898@uca.ac.ma)** &nbsp;|&nbsp; **[LinkedIn](https://www.linkedin.com/in/chaymae-el-bahloul)** &nbsp;|&nbsp; **[Portfolio](https://chaymae-el-bahloul.github.io)** &nbsp;|&nbsp; **[CV](https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_EN.pdf)**
