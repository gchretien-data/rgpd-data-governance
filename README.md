# 🔐 Gouvernance des données et mise en conformité RGPD – Dev'Immediat

## 📌 Contexte

Projet réalisé dans le cadre de la formation **Business Intelligence Analyst chez OpenClassrooms**.

À la suite d'une sanction prononcée par la CNIL, l'entreprise fictive **Dev'Immediat**, spécialisée dans le courtage en assurance automobile, ne peut plus exploiter sa base de données clients tant que celle-ci n'est pas mise en conformité avec le **Règlement Général sur la Protection des Données (RGPD)**.

L'objectif de cette mission était de transformer une base CRM contenant des données personnelles en une base exploitable par les équipes métier, tout en limitant les risques d'identification et en respectant les principes du RGPD.

La démarche combine **gouvernance des données, qualité des données, minimisation, pseudonymisation et préparation analytique** afin de concilier conformité réglementaire et besoins de pilotage commercial.

![Contexte du projet](images/contexte.jpg)

---

## 🎯 Problématique

**Comment permettre à une entreprise sanctionnée par la CNIL de continuer à exploiter ses données commerciales tout en respectant les exigences du RGPD et en réduisant les risques d'identification des personnes concernées ?**

---

## 🎯 Objectifs

- Analyser les données présentes dans la base CRM.
- Identifier les données nécessaires aux besoins métier.
- Repérer les données excessives ou présentant un risque de réidentification.
- Appliquer le principe de minimisation des données.
- Supprimer ou transformer les informations ne devant pas être conservées.
- Préserver la valeur analytique des données utiles au pilotage commercial.
- Documenter les traitements réalisés.
- Formuler des recommandations permettant d'améliorer durablement la gouvernance des données.

---

## 🛠️ Outils utilisés

- Power Query
- Excel
- SQL
- Documentation fonctionnelle

---

# 🔎 Analyse de la base de données

La première étape consiste à analyser l'ensemble des variables présentes dans la base CRM afin de déterminer leur utilité et les risques associés à leur conservation.

Chaque variable est étudiée afin d'identifier :

- les données nécessaires au métier ;
- les données devant être supprimées ;
- les données pouvant être transformées ou agrégées ;
- les identifiants directs ;
- les variables pouvant contribuer à une réidentification.

Cette démarche permet de justifier la **conservation, la transformation ou la suppression** des différentes informations conformément au principe de minimisation des données.

### Dictionnaire de données initial

![Dictionnaire de données initial](images/dictionnaire_initial.jpg)

Le dictionnaire de données constitue un support de documentation permettant de suivre les variables présentes dans la base et les décisions prises concernant leur traitement.

---

# 🧹 Préparation et transformation des données

Les traitements ont été réalisés principalement dans **Power Query** afin de préserver l'intérêt analytique de la base tout en réduisant les informations permettant d'identifier directement ou indirectement une personne.

Les principales transformations concernent :

- la suppression des données non pertinentes ;
- la suppression des identifiants directs ;
- la pseudonymisation lorsque nécessaire ;
- la transformation des dates ;
- la création de tranches d'âge ;
- l'agrégation des revenus ;
- le regroupement de certaines catégories ;
- la simplification de variables métier.

Cette approche permet de conserver les informations utiles aux analyses commerciales sans maintenir inutilement un niveau de précision incompatible avec les besoins identifiés.

---

## 📅 Transformation des données temporelles

Les dates précises peuvent présenter un risque de réidentification lorsqu'elles sont croisées avec d'autres informations.

Certaines données temporelles ont donc été transformées afin de conserver leur intérêt analytique avec un niveau de granularité plus adapté.

![Transformation des données temporelles](images/transformations_dates.jpg)

Les dates de naissance peuvent notamment être remplacées par des **âges ou des tranches d'âge**, tandis que certaines dates sont ramenées à un niveau de précision suffisant pour les analyses métier.

Cette transformation illustre le principe consistant à **ne conserver que le niveau de détail nécessaire à la finalité de l'analyse**.

---

## 💼 Transformation des données métier

La même logique est appliquée à plusieurs variables métier.

![Transformation des données métier](images/transformations_metier.jpg)

Les traitements permettent notamment :

- de regrouper les revenus par tranches ;
- d'agréger certaines informations tarifaires ;
- de simplifier certaines caractéristiques ;
- de limiter la granularité des données lorsque celle-ci n'est pas nécessaire à l'analyse.

L'objectif n'est donc pas simplement de supprimer des données, mais de rechercher un **équilibre entre protection des personnes et conservation de la valeur analytique**.

---

# 🗃️ Base de données finale

Après les différentes étapes de contrôle, de nettoyage et de transformation, une nouvelle base exploitable pour les besoins métier est obtenue.

![Base de données finale](images/base_finale.jpg)

À l'issue des traitements :

- les identifiants directs ne sont plus nécessaires à l'analyse ;
- les informations présentant un risque sont supprimées, transformées, agrégées ou pseudonymisées selon leur usage ;
- les variables utiles au pilotage commercial sont conservées avec un niveau de granularité adapté ;
- les transformations appliquées sont documentées dans le dictionnaire de données final.

Le projet porte initialement sur une base CRM de **10 302 enregistrements**.

Après les opérations de contrôle, de traitement et de dédoublonnage, une base de **7 724 enregistrements exploitables** est obtenue.

---

# 🛡️ Gouvernance des données

La conformité ne repose pas uniquement sur des transformations techniques.

La pérennité du dispositif nécessite également la mise en place de règles permettant d'encadrer la collecte, l'utilisation, la documentation et la conservation des données.

Le projet intègre donc une réflexion plus globale sur la **gouvernance des données**.

---

## 💡 Recommandations de gouvernance

Plusieurs recommandations ont été formulées afin de renforcer durablement les pratiques de l'organisation.

![Recommandations de gouvernance](images/recommandations.jpg)

### Minimisation des données

Limiter la collecte et la conservation aux informations réellement nécessaires aux finalités identifiées.

### Documentation

Maintenir un dictionnaire de données et documenter les transformations appliquées afin d'améliorer la traçabilité.

### Registre des traitements

Formaliser les traitements réalisés sur les données personnelles et leurs finalités.

### Charte de gouvernance

Définir des règles communes concernant la qualité, l'accès, la transformation et l'utilisation des données.

### Procédures RGPD

Documenter les processus internes permettant d'assurer une gestion cohérente des données personnelles.

### Veille réglementaire

Mettre en place une veille régulière afin d'adapter les pratiques aux évolutions réglementaires et aux recommandations des autorités compétentes.

---

# 📊 Résultats obtenus

Le projet a permis de :

- analyser une base CRM de **10 302 enregistrements** ;
- contrôler la qualité et la pertinence des variables disponibles ;
- supprimer les informations non nécessaires aux finalités métier ;
- réduire la précision de certaines données afin de limiter les risques de réidentification ;
- pseudonymiser certaines informations lorsque cela était nécessaire ;
- produire une base de **7 724 enregistrements exploitables après traitement** ;
- mettre à jour le dictionnaire de données ;
- documenter les transformations réalisées ;
- formuler des recommandations permettant d'améliorer la gouvernance des données.

---

# 💼 Valeur apportée

Ce projet ne consistait pas uniquement à nettoyer une base de données.

L'enjeu était de permettre à une organisation de **retrouver la capacité d'exploiter ses données commerciales tout en renforçant leur conformité et leur gouvernance**.

La démarche repose donc sur plusieurs dimensions complémentaires :

**besoin métier → analyse des données → minimisation → transformation → documentation → gouvernance → exploitation analytique.**

Elle montre qu'une donnée utile à la Business Intelligence doit non seulement être exploitable, mais également **fiable, documentée et utilisée dans un cadre adapté à sa finalité**.

---

# 🧠 Compétences développées

## Data Management & qualité des données

- Préparation et transformation des données
- Contrôle et fiabilisation des données
- Data Cleaning
- Data Quality
- Analyse des anomalies
- Documentation des données
- Dictionnaire de données

## Gouvernance & RGPD

- Gouvernance des données
- Minimisation des données
- Identification des risques de réidentification
- Suppression des identifiants directs
- Pseudonymisation
- Documentation des traitements
- Recommandations de gouvernance
- Veille réglementaire

## Business Intelligence & analyse métier

- Traduction d'un besoin métier en règles de traitement
- Préparation de données pour l'analyse
- Utilisation de Power Query
- Analyse de la pertinence des variables
- Conciliation entre exigences réglementaires et besoins opérationnels
- Formulation de recommandations
- Communication et documentation des résultats

---

# 📁 Livrables

- Rapport de traitement des données
- Rapport de recommandations RGPD
- Base de données transformée
- Dictionnaire de données mis à jour
- Documentation des traitements
- Préconisations de gouvernance

---

# 📚 Ce que ce projet m'a appris

Ce projet m'a permis de développer une approche de la donnée qui ne se limite pas à son exploitation analytique.

Il m'a notamment appris à :

- questionner la nécessité d'une donnée avant de la conserver ;
- analyser les risques associés à son niveau de précision ;
- appliquer les principes du RGPD à un cas concret ;
- utiliser Power Query pour transformer et préparer des données ;
- documenter les décisions prises sur les variables ;
- intégrer les enjeux de qualité et de gouvernance dans une démarche BI ;
- concilier les besoins des utilisateurs avec les contraintes liées à la protection des données.

Cette approche constitue aujourd'hui un point important de ma pratique de la **Business Intelligence : produire des analyses utiles à partir de données fiables, maîtrisées et documentées**.

---

# 🔒 Données

Les données utilisées dans ce projet sont **fictives** et ont été fournies dans le cadre d'un exercice pédagogique. Elles ne correspondent à aucune activité réelle.

---

# 👤 Réalisé par

**Géraldine CHRETIEN**

Projet réalisé dans le cadre de la formation **Business Intelligence Analyst** chez **OpenClassrooms**.
