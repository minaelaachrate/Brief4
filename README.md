📊 Dashboard Analytique des Ventes (2018-2020)
📝 Description du Projet
Ce projet consiste en la création d'une solution analytique complète sous Excel, allant de la récupération de données brutes multi-sources à la visualisation interactive. En tant que Data Analyst, l'objectif est de transformer des fichiers de ventes fragmentés (2018, 2019, 2020) en un tableau de bord professionnel permettant de piloter la performance commerciale.

🛠️ Technologies Utilisées
Excel (Moteur principal)

Power Query (ETL : Extraction, Transformation, Chargement)

Tableaux Croisés Dynamiques (TCD) (Agrégation des données)

Slicers & Segments (Interactivité)

📂 Structure du Dépôt
/Données/ : Contient les fichiers sources Données_ventes_2018.xlsx, 2019.xlsx et 2020.xlsx.

Projet_Final_Dashboard_Ventes.xlsx : Le fichier Excel consolidé comprenant :

Onglet Données : Table finale nettoyée via Power Query.

Onglets Analyse_TCD : Décomposition des indicateurs par thématique.

Onglet Dashboard : Visualisation interactive finale.

README.md : Documentation du projet.

⚙️ Processus de Traitement (Pipeline Data)
1. Nettoyage et Préparation (Power Query)
Le flux de travail Power Query a permis de :

Combiner les fichiers annuels en une table unique.

Normaliser les formats (Dates, Devises, Textes).

Gérer les erreurs : Suppression des doublons et remplacement des valeurs nulles/incohérentes.

Créer des colonnes calculées : Calcul du panier moyen et des délais de livraison.

2. Analyse et Métriques (TCD)
Les indicateurs clés de performance (KPI) calculés incluent :

CA Total & Évolution temporelle.

Top Produits & Régions (en volume et valeur).

Performance Logistique : Taux de retour et délais moyens de livraison.

Expérience Client : Score de satisfaction moyen et sources de trafic.

3. Visualisation (Dashboard)
Le tableau de bord a été conçu selon les principes de la hiérarchie visuelle :

KPIs en haut : Chiffre d'affaires, Panier moyen, Meilleur produit.

Graphiques centraux : Évolution des ventes et répartition régionale.

Filtres dynamiques : Segments par Année, Produit, Région et Source de trafic.

🚀 Comment utiliser ce projet ?
Téléchargez le fichier Projet_Final_Dashboard_Ventes.xlsx.

Pour ajouter de nouvelles données :

Placez un nouveau fichier de ventes (ex: 2021) dans le dossier source.

Dans Excel, allez dans l'onglet Données > Actualiser tout.

Le dashboard se mettra à jour automatiquement sans modification manuelle.

📈 Critères de Performance Respectés
✅ Automatisation : Utilisation de Power Query pour éviter les tâches répétitives.

✅ Fiabilité : Gestion des erreurs via SIERREUR et filtrage des totaux généraux.

✅ Design : Charte graphique harmonisée (Police : Agency FB, code couleur Or/Blanc/Sombre).