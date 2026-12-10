# Travaux Pratiques : Perceptron et Apprentissage Automatique

## Description du projet

Ce projet porte sur l'étude et l'implémentation de l'algorithme du **Perceptron de Rosenblatt**, un modèle fondamental de l'apprentissage automatique supervisé, utilisé pour résoudre des problèmes de classification binaire.

À travers une série d'exercices pratiques réalisés en Python, ce travail permet de comprendre le fonctionnement du perceptron, son processus d'apprentissage, ses propriétés de convergence ainsi que ses principales limites.

## Objectifs pédagogiques

- Implémenter l'algorithme du perceptron et sa règle de mise à jour des poids.
- Étudier l'influence du taux d'apprentissage (`eta`) et de l'initialisation des poids sur la convergence.
- Analyser l'impact de la normalisation des caractéristiques (*Feature Scaling*) sur les performances de l'algorithme.
- Vérifier le comportement du perceptron sur les fonctions logiques ET, OU et XOR.
- Comprendre les limites des modèles linéaires face aux problèmes non linéairement séparables.
- Explorer le *Feature Engineering* à travers l'ajout de caractéristiques polynomiales.
- Implémenter un réseau de neurones multicouche (MLP) pour résoudre le problème XOR.
- Découvrir l'utilisation de `scikit-learn` pour entraîner et évaluer un modèle de perceptron.

## Technologies et bibliothèques utilisées

- **Python** : langage de programmation.
- **NumPy** : manipulation des tableaux et calculs numériques.
- **Matplotlib** : visualisation des données et des résultats.
- **Scikit-learn** : normalisation des caractéristiques et entraînement du perceptron.
- **Jupyter Notebook** : environnement de développement et d'expérimentation.

## Principaux résultats

Les expérimentations réalisées permettent de mettre en évidence plusieurs propriétés importantes :

- Le taux d'apprentissage influence la vitesse de convergence et les valeurs des poids.
- L'initialisation des poids peut modifier le comportement de l'apprentissage.
- La normalisation des caractéristiques améliore généralement les conditions de convergence lorsque les variables possèdent des échelles différentes.
- Le perceptron simple permet de résoudre les problèmes linéairement séparables, tels que les fonctions ET et OU.
- Le problème XOR ne peut pas être résolu directement par un perceptron simple.
- L'ajout de caractéristiques polynomiales ou l'utilisation d'un réseau multicouche permet de résoudre le problème XOR.

## Conclusion

Ce travail pratique constitue une introduction à l'apprentissage supervisé et aux réseaux de neurones artificiels. Il permet de comprendre les principes fondamentaux du perceptron, d'expérimenter ses capacités et d'identifier ses limites. Il met également en évidence l'importance de la préparation des données, du choix des paramètres d'apprentissage et de l'utilisation de modèles plus avancés pour résoudre des problèmes de classification complexes.
