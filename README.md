<h1 align="center">Darren McCann</h1>
<p align="center">
  <b>Data Scientist</b> · Dundalk, Ireland<br>
  Statistical modelling · Machine learning · LLM applications · Sports analytics
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/darren-mccann"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:darrenmccann82@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://esc-analytics.github.io"><img src="https://img.shields.io/badge/ESC_Analytics-Website-1B2A4A?style=flat&logoColor=white" alt="ESC Analytics"></a>
</p>

---
### About
Data Scientist with 10+ years across the public, retail, health and financial sectors. I take problems end to end: scraping and engineering the data, building and evaluating the model, and packaging the result so someone else can run it and trust it.

- 🎓 **MSc Applied Data Science** (Distinction, 86.5%), Dundalk Institute of Technology
- 🤖 Shipped an **LLM text-to-SQL tool** at work: **95% execution accuracy** at under €0.005 per query
- ⚽ Building **data-driven recruitment models** for football: archetype scoring, clustering and scouting shortlists
- 🛠️ **Python, SQL, R** day to day; **pandas, scikit-learn, LangChain**; **Power BI / Tableau** for delivery

---
### 🔄 Recent work
| When | What | Why it matters |
|---|---|---|
| **Dec 2026** | **[Player Archetypes](https://github.com/ESC-Analytics/Player_Archetypes)**: rebuilt my archetype notebooks as an installable Python package with a CLI | Scores players against **24 tactical archetypes** from a single YAML config. Ships with validation, per-league or pooled percentiles, pillar sub-scores that explain each ranking, and a **pytest suite on synthetic data** so it runs without licensed files. |
| **Oct 2026** | **FAI Datathon**: *Expected Ball Recovery* on U17 World Cup 2025 event data (team *Post Event P Values*) | Built an expected-duel-win model and a matched comparison of what happens after a duel is won or lost. Built under time pressure, in a team. |
| **Oct 2026** | **More than a Hack 2027** (Metrica Sports / FC Barcelona): ball-possession challenge | Working on possession-phase modelling from tracking data against the official evaluation scorer. *(In progress)* |
| **Jun 2026** | **[Football Recruitment Analytics](https://github.com/ESC-Analytics/Football)**: winger clustering and left-back shortlist | PCA → K-Means with Random Forest feature importance to prune and weight metrics, then filtering by age and market value into a usable shortlist. |
| **Jun 2026** | **[NL → SQL](https://github.com/ESC-Analytics/Natural_Language_to_SQL-LLM_Database_Querying)**: write-up and data governance pass | Expanded the evaluation write-up and stripped sensitive details from the scripts and notebook outputs before publishing. |

---
### Featured Projects
| Project | What it does | Stack |
|---|---|---|
| **[Natural Language → SQL](https://github.com/ESC-Analytics/Natural_Language_to_SQL-LLM_Database_Querying)** | MSc thesis. A few-shot LLM pipeline turns plain-English questions into SQL, with a human approval step before any query runs. Benchmarked against manual scripting and a one-shot baseline: **0.95 execution accuracy vs 0.55**. A version is in production at work for non-technical users. | Python · LangChain · Azure OpenAI |
| **[Player Archetypes](https://github.com/ESC-Analytics/Player_Archetypes)** | Config-driven archetype scoring for any Wyscout season export. Explainable 0–100 scores with pillar breakdowns, exported to CSV and Markdown. | Python · pandas · PyYAML · pytest |
| **[Football Recruitment Analytics](https://github.com/ESC-Analytics/Football)** | Unsupervised playstyle archetypes and brief-driven scouting shortlists using league-relative percentiles. | Python · scikit-learn · PCA · K-Means |
| **[GAA Rule-Breach Detection](https://github.com/ESC-Analytics/GAA_Rule_Breach_Object_Detection)** | Computer vision on match footage that flags rule infringements in Gaelic football using object detection and multi-object tracking. | Python · YOLOv8 · DeepSORT · OpenCV |
| **[Email Text Classifier](https://github.com/ESC-Analytics/Email_Text_Classifier)** | NLP pipeline that cleans incoming email text and routes each message to the correct business unit, so a single model prediction replaces manual triage. | Python · NLP · scikit-learn |
| **[Tokyo Metro Route Finder](https://github.com/ESC-Analytics/NEO4J---Tokyo-Metro-Shortest-Path-Route-Finder)** | Graph-database shortest-path engine over the Tokyo Metro network. | Neo4j · Cypher · Python |
| **[Fitness Tracker Event Detection](https://github.com/ESC-Analytics/fitness_tracker_event_detection)** | Time-series classification of movement events from accelerometer and gyroscope data, using time- and frequency-domain features. | Python · scipy · scikit-learn |

---
### How I work
- **Evaluate against a baseline.** The NL → SQL pipeline was benchmarked against manual scripting and a one-shot LLM, so the gain is measured rather than assumed.
- **Make it explainable.** Pillar sub-scores, feature importance and centroid exemplars show *why* a model gives the answer it does.
- **Make it reproducible.** Config over hard-coding, tests that run without private data, and no licensed or sensitive data in the repo.

---
### Background
Currently **Data & Analytics Coordinator at Pobal**, delivering analysis and dashboards that inform policy for the Department of Children (DCEDIY). Previously in transformation analytics at **Aer Lingus**, lead analytics at the **HSE**, BI at **BoyleSports**, and systems/team leadership at **Utmost** and **HSBC**, including a Bloomberg ETL remodel that saved ~€100k/year.

---
### Tech
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)

<p align="center"><i>Open to data science roles, especially in sport, and to football analytics collaboration.</i></p>
