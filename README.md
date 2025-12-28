Documentation Technique
Projet : Plateforme IA de Diagnostic Agronomique
Module Computer Vision – Détection des Maladies des Plantes

2. Collecte des Données
2.1 Origine du Dataset

Les images utilisées proviennent d’un dataset scientifique public hébergé sur Mendeley Data, accessible via le lien officiel suivant :

https://data.mendeley.com/public-files/datasets/tywbtsjrjv/files/b4e3a32f-c0bd-4060-81e9-6144231f2520/file_downloaded

Ce dataset est reconnu dans la littérature académique pour les tâches de détection de maladies des plantes.

2.2 Volume et Structure des Données

Nombre total d’images : ≈ 61 486 images

Nombre de classes : 39 classes

Chaque classe correspond à :

Une plante spécifique

Un état sain ou une maladie précise

Les données sont organisées sous forme de dossiers, chaque dossier représentant une classe.

2.3 Conditions de Prise de Vue

Les images sont centrées sur les feuilles de plantes, capturées dans des conditions variées.
Le dataset inclut des données augmentées artificiellement, telles que :

Rotation

Zoom

Variation de luminosité

Orientation différente

Cette augmentation permet de simuler des conditions réelles de terrain et d’améliorer la robustesse du modèle.

3. Annotation et Préparation des Données
3.1 Annotation des Données

Le dataset est pré-annoté :

Les labels sont automatiquement déduits de la structure des dossiers

Aucune annotation manuelle n’a été nécessaire

Cela réduit les erreurs humaines et accélère la phase de préparation

Exemples de classes :

Apple___Apple_scab

Potato___Late_blight

Tomato___Leaf_Mold

Background_without_leaves

La classe Background_without_leaves permet d’ignorer les images non pertinentes.

3.2 Séparation des Données

La bibliothèque splitfolders a été utilisée pour diviser le dataset selon le ratio suivant :

80 % : Entraînement

10 % : Validation

10 % : Test

Cette séparation garantit :

Un apprentissage efficace

Un réglage correct des hyperparamètres

Une évaluation non biaisée

3.3 Chargement et Prétraitement

Les images sont chargées à l’aide de :

tf.keras.utils.image_dataset_from_directory


Prétraitements appliqués :

Redimensionnement : 160 × 160 pixels

Batch size : 32

Shuffle activé

Prefetching avec AUTOTUNE pour optimiser les performances

4. Choix du Modèle de Computer Vision
4.1 Convolutional Neural Networks (CNN)

Les CNN sont utilisés car ils permettent :

L’extraction automatique de caractéristiques visuelles

La détection de motifs complexes (taches, textures, déformations)

De très bonnes performances en classification d’images

4.2 Transfer Learning

L’entraînement d’un modèle profond depuis zéro nécessite beaucoup de données et de ressources.
Le Transfer Learning permet de :

Réutiliser des modèles pré-entraînés

Réduire le temps d’entraînement

Améliorer la généralisation

4.3 Modèle Choisi : EfficientNetB4

Le modèle EfficientNetB4, pré-entraîné sur ImageNet, a été sélectionné pour :

Son excellent compromis performance / complexité

Son architecture optimisée par compound scaling

Sa pertinence pour des tâches de classification fine comme les maladies foliaires

5. Entraînement et Expérimentation
5.1 Architecture du Modèle

Le modèle final est composé de :

EfficientNetB4 (sans couche de classification)

GlobalAveragePooling2D

Dropout (0.5)

Dense layer avec activation sigmoid

5.2 Pipeline d’Entraînement
Phase 1 – Feature Extraction

Modèle de base gelé

Entraînement uniquement des couches finales

Durée : 6 epochs

Phase 2 – Fine-Tuning

Déblocage partiel du modèle (à partir de la couche 100)

Learning rate réduit

Durée : 6 epochs supplémentaires

Total : 12 epochs

5.3 Compilation et Métriques

Optimiseur : Adam

Fonction de perte : SparseCategoricalCrossentropy

Métrique principale : Accuracy

L’évaluation est réalisée sur :

Validation set

Test set indépendant

5.4 Visualisation et Résultats

Les performances du modèle sont analysées à l’aide de :

Courbes Accuracy / Loss

Comparaison avant / après fine-tuning

Prédictions batch et image unique

6. Prédiction et Utilisation du Modèle
6.1 Prédiction Image Unique

Une fonction predict_single_image() permet :

D’uploader une image

De prédire la maladie

D’afficher le score de confiance

Cette fonctionnalité est essentielle pour une utilisation terrain.

6.2 Intégration dans la Solution Globale

Le module CV s’intègre comme suit :

Entrée : image (smartphone ou drone)

Traitement : modèle IA

Sortie :

Classe prédite

Confiance (%)

Les résultats sont transmis au backend pour :

Générer des recommandations

Alerter l’agriculteur

Alimenter un tableau de bord

7. Perspectives d’Amélioration

Ajout de métriques avancées :

Precision

Recall

F1-score

Matrice de confusion

Enrichissement du dataset local (Tunisie)

Déploiement via API ou application mobile

8. Conclusion

Ce projet démontre l’efficacité du Computer Vision appliqué à l’agriculture intelligente.
Le module développé est :

Robuste

Scalable

Adapté à un déploiement réel

Il constitue une base solide pour une solution de diagnostic agronomique automatisée et accessible.
