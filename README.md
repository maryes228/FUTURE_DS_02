# FUTURE_DS_02

SaaS Churn Dashboard – Task 2 (Future Interns 2026)

 Contexte
Ce projet fait partie de la Data Science & Analytics Internship – Future Interns (2026).
Objectif : analyser la rétention et le churn des clients SaaS à partir d’un dataset Kaggle, et construire un dashboard Power BI multi‑pages pour une visibilité exécutive.

 Dataset
Source : Kaggle – SaaS Subscription & Churn Analytics Dataset  
Tables utilisées :

Accounts : informations clients (profil, pays, plan, date d’inscription).

Subscriptions : détails des abonnements (dates, revenus, churn flag).

Churn Events : événements de résiliation (date, raison, remboursement).

Feature Usage : utilisation des fonctionnalités (fréquence, durée, erreurs).

Support Tickets : tickets de support (temps de résolution, satisfaction).

 Workflow
Exploration des CSV → vérification des colonnes et types.

Nettoyage & consolidation → fusion des tables via account_id et subscription_id.

Colonnes calculées → SignupMonth, PlanClean, ChurnFlag.

Export final → saas_churn_clean.csv pour Power BI.

Dashboard Power BI → construction page par page.

 Dashboard Power BI – Structure
Page 1 – KPIs globaux
KPI Cards : Total Customers, Active Customers, Churned Customers, Churn Rate.

Slicers : Plan, Country, SignupMonth.

Page 2 – Funnel Chart (Customer Lifecycle)
Funnel Chart : Signup → Active → Churn.

KPI Cards : taux de conversion entre étapes.

Slicers : Plan, Country.

Page 3 – Cohort Analysis
Heatmap : rétention par SignupMonth.

Line chart : churn par cohortes.

KPI Cards : meilleure cohorte, pire cohorte.

Slicers : Plan, Country.

Page 4 – Segmentation par Plan & Région
Bar chart : Churn Rate par PlanClean.

Bar chart : Churn Rate par Country.

Slicers : Date, Plan.

Page 5 – Executive Summary
KPI Cards globaux.

Funnel Chart résumé.

Courbe de rétention par cohorte.

Segmentation plan/région.

Slicers globaux.

 Insights clés
Le funnel montre les points de perte majeurs (onboarding vs fidélisation).

Les cohortes révèlent les mois avec meilleure rétention.

La segmentation identifie les plans et régions les plus à risque.

La page exécutive synthétise les résultats pour une prise de décision rapide.

 Résultat
Un dashboard Power BI multi‑pages, clair et interactif, permettant de :

Suivre les KPIs de churn.
Visualiser le parcours client.
Analyser la rétention par cohortes.
Comparer les segments par plan et région.
Fournir une synthèse exécutive pour les stakeholders.
