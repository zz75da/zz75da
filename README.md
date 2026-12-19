### Zobir Zeghoud — Ingénieur IA & MLOps

IA générative, agents, RAG et machine learning : de la définition du besoin métier à l'évaluation rigoureuse des résultats. Plus de 10 ans de data et de BI auprès des métiers (Macif, Accor, Renault Group, Valeo), puis IA et MLOps. Diplômé Chef de Projet en IA (RNCP niveau 7) et certifié Machine Learning Engineer (Mines Paris PSL).

Chaque projet ci-dessous est un système complet (API, tests, CI, suivi d'expériences, évaluation), pas un notebook isolé.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-zzeghoud-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zzeghoud)
[![Email](https://img.shields.io/badge/Email-z.zeghoud%40yahoo.com-EA4335?logo=gmail&logoColor=white)](mailto:z.zeghoud@yahoo.com)

---

#### Projets phares

**[wattbot2026](https://github.com/zz75da/wattbot2026)** — 3e du classement final du concours Kaggle WattBot 2026 (score privé 0.945)
Compréhension de documents et questions-réponses sourcées sur 122 articles scientifiques : extraction de texte, tableaux et figures, RAG hybride (BM25 + embeddings + reranking), réponses citant leurs sources, évaluation sur 245 questions et jeu de test gelé.

**[gemma4](https://github.com/zz75da/gemma4)** — Agent IA autonome de correction de bugs (Kaggle, Gemma 4, Google ADK)
Agent et sous-agent d'analyse avec outils, modèle servi avec vLLM, comparaison de configurations (53 % vs 47 % de bugs résolus sur 30 tâches) et FreshSWE-Py : jeu d'évaluation de 663 tâches issues de 33 dépôts Python.

**[bugtrail](https://github.com/zz75da/bugtrail)** — Retrouver les fichiers à corriger depuis un rapport de bug (hackathon Relate by Neo4j)
Recherche hybride texte + vecteur + graphe, serveur MCP pour Claude Code, GitHub Action. Un fichier corrigé dans le top 5 pour 90 % de 150 bugs SWE-bench, sans appel LLM. **[Démo vidéo (1 min 50)](https://www.youtube.com/watch?v=r5ObL7MrFic)**

**[azurobotics](https://github.com/zz75da/azurobotics)** — Plateforme IA & MLOps sur Azure
Détection d'anomalies sur données synthétiques (F1 de 0.52 à 0.88), pipeline AzureML avec quality gate, MLflow, détection de dérive, Container Apps, CI/CD GitHub Actions, Key Vault.

**[income-inequality-mlops](https://github.com/zz75da/income-inequality-mlops)** — Prédiction des inégalités de revenus par pays
FastAPI, Airflow, DVC/DagsHub, MLflow avec gates de promotion : sur 4 modèles entraînés, 3 passent en Production (Gini R² 0,614 ; mobilité R² 0,358 ; classe de revenu 99,1 %) et celui dont le R² est négatif reste en Staging.
**[Démo en ligne](https://income-inequality-mlops-zz75da.streamlit.app/)**

**[rakuten_z](https://github.com/zz75da/rakuten_z)** — Classification multimodale de produits e-commerce
85 000 produits, 27 catégories, fusion texte + image (CLIP, 84,9 % de précision), FastAPI (14 services), Airflow, MLflow/DVC, Prometheus/Grafana, Kubernetes (HPA testé en local).

---

#### Autres projets

**[car_procurement](https://github.com/zz75da/car_procurement)** — Détection d'anomalies de coûts et conformité fournisseurs. Une accuracy de 89 % masquait un rappel de 0 % (classifieur nul) ; l'évaluation corrigée a montré que le signal n'existait pas.

**[sales-analysis](https://github.com/zz75da/sales-analysis)** — RFM, CLV, churn et test A/B. Une différence « significative » (p < 0,001) disparaît (p = 0,18) après correction de la pseudo-réplication ; un AUC > 0,99 sur le churn était une fuite de label.

**[elec_prediction](https://github.com/zz75da/elec_prediction)** — Prévision de consommation électrique de 7 pays (Holt-Winters, SARIMA, LightGBM poolé), MAPE de 1,93 % pour la France sur le backtest 2019, FastAPI, DVC, MLflow, Prometheus/Grafana.

**[MedSentry](https://github.com/zz75da/confidentiality_level_pred)** — Démo de classificateurs de risque sur données synthétiques, limites documentées. **[Démo en ligne](https://confidentialitylevelpred-zz75da.streamlit.app/)**

---

#### Stack technique

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![Airflow](https://img.shields.io/badge/-Airflow-017CEE?logo=apacheairflow&logoColor=white)
![MLflow](https://img.shields.io/badge/-MLflow-0194E2?logo=mlflow&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![GCP](https://img.shields.io/badge/-GCP-4285F4?logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/-Azure-0078D4?logo=microsoftazure&logoColor=white)

---

### English summary

AI & MLOps engineer: generative AI, agents, RAG and machine learning, from the business need to rigorous evaluation. 10+ years of data and BI work alongside business teams, then AI and MLOps. AI Project Manager (RNCP level 7) and Machine Learning Engineer certified (Mines Paris PSL).

Highlights: **3rd place in the final ranking of the Kaggle WattBot 2026 competition (private score 0.945)** with a hybrid RAG for document understanding; an autonomous bug-fixing agent (Gemma 4, Google ADK) with a 663-task benchmark (FreshSWE-Py); BugTrail, an MCP server that finds the files to fix from a bug report (90% in the top 5 on 150 SWE-bench bugs); an AI & MLOps platform on Azure; and MLflow-gated MLOps platforms for income inequality and multimodal product classification.
