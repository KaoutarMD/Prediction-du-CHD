# Projet de Prédiction du Risque de Maladie Cardiaque (CHD)

## 📋 Description

Ce projet vise à développer un système de prédiction du risque de maladie coronarienne (CHD) sur 10 ans à l'aide de techniques de machine learning et d'Apache Spark. Il inclut une analyse exploratoire des données, un prétraitement robuste, la construction d'un modèle de régression logistique et la visualisation des résultats.

## 🎯 Objectifs

- Identifier les facteurs de risque associés aux maladies cardiaques
- Construire un modèle prédictif précis et interprétable
- Visualiser les résultats pour une meilleure compréhension
- Utiliser Apache Spark pour une solution scalable

## 📊 Jeu de données

Le jeu de données contient les variables suivantes :

- **Variables démographiques** : âge, sexe, éducation
- **Variables comportementales** : tabagisme, nombre de cigarettes par jour
- **Variables médicales** : tension artérielle, cholestérol, diabète, BMI, etc.
- **Cible** : `TenYearCHD` (risque de maladie coronarienne sur 10 ans)

## 🛠️ Technologies utilisées

- **Langage** : Java 8
- **Framework** : Apache Spark 3.2.0 (Core, SQL, MLlib)
- **Visualisation** : JFreeChart
- **Gestion de projet** : Maven
- **Logging** : SLF4J + Log4j

## 📁 Structure du projet

```
Projet/
├── src/
│   └── main/
│       └── java/
│           └── spark/
│               └── batch/
│                   ├── Main.java
│                   ├── Data.java
│                   └── Model.java
├── resources/
├── output/
└── pom.xml
```

## 📈 Méthodologie

1. **Préparation des données** :
   - Chargement et inférence du schéma
   - Encodage des variables catégorielles
   - Gestion des valeurs manquantes (médiane)
   - Normalisation

2. **Analyse exploratoire** :
   - Distributions par âge, sexe, tabagisme, etc.
   - Visualisations interactives

3. **Modélisation** :
   - Régression logistique avec validation croisée (5 folds)
   - Optimisation des hyperparamètres
   - Évaluation par accuracy

4. **Prédiction et export** :
   - Application sur données de test
   - Export des résultats en CSV
   - Analyse des prédictions par caractéristiques

## 📊 Résultats

- **Accuracy du modèle** : **86.6%**
- **Visualisations** : distributions par âge, sexe, tabagisme, fréquence cardiaque, etc.
- **Export** : fichier CSV contenant les prédictions pour chaque patient

## ✅ Points forts

- Architecture scalable avec Spark
- Pipeline ML reproductible
- Gestion avancée des données manquantes
- Visualisations intégrées et interactives

## 🔧 Améliorations possibles

- Implémentation d’autres modèles (Random Forest, SVM)
- Ajout de métriques (AUC, F1-score, précision, rappel)
- Feature engineering avancé
- Amélioration de la gestion des logs
- Support du mode batch

