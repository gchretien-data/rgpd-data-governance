# Gouvernance des données et mise en conformité RGPD – Dev'Immediat

## Contexte

Projet réalisé dans le cadre de la formation **Business Intelligence Analyst (OpenClassrooms)**.

À la suite d'une sanction prononcée par la CNIL, l'entreprise fictive **Dev'Immediat**, spécialisée dans le courtage en assurance automobile, ne peut plus exploiter sa base de données clients tant que celle-ci n'est pas mise en conformité avec le **Règlement Général sur la Protection des Données (RGPD)**.

L'objectif de cette mission était de transformer une base CRM contenant des données personnelles en une base exploitable par les équipes métier tout en respectant les exigences réglementaires.

La démarche combine **gouvernance des données**, **qualité des données**, **anonymisation** et **préparation des données** afin de permettre la reprise de l'activité de pilotage commercial.

---

## En résumé

**Objectif :** mettre en conformité une base CRM après une sanction CNIL.

**Problématique :** préserver l'exploitation des données tout en respectant le RGPD.

**Compétences clés :** Gouvernance des données • Power Query • RGPD • Qualité des données • Analyse métier.

---

## Structure du projet

```text
rgpd-data-governance/
│
├── README.md
│
├── documentation/
│   ├── Rapport_RGPD.pdf
│   └── Recommandations_RGPD.pdf
│
├── images/
│   ├── contexte.jpg
│   ├── dictionnaire_initial.jpg
│   ├── transformations_dates.jpg
│   ├── transformations_metier.jpg
│   ├── base_finale.jpg
│   └── recommandations.jpg
│
└── .gitignore
```

---

## Livrables

- Rapport de traitement des données
- Rapport de recommandations RGPD
- Base de données pseudonymisée
- Dictionnaire de données mis à jour
- Documentation des traitements
- Préconisations de gouvernance

---

## Problématique

Comment permettre à une entreprise sanctionnée par la CNIL de continuer à exploiter ses données commerciales tout en respectant les exigences du RGPD et en réduisant les risques d'identification des personnes concernées ?

---

## Contexte métier

![Contexte du projet](images/contexte.jpg)

Le rapport complet est disponible dans le dossier **documentation** du dépôt.

Cette mission s'inscrit dans une démarche de remise en conformité RGPD afin de permettre la reprise de l'activité de pilotage commercial tout en protégeant les données personnelles des clients.

---

## Compétences mobilisées

- Gouvernance des données
- RGPD
- Power Query
- Data Cleaning
- Data Quality
- Anonymisation
- Pseudonymisation
- Data Transformation
- Dictionnaire de données
- Analyse métier
- Recommandations stratégiques

---

## Outils utilisés

- Power Query
- Excel
- SQL
- Documentation fonctionnelle

---

## Analyse de la base de données

La première étape consiste à analyser l'ensemble des variables présentes dans la base CRM afin d'identifier :

- les données nécessaires au métier ;
- les données sensibles ;
- les données excessives ;
- les données pouvant conduire à une réidentification.

Cette analyse permet de justifier la conservation, la transformation ou la suppression de chaque variable conformément au principe de minimisation du RGPD.

### Dictionnaire de données initial

![Dictionnaire initial](images/dictionnaire_initial.jpg)

---

## Préparation des données

Plusieurs traitements ont été réalisés dans **Power Query** afin de préserver la valeur analytique des données tout en limitant les risques d'identification.

Les principales transformations concernent :

- suppression des données non pertinentes ;
- suppression des identifiants directs ;
- pseudonymisation des identifiants clients ;
- création de tranches d'âge ;
- agrégation des revenus ;
- regroupement des catégories de véhicules ;
- simplification de certaines variables métier.

---

## Transformations Power Query

### Transformation des données temporelles

![Transformations des dates](images/transformations_dates.jpg)

Les dates de naissance sont remplacées par des tranches d'âge et certaines dates sont transformées afin de conserver leur intérêt analytique tout en limitant les risques de réidentification.

---

### Transformation des données métier

![Transformations métier](images/transformations_metier.jpg)

Les revenus sont regroupés par tranches, les tarifs sont agrégés et certaines variables sont simplifiées afin de respecter le principe de minimisation des données tout en conservant leur intérêt pour les analyses commerciales.

---

## Base de données finale

![Base finale](images/base_finale.jpg)

À l'issue des traitements :

- les identifiants directs sont supprimés ;
- les identifiants clients sont pseudonymisés ;
- les données sensibles sont agrégées ou supprimées ;
- la base reste exploitable pour les analyses commerciales.

Le dictionnaire de données final documente chacune des transformations appliquées.

---

## Recommandations de gouvernance

![Recommandations](images/recommandations.jpg)

Au-delà des traitements techniques, plusieurs recommandations ont été formulées afin de renforcer durablement la gouvernance des données :

- appliquer le principe de minimisation des données ;
- mettre en place un registre des traitements ;
- formaliser une charte de gouvernance des données ;
- documenter les procédures RGPD ;
- instaurer une veille régulière sur la conformité.

Le document complet est disponible dans le dossier **documentation** du dépôt.

---

## Résultats obtenus

- Nettoyage et sécurisation d'une base CRM de plus de **10 000 enregistrements**.
- Suppression des données non conformes au RGPD.
- Pseudonymisation des identifiants clients.
- Création d'un dictionnaire de données documenté.
- Production d'une base exploitable pour les analyses métier.
- Élaboration de recommandations de gouvernance des données.

---

## Valeur apportée

Ce projet ne consistait pas uniquement à nettoyer des données.

Il visait à permettre à une entreprise sanctionnée par la CNIL de retrouver la capacité d'exploiter ses données commerciales tout en respectant les exigences du RGPD.

La démarche combine **gouvernance des données**, **qualité des données** et **préparation analytique** afin de concilier conformité réglementaire et besoins métier.

---

## Ce que ce projet m'a appris

Ce projet m'a permis de :

- appliquer les principes du RGPD à un cas concret ;
- concevoir une stratégie de gouvernance des données ;
- préparer une base de données exploitable pour des analyses métier ;
- documenter les traitements réalisés ;
- utiliser Power Query pour transformer des données sensibles ;
- concilier exigences réglementaires et besoins opérationnels.

---

## Données

Les données utilisées dans ce projet sont **fictives** et ont été fournies dans le cadre d'un exercice pédagogique. Elles ne correspondent à aucune activité réelle.

---

## Réalisé par

**Géraldine CHRETIEN**

Projet réalisé dans le cadre de la formation **Business Intelligence Analyst (OpenClassrooms)**.
