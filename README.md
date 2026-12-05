# Jessy KOUOLA

**Data Analyst · Finance & Énergie**
Alternant MBA Finance & Data Performance (ESLSCA) · Paris

Je transforme des données financières en outils de décision : tableaux de bord, automatisations, analyses. Mon terrain de jeu actuel : les données de financement de la rénovation énergétique (Certificats d'Économies d'Énergie) d'un grand bailleur social francilien, soit plus de 2 000 dossiers et 34 M€ de financements.

🎯 **Objectif : un poste de Data Analyst en CDI à partir de septembre 2027 (finance ou énergie).**

---

## 📌 Projets

### [Serenity & Velocity : analyse de risque et optimisation de portefeuilles](https://github.com/BantSERVER/portfolio-risk-analytics)
Deux portefeuilles (prudent et dynamique) construits sur 15 actifs pour 2 Md$, mesurés puis optimisés. Projet MBA en équipe de 4.
- VaR 10 jours à 99 %, max drawdown, bêta et alpha CAPM
- Frontière efficiente de Markowitz optimisée avec scipy : **Sharpe du portefeuille prudent porté de 0,09 à 0,71** à volatilité quasi constante
- Tableau de bord web des résultats

`Python` `pandas` `SciPy` `Markowitz` `VaR` `CAPM`

### [Que vaut NVIDIA ? DCF, comparables et LBO](https://github.com/BantSERVER/nvidia-valuation)
Valorisation au 31/10/2025 par les trois méthodes de la finance d'entreprise, puis confrontation aux résultats réels.
- **DCF inversé** : le cours supposait 64 % de croissance annuelle pendant 5 ans, et la première année a donné +65 %
- LBO démontré infaisable : la dette ne couvrirait que 12 % du prix
- Synthèse en football field et classeur Excel de synthèse

`Python` `DCF` `WACC` `Comparables` `LBO` `Excel`

### [Peut-on prévoir un cours de bourse à 30 jours ? Monte Carlo et backtest sur 6 actifs](https://github.com/BantSERVER/nvidia-price-forecasting-backtest)
Plutôt que d'afficher une prévision, je la teste : près de 1 200 prévisions confrontées au prix réel (NVIDIA, Apple, S&P 500, or, EUR/USD, TotalEnergies).
- **La prévision naïve gagne sur 4 actifs sur 6**, et prolonger la tendance récente est toujours la pire méthode
- **L'intervalle de risque Monte Carlo est fiable partout** : 88 à 93 % de couverture pour un intervalle à 90 %
- Correction d'une erreur d'unités qui sous-estimait l'incertitude d'un facteur 16

`Python` `Monte Carlo` `Backtest` `Séries temporelles`

### [Bank Marketing : quand un AUC de 0,92 cache un modèle inutilisable](https://github.com/BantSERVER/bank-marketing-leakage)
Audit critique d'un modèle de ciblage bancaire que j'avais d'abord construit sous Dataiku.
- **Fuite de données démontrée** : la durée de l'appel n'est connue qu'après l'appel ; sans elle, l'AUC passe de 0,93 à 0,79
- Comparaison à la référence « appeler tout le monde » et seuil choisi à partir des coûts, pas par défaut
- **À la proportion réelle de souscripteurs, appeler tout le monde perd 13 500 €, le modèle honnête en gagne 10 000 €**

`Python` `scikit-learn` `Classification` `Fuite de données` `Dataiku`

### [Pilotage d'un portefeuille CEE : fiabilisation des données et décisionnel](https://github.com/BantSERVER/portfolio-cee)
Un indicateur clé surestimé, une enquête jusqu'à la cause racine, puis la reconstruction du décisionnel.
- Audit automatisé de formules Excel et de macros VBA (7 familles d'anomalies)
- Analyse par cohortes pour obtenir un taux de transformation défendable
- Modèle Power BI reconstruit en schéma en étoile (Power Query, DAX, table de dates)

`Python` `Power BI` `DAX` `Power Query` `VBA` `Analyse de cohortes`

### [CEE Analyzer : assistant IA d'analyse de documents](https://github.com/BantSERVER/cee-analyzer)
Application web qui lit des documents techniques de plus de 100 pages et détecte les opérations finançables.
- **Plusieurs heures de lecture ramenées à quelques secondes par document**
- Confrontation au référentiel officiel des 116 fiches CEE, avec preuve textuelle pour chaque détection
- Export Excel prêt à intégrer au suivi de portefeuille

`React` `JavaScript` `API Mistral AI` `SheetJS` `PDF.js`

---

## 🛠️ Stack

| Domaine | Outils |
|---|---|
| BI & visualisation | Power BI, DAX, Power Query (M) |
| Données & code | Python (pandas, scikit-learn, matplotlib, openpyxl), SQL, Dataiku |
| Automatisation | Excel avancé, VBA, Power Automate |
| IA appliquée | API Mistral AI, extraction de documents |
| Finance | Valorisation (DCF, comparables, LBO), comptabilité, contrôle budgétaire (CEGID, SAGE) |

---

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/jessykouola) · Jessybants@gmail.com
