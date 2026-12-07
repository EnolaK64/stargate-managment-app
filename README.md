# stargate-managment-app - Application de Gestion de Missions Spatiales

![C#](https://img.shields.io/badge/C%23-7.3-blue.svg)
![Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4.svg)
![Database](https://img.shields.io/badge/Database-SQLite-003B57.svg)
![UI](https://img.shields.io/badge/UI-WinForms-0078D4.svg)
![Security](https://img.shields.io/badge/Security-BCrypt.Net-green.svg)
![PDF Export](https://img.shields.io/badge/Export-iTextSharp-red.svg)

---

## Présentation du Projet

**stargate-managment-app** est une application desktop Windows (WinForms) développée en C#, dédiée à la gestion, au suivi et à l'analyse des missions d'exploration interplanétaires inspirées de l'univers **Stargate**.

L'application permet d'administrer les expéditions à travers la Porte des Étoiles : de la composition des équipages à l'analyse des ressources collectées (*Databaz*), en passant par la tenue d'un journal de bord, le bilan financier, le suivi des contacts informateurs et la capture d'espèces extraterrestres.

---

## Fonctionnalités Principales

### 1. Authentification et Sécurité

- Module de connexion sécurisé pour l'accès administrateur.
- Hachage et vérification des mots de passe avec **BCrypt**.
- Création et modification réservées aux utilisateurs authentifiés.

### 2. Tableau de Bord et Gestion des Missions

- **Vue globale des missions** sous forme de cartes interactives personnalisées.
- **Création de mission** :
  * Sélection de la planète cible et calcul automatique de la disponibilité des chefs militaires (évite les conflits d'emploi du temps).
  * Définition du budget, des dates de début et de fin, de la feuille de route et des objectifs de collecte de *Databaz*.
- **Édition et gestion de l'équipage** : affectation de membres militaires et civils.
- **Consultation détaillée** : solde budgétaire en temps réel, objectifs de capture et composition de l'équipe.

### 3. Journal de Bord et Export PDF

- **Journal de bord interactif** : navigation pas à pas dans les comptes-rendus quotidiens.
- **Suivi financier et contacts** : enregistrement des dépenses de mission et des récompenses versées aux informateurs locaux.
- **Bilan de capture d'espèces** : comparaison entre objectifs initiaux et réalisations, avec calcul automatique du taux de réussite (%).
- **Export PDF** : génération en un clic d'un rapport de mission structuré (en-tête, membres, dépenses, journal, tableau bilan) via **iTextSharp**.

### 4. Explorateur de Planètes

- **Catalogue visuel** présentant les caractéristiques de chaque planète (température, gravité, présence de *Databaz*).
- **Fiche détaillée** : espèces habitantes (alliées ou ennemies) et historique des missions effectuées.

### 5. Bestiaire et Encyclopédie des Races

- **Catalogue des espèces extraterrestres**.
- **Filtrage dynamique** :
  * Par alignement (*Tous*, *Alliés*, *Ennemis*).
  * Recherche textuelle par nom d'espèce.
  * Filtrage par couleur ou apparence.

### 6. Statistiques et Requêtes Avancées

- **Centre d'analyse** présentant des tableaux et journaux formatés :
  * Membres d'équipage communs à plusieurs missions.
  * Missions de longue durée.
  * Classement des dépenses maximales et des planètes les plus explorées.
  * Statistiques de captures par espèce.

### 7. Interface Utilisateur et Animations

- Notifications animées et glissantes pour les retours d'actions (succès, erreurs, validations).
- Architecture modulaire basée sur des **User Controls** réutilisables.

---

## Architecture Technique et Choix Technologiques

| Composant               | Technologie / Bibliothèque                                      | Rôle                                   |
| ----------------------- | --------------------------------------------------------------- | -------------------------------------- |
| **Langage**             | C# (.NET Framework 4.7.2)                                       | Cœur applicatif                        |
| **Interface graphique** | WinForms / Custom UserControls                                  | Interface desktop modulaire            |
| **Base de données**     | SQLite (`System.Data.SQLite.Core`)                              | Stockage relationnel local             |
| **Accès aux données**   | Pattern Singleton + Mode déconnecté (`DataSet`, `DataAdapter`)  | Gestion centralisée des données        |
| **Sécurité**            | `BCrypt.Net-Core`                                               | Chiffrement et validation des mots de passe |