<p align="right"><b>English</b> &nbsp; <a href="./README.fr.md">Français</a></p>

<img src="./assets/hero-en.svg" width="100%" alt="Chaymae El Bahloul. From raw data to reasoned decisions. Aspiring data scientist with an engineering mindset.">

<p align="center"><a href="#story">Story</a> &nbsp; <a href="#work">Work</a> &nbsp; <a href="#stack">Ecosystem</a> &nbsp; <a href="#path">Journey</a> &nbsp; <a href="#next">What’s next</a> &nbsp; <a href="#contact">Contact</a></p>

I am a Data Science student who came to the field through Data Engineering. So before asking what a model predicts, I ask where its data came from, whether the system around it will hold, and who will use the answer.

<a name="story"></a>

## My story

<img src="./assets/photo.png" align="right" width="170" alt="Chaymae El Bahloul">

My path began with Physical Sciences, which taught me to test an explanation before trusting it. The DUT in Data Engineering then showed me everything that happens before an analysis: collecting, storing, cleaning and moving data.

The Bachelor in Data Science is the next layer. Having built the pipes, I want to get much better at reasoning about what flows through them: statistics, machine learning, deep learning.

AI interests me most where it has to earn its place. Does combining text and image really detect misinformation better than either alone? Does a clever audit strategy really beat a simple one? I like questions that an experiment can answer, including when the answer is not the one I hoped for.

I am working towards being a data scientist who can take a problem from a messy source to something people use, and say plainly how far the result can be trusted.

<a name="mindset"></a>

## How I think

<img src="./assets/mindset-en.svg" width="100%" alt="Four layers, bottom up: understand the data, build reliable systems, develop intelligent solutions, create useful applications.">

<a name="work"></a>

## My work speaks

<img src="./assets/blastradius-en.svg" width="100%" alt="BlastRadius+: npm dependency risk. Downstream protection at a 5% audit budget: popularity 87.2%, centrality 83.7%, weighted risk 81.0%, random 6.6%.">

**The problem.** A flaw in one npm package can reach projects that never mention it, and nobody can audit everything.

**The idea.** Treat dependencies as a graph and compare four audit strategies at the same budget.

**The solution.** Monte Carlo simulation of how a compromise and its patch spread, with an API and a web interface. Team of three, Big Data module, October 2026 to January 2027, still in progress.

**My contribution.** Backend and interface: the FastAPI API, the web interface, the visualisations and integration. I also review the graph work.

**Approach.** PageRank for position in the graph, cascades repeated 500 times with a fixed seed, 95 % bootstrap intervals.

**Technologies.** Python, Polars, Parquet, scikit-learn, FastAPI, Vite, Sigma.js

**Engineering decisions.** Results are reported with their uncertainty. The three informed strategies clearly beat random choice, but their intervals overlap: our hypothesis that weighted risk would win is **not confirmed**.

**[Explore the repository: BlastRadius+](https://github.com/Chaymae-El-Bahloul/BlastRadius-Plus)**

<br>

<img src="./assets/fakeshield-en.svg" width="100%" alt="FakeShield AI: text and image fusion. Preliminary macro-F1: image only 0.805, text only 0.837, gated fusion 0.884.">

**The problem.** A headline and a photo can each be genuine and still mislead together.

**The idea.** Read both, then measure whether that actually helps.

**The solution.** A research prototype with explanations and a seven-page Streamlit interface. It detects learned patterns; it is not a fact-checker.

**My contribution.** My own project, from data loading to training, evaluation and interface.

**Approach.** BERT and ResNet50 encoders, three fusion strategies, a seeded and stratified 70/15/15 split of Fakeddit.

**Technologies.** Python, PyTorch, BERT, ResNet50, Streamlit, GitHub Actions

**Engineering decisions.** Both single-modality baselines come first. After finding empty image files in the data, I filtered them and marked the earlier numbers preliminary until the re-run.

**[Explore the repository: FakeShield AI](https://github.com/Chaymae-El-Bahloul/FakeShield-AI)**

<br>

<img src="./assets/rcgestion-en.svg" width="100%" alt="RC Gestion: three machine learning models for delay risk, revenue forecast and unusual amounts.">

**The problem.** In an accounting firm, a missed tax deadline means a penalty.

**The idea.** Move from recording delays to anticipating them.

**The solution.** A web application for client files, tax filings, simplified bookkeeping, payroll, company creation and PDF reports.

**My contribution.** I designed and developed it during my internship (April to June 2026).

**Approach.** Interface, business logic, reports and models kept in separate modules.

**Technologies.** Python, Streamlit, SQLite, scikit-learn

**Engineering decisions.** Three roles, with clients limited to their own data. Each model answers one precise question.
```mermaid
flowchart LR
    U["Admin, accountant, client"] --> A[app.py]
    A --> D[db.py] --> S[(SQLite)]
    A --> P[pdf_reports.py]
    A --> I[ai.py] --> D
```


**[Explore the repository: RC Gestion](https://github.com/Chaymae-El-Bahloul/RC-GESTION)**

<br>

<img src="./assets/pipeline-en.svg" width="100%" alt="Smart Data Pipeline: simulated IoT readings flow through Kafka to Pandas or Spark, then anomaly detection.">

**The problem.** A data stream does not always need the same processing power.

**The idea.** Let the pipeline choose its own engine.

**The solution.** A streaming platform for simulated IoT telemetry with anomaly detection and two levels of monitoring.

**My contribution.** Co-author in a team of three; our DUT final-year project, defended in June 2026.

**Approach.** Kafka ingestion, Pandas or Spark processing, Isolation Forest, containers with Docker Compose.

**Technologies.** Python, Kafka, Spark, Docker, Streamlit, Prometheus, Grafana

**Engineering decisions.** The switch uses a simple threshold on the incoming reading: easy to explain and observe, and a stand-in for true load-based adaptation. Tests ran locally, not on a cluster.

**[Explore the repository: Smart Data Pipeline](https://github.com/Samah-boudallaa/smart-data-pipeline)**

### Also built

| Project | What it does | Built with |
|---|---|---|
| [GraphGen](https://github.com/Chaymae-El-Bahloul/GraphGen) | Turns a CSV or Excel file into exploratory analysis and charts, with tests and CI. Pair project. | Flask, pandas, Plotly, Docker |
| [Supermarket dashboard](https://github.com/Chaymae-El-Bahloul/dashboard-supermarche) | Six filters and nine visualisations to question sales data. | Streamlit, Plotly |
| [Leave management](https://github.com/Chaymae-El-Bahloul/Gestion-Conges) | HR then director approval for a municipality. Internship. | Flask, SQLAlchemy |
| [AI ChatBot](https://github.com/Chaymae-El-Bahloul/AI-chatbot) | Multilingual assistant with voice, files, history and fallback models. | Gemini API, Streamlit, SQLite |
| [stadium_db](https://github.com/Chaymae-El-Bahloul/stadium_db) | Desktop student records. Team project. | C, GTK+ 3, MySQL |

<a name="stack"></a>

## Technical ecosystem

<img src="./assets/ecosystem-en.svg" width="100%" alt="Technical ecosystem across seven areas, separating tools seen in projects from coursework.">

<a name="path"></a>

## Academic journey

<img src="./assets/journey-en.svg" width="100%" alt="Journey from 2023 to 2027.">

<a name="learning"></a>

## Certifications and continuous learning

| Certification | Issued by | Why it matters to me |
|---|---|---|
| Master Series 4.0: Smart Factories, Hypermanufacturing & Beyond ([certificate](./certificates/attestation-unido-add.pdf)) | UNIDO, ADD | Industry 4.0 and digital transformation, June to September 2025 |
| Career Essentials in Generative AI | Microsoft, LinkedIn Learning | Generative AI foundations and responsible use |
| Learning Microsoft 365 Copilot | LinkedIn Learning | AI assistance in everyday work |

<a name="next"></a>

## What’s next

| Direction | The concrete next step |
|---|---|
| Research habits | Re-run FakeShield on filtered data across several seeds, then test it on a second dataset |
| Deep learning | Explore CLIP, then Arabic and Darija content |
| Data engineering | Finish BlastRadius+ with the team and deepen distributed processing |
| Profession | A final-year internship (PFE) in 2027: Data Engineering, AI, software development |

<a name="contact"></a>

## Contact

<img src="./assets/closing-en.svg" width="100%" alt="Good questions first. Then data, systems and models that can answer them.">

If your team has a question that data might answer, or a system that has to be built before it can, I would be glad to hear about it.

<p align="center"><a href="mailto:c.elbahloul2898@uca.ac.ma">Email</a> &nbsp; <a href="https://www.linkedin.com/in/chaymae-el-bahloul">LinkedIn</a> &nbsp; <a href="https://chaymae-el-bahloul.github.io">Portfolio</a> &nbsp; <a href="https://github.com/Chaymae-El-Bahloul/Chaymae-El-Bahloul/releases/download/cv-v1.0/CV_Chaymae_EL_BAHLOUL_EN.pdf">CV (PDF)</a></p>

<p align="center"><sub>Arabic (native), French, English, and beginner Spanish.</sub></p>

<p align="right"><b>English</b> &nbsp; <a href="./README.fr.md">Français</a></p>
