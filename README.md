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
- 👨‍🏫 **Lecturer in Data Visualisation** at Dundalk Institute of Technology (DkIT)
- 🤖 Shipped an **LLM text-to-SQL tool** at work: **95% execution accuracy** at under €0.005 per query
- ⚽ **Freelance football analyst** through ESC Analytics:
  - **data-led player recruitment**, from archetype scoring and clustering to scouting shortlists
  - **supporting agents** with player representation and promotion, through data-backed scouting profiles
- 🛠️ **Python, SQL, R** day to day; **pandas, scikit-learn, LangChain**; **Power BI / Tableau** for delivery

---
### 🔄 Recent work
| When | What | Why it matters |
|---|---|---|
| **Dec 2026** | **[Player Archetypes](https://github.com/ESC-Analytics/Player_Archetypes)**: rebuilt my archetype notebooks as an installable Python package with a CLI | Scores players against **24 tactical archetypes** from a single YAML config. Ships with validation, per-league or pooled percentiles, pillar sub-scores that explain each ranking, and a **pytest suite on synthetic data** so it runs without licensed files. |
| **Dec 2026** | **[FAI Datathon 2026: Expected Ball Recovery](https://github.com/ESC-Analytics/fai-datathon-2026-expected-ball-recovery)**: published our team entry (*Post Event P Values*) on U17 Men's and Women's World Cup 2025 StatsBomb data | Across 20,501 duels: an **Expected Duel Win** model validated on unseen matches, **coarsened exact matching** to measure the xG each duel type is worth, and **empirical-Bayes** team rankings for ball recovery after a lost duel. Found that aerials in either box and attacking-third take-ons carry about 60–65% of the xG at stake in duels. |
| **Nov 2026** | **[Brodie Spencer Scouting Profile](https://esc-analytics.github.io/brodie_spencer/)**: player report for a football agent, published as a web page | Client-facing work: key metrics against positional peers, system fit, pressing after losing possession, a career profile against league average, statistically comparable players, and match footage in one page. |
| **Jun 2026** | **[Football Recruitment Analytics](https://github.com/ESC-Analytics/Football)**: winger clustering and left-back shortlist | PCA → K-Means with Random Forest feature importance to prune and weight metrics, then filtering by age and market value into a usable shortlist. |
| **Jun 2026** | **[NL → SQL](https://github.com/ESC-Analytics/Natural_Language_to_SQL-LLM_Database_Querying)**: write-up and data governance pass | Expanded the evaluation write-up and stripped sensitive details from the scripts and notebook outputs before publishing. |

---
### Featured Projects
| Project | What it does | Stack |
|---|---|---|
| **[Natural Language → SQL](https://github.com/ESC-Analytics/Natural_Language_to_SQL-LLM_Database_Querying)** | MSc thesis. A few-shot LLM pipeline turns plain-English questions into SQL, with a human approval step before any query runs. Benchmarked against manual scripting and a one-shot baseline: **0.95 execution accuracy vs 0.55**. A version is in production at work for non-technical users. | Python · LangChain · Azure OpenAI |
| **[Expected Ball Recovery (FAI Datathon 2026)](https://github.com/ESC-Analytics/fai-datathon-2026-expected-ball-recovery)** | Which duels decide matches? A logistic xDW model (AUC 0.62 vs 0.55 baseline, match-grouped CV, leakage checks), a matched comparison that removes confounding when valuing each duel type, with match-level bootstrap intervals, and shrunk team recovery rankings. | Python · scikit-learn · StatsBomb · bootstrap · empirical Bayes |
| **[Player Archetypes](https://github.com/ESC-Analytics/Player_Archetypes)** | Config-driven archetype scoring for any Wyscout season export. Explainable 0–100 scores with pillar breakdowns, exported to CSV and Markdown. | Python · pandas · PyYAML · pytest |
| **[Brodie Spencer Scouting Profile](https://esc-analytics.github.io/Brodie_Spencer/)** ([code](https://github.com/ESC-Analytics/brodie_spencer)) | A full-back scouting report built for an agent, showing how the analysis is turned into something a club decision-maker can read in five minutes. | HTML · data viz · scouting |
| **[Football Recruitment Analytics](https://github.com/ESC-Analytics/Football)** | Unsupervised playstyle archetypes and brief-driven scouting shortlists using league-relative percentiles. | Python · scikit-learn · PCA · K-Means |
| **[GAA Rule-Breach Detection](https://github.com/ESC-Analytics/CV_GAA_Rule_Breach_Object_Detection)** | Computer vision on match footage that flags rule infringements in Gaelic football using object detection and multi-object tracking. | Python · YOLOv8 · DeepSORT · OpenCV |
| **[Email Text Classifier](https://github.com/ESC-Analytics/Email_Text_Classifier)** | NLP pipeline that cleans incoming email text and routes each message to the correct business unit, so a single model prediction replaces manual triage. | Python · NLP · scikit-learn |
| **[Tokyo Metro Route Finder](https://github.com/ESC-Analytics/NEO4J---Tokyo-Metro-Shortest-Path-Route-Finder)** | Graph-database shortest-path engine over the Tokyo Metro network. | Neo4j · Cypher · Python |
| **[Fitness Tracker Event Detection](https://github.com/ESC-Analytics/fitness_tracker_event_detection)** | Time-series classification of movement events from accelerometer and gyroscope data, using time- and frequency-domain features. | Python · scipy · scikit-learn |

---
### How I work
- **Evaluate against a baseline.** The NL → SQL pipeline was benchmarked against manual scripting and a one-shot LLM. In the datathon, gradient boosting was dropped because it added nothing over logistic regression. The gain is measured, not assumed.
- **Respect the structure of the data.** Cross-validation and bootstrap resampling are grouped by match, and small team samples are shrunk with empirical Bayes rather than ranked raw.
- **Make it explainable.** Pillar sub-scores, feature importance and centroid exemplars show *why* a model gives the answer it does.
- **Make it reproducible.** Config over hard-coding, tests that run without private data, and no licensed or sensitive data in the repo.

---
### Background
Currently **Data & Analytics Coordinator at Pobal**, delivering analysis and dashboards that inform policy for the Department of Children (DCEDIY). I also lecture in **Data Visualisation at DkIT**. Alongside this, I run **ESC Analytics**, a freelance service offering data-driven player recruitment and helping agents represent and promote their players with data. Previously in transformation analytics at **Aer Lingus**, lead analytics at the **HSE**, BI at **BoyleSports**, and systems/team leadership at **Utmost** and **HSBC**, including a Bloomberg ETL remodel that saved ~€100k/year.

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
