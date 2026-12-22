# Changelog

Ce fichier documente l’évolution du projet **Galactic-Shrine Environment pour Visual Studio (GSEVS)**.

---

## [Unreleased]

### Ajouté

- Restructuration complète du projet en tant que **dépôt orchestrateur**
- Séparation des modules en dépôts indépendants (DLL)
- Documentation multilingue (FR / EN)
- Génération dynamique des solutions Visual Studio (`.sln` / `.slnx`)
- Préparation de l’intégration du CLI GSEVS

### Modifié

- Refonte complète du README
- Harmonisation des fichiers LICENSE, CODE_OF_CONDUCT et documentation

---

## 🧭 Transition architecturale (2025)

> ⚠️ **Changement majeur**
>
> À partir de fin 2025, le projet évolue d’un **monorepo contenant directement les DLL**
> vers un **dépôt principal orchestrateur (GSEVS)**, chargé de :
>
> - centraliser la configuration globale
> - orchestrer les modules externes
> - générer dynamiquement les solutions Visual Studio
>
> Les DLL sont désormais maintenues dans des dépôts séparés.

---

## 🗂️ Historique antérieur (monorepo initial)

> Les entrées suivantes concernent l’ancienne structure du projet
> avant la séparation en dépôts modulaires.

### 2025-11-19
#### Modifié
- Mise à jour du README.md

### 2025-09-26
#### Corrigé
- Mise à jour du README.md

### 2023-09-07
#### Ajouté
- Projet GalacticShrine.BaseDeDonnees

#### Supprimé
- Projet GalacticShrine.Toolkit fusionné dans GalacticShrine

### 2023-08-15
#### Ajouté
- Projet GalacticShrine.Configuration

### 2023-08-14
#### Modifié
- Projet Gs renommé en GalacticShrine
- Projet Gs.Toolkit renommé en GalacticShrine.Toolkit

#### Supprimé
- Projet Gs.Database
- Projet Gs.Toolkit.Update

### 2023-08-08
#### Ajouté
- Projet Gs.Database

### 2023-08-02
#### Supprimé
- Projet Gs.Toolkit.Terminal

#### Modifié
- Ajout des fichiers du projet Gs.Toolkit.Terminal dans le projet Gs

### 2023-07-31
#### Ajouté
- Projet Gs
- Projets Gs.Toolkit
- Projet Gs.Toolkit.Update
- Projet Gs.Toolkit.Terminal
