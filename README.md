# simulation-probabilite-ruine
 Estimation de la probabilité de ruine via Monte Carlo et Importance Sampling
 # Projet M1 – Techniques de Simulation

**Étudiants : AKATCHI Daniel, ZEUKENG Idèle, ZROUAMA Emmanuel
**Cours :** Techniques de simulation, ISFA, Année 2025–2026  
**Encadrant : Monsieur Arnaud DESCOURS

## Objectif du projet
Ce projet vise à appliquer des techniques de simulation avancées pour estimer la probabilité de ruine dans un contrat d’assurance. Nous avons comparé deux méthodes principales :  
- Monte Carlo brute (Crude MC)  
- Échantillonnage d’Importance (Importance Sampling - IS)  

## Méthodes et implémentations
- Simulation des sinistres avec différentes lois (Poisson, distributions continues)  
- Rejection sampling et inversion pour générer des variables aléatoires  
- Vectorisation et optimisation du code pour améliorer les performances  
- Analyse de sensibilité et validation des résultats  

## Résultats principaux
- L’échantillonnage d’importance réduit significativement la variance par rapport à Monte Carlo brute.  
- La diversification géographique (modèle B) diminue le risque de ruine de 15 à 25 %.  
- Les techniques implémentées permettent de détecter efficacement les probabilités rares et d’analyser la dépendance météo sur la ruine.

## Fichiers
- `PROJET-TECHNIQUES-DE-SIMULATION.ipynb` : Notebook Jupyter avec le code et les simulations  
- `Rapport_projet_de_-groupe.pdf` : Rapport détaillant la méthodologie, les résultats et les conclusions  

## Remerciements
Nous remercions chaleureusement M. Arnaud DESCOURS pour ses conseils, son encadrement et la clarté des consignes fournies.

## Conclusion
Ce projet a permis de maîtriser les techniques de simulation avancées et d’appliquer ces méthodes à des cas réels en actuariat.

