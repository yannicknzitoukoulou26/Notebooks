# 📊 Analyse de l'Attrition et de la Performance des Employés (IBM HR)

Ce projet est réalisé dans le cadre de mon parcours d'apprentissage en Data Science au sein d'Analyst Lab Africa. 
L'objectif principal est d'analyser les facteurs clés qui influencent le départ des employés (attrition) à partir du jeu de données 
IBM HR Analytics Attrition et d'en tirer des insights exploitables pour la gestion des ressources humaines.

---

## Objectifs du Projet
Identifier les facteurs d'attrition:
Analyser l'impact des variables démographiques, contractuelles et financières sur le départ des talents.

**Pratique de la Data Science** :
Mettre en application le nettoyage de données, l'analyse exploratoire (EDA) et la visualisation de données avec Python.

**Aide à la décision**
Traduire des données brutes en indicateurs RH concrets.

---

## 📈 Résultats et Insights Clés

L'analyse exploratoire (EDA) menée sur Python a permis de mettre en lumière plusieurs signaux faibles et facteurs déterminants liés à l'attrition :

* **🏢 Dynamique des Départements** :
* 65,4 % des employés évoluent dans le département Recherche & Développement.
* C'est également celui qui enregistre le plus grand volume de ruptures contractuelles, avec 828 départs.
* 
* **⏳ Facteur Âge** :
* L'âge est un indicateur fort.
* L'âge médian est de 32 ans chez les collaborateurs ayant quitté l'entreprise, contre 36 ans pour ceux qui sont restés.
* Les profils plus jeunes sont plus volatils.
* 
* 💰 **Impact du Salaire** : Le niveau de rémunération joue un rôle crucial.
* Le salaire médian s'élève à environ 3 200 $ chez les employés partis, contre 5 000 $ chez ceux restés fidèles à l'entreprise.
* 
* **⚠️ Surcharge de Travail** :

* Les heures supplémentaires (OverTime) constituent un signal d'alerte majeur :
** les employés soumis aux heures supplémentaires présentent un taux de départ critique de **35 %**.
* **🔬 Métiers à Risque** : Certains rôles affichent une rotation particulièrement élevée et nécessitent une attention managériale ciblée :
  * **Sales Representative** : 39,8 % de taux de rotation
  * **Technicien de laboratoire** : 23,9 % de taux de rotation
  * **Ressources Humaines** : 23,1 % de taux de rotation

---

## 📂 Structure du Dépôt
* `IBM_HR_Attrition.ipynb` :
  Le notebook Jupyter contenant l'intégralité du code Python (nettoyage, statistiques descriptives et graphiques).
* `HR-Employee-Attrition.csv` : Le jeu de données officiel d'IBM utilisé pour l'étude.

---

## 🛠️ Technologies Utilisées
* **Environnement** : Visual Studio Code / Jupyter Notebook
* **Langage** : Python 3
* **Librairies** : Pandas, NumPy, Matplotlib, Seaborn

---

## 🎓 Contexte d'Apprentissage
Ce projet témoigne de mon évolution technique et de ma capacité à traduire des problématiques métiers (RH) en analyses de données concrètes, sous la supervision de l'équipe pédagogique d'**Analyst Lab Africa**.
