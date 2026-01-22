# Projet SAÉ 1.04 : Analyse de la Base de Données "KDou"

Ce dépôt contient le rapport numérique du groupe 101 dans le cadre de la SAÉ 1.04 (Création d'une base de données) et R1.02 (Développement Web) du BUT Informatique à l'Université Paris Cité.

Le projet prend la forme d'un site web statique présentant l'analyse de la base de données de l'entreprise "KDou".

## 👥 Auteurs (Groupe 101)

*   **Rayan MOHAMED**
*   **Yassine BOUKIND**
*   **Jules BIENVENU**
*   **Badis RAHLI**

## 📄 Contexte du Projet

**KDou** est une entreprise spécialisée dans la vente de produits d'épicerie fine. L'objectif de ce projet était d'analyser sa base de données pour répondre à des enjeux stratégiques :
*   Optimiser la rentabilité.
*   Développer une image éco-responsable.
*   Améliorer la qualité des données.

## 📂 Contenu du Rapport

Le site web est structuré en plusieurs sections détaillant notre démarche :

### 1. [Accueil](projet-kdou/index.html)
Présentation générale du projet, de l'équipe et des objectifs.

### 2. [Mission 1 : Analyse Initiale](projet-kdou/Mission1.html)
*   Étude de la structure de la base de données (tables, clés primaires/étrangères).
*   Exploration des données (clients, fournisseurs, produits).
*   Identification des problèmes de qualité (doublons, incohérences de dates).

### 3. [Mission 2 : Exploitation Low-Code](projet-kdou/Mission2.html)
*   Utilisation de Microsoft Access et du langage SQL/QBE.
*   Présentation d'indicateurs clés :
    *   Clients sans commande (usage de `LEFT JOIN`).
    *   Fournisseurs de produits spécifiques (usage de `INNER JOIN`).

### 4. [Mission 3 : Indicateurs Avancés](projet-kdou/Mission3.html)
Création d'indicateurs SQL complexes pour l'aide à la décision :
*   **Rayan** : Produits par mode de transport (Analyse écologique).
*   **Badis** : Produits à faible CA vs Investissement stock (Gestion de stock).
*   **Yassine** : Top 10 des meilleurs clients en chiffre d'affaires (Fidélisation).
*   **Jules** : Top 5 des produits les plus rentables par marge unitaire (Rentabilité).

### 5. [Conclusion](projet-kdou/conclusion.html)
*   Axes stratégiques recommandés pour KDou.
*   Comparaison technique entre Excel et les SGBD (Access/SQL).
*   Détails techniques sur la réalisation du site web.

## 🛠️ Aspects Techniques

Ce site web a été réalisé "à la main" pour respecter les consignes du module de développement web :
*   **Langages** : HTML5 (Sémantique), CSS3.
*   **Mise en page** : Flexbox, Responsive Design.
*   **Structure** : Séparation claire du contenu (HTML), du style (CSS) et des ressources (Images).

## 🚀 Comment consulter le projet

Pour visualiser le rapport :
1.  Clonez ce dépôt ou téléchargez les fichiers.
2.  Ouvrez le fichier `projet-kdou/index.html` dans votre navigateur web préféré.

---
*Projet réalisé dans le cadre du BUT Informatique - IUT de Paris - Rives de Seine.*
