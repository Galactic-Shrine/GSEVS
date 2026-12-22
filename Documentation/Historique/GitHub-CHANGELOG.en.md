# Changelog

This file documents the evolution of the **Galactic-Shrine Environment for Visual Studio (GSEVS)** project.

---

## [Unreleased]

### Added

- Complete project restructuring as an **orchestrator repository**
- Separation of modules into independent repositories (DLLs)
- Multilingual documentation (FR / EN)
- Dynamic generation of Visual Studio solutions (`.sln` / `.slnx`)
- Preparation for the integration of the GSEVS CLI

### Changed

- Complete README refactoring
- Harmonization of LICENSE, CODE_OF_CONDUCT, and documentation files

---

## 🧭 Architectural transition (2025)

> ⚠️ **Major change**
>
> Starting in late 2025, the project evolved from a **monorepo directly containing DLLs**
> into a **main orchestrator repository (GSEVS)** responsible for:
>
> - centralizing global configuration
> - orchestrating external modules
> - dynamically generating Visual Studio solutions
>
> DLLs are now maintained in separate repositories.

---

## 🗂️ Previous history (initial monorepo)

> The following entries relate to the project structure
> before the transition to modular repositories.

### 2025-11-19
#### Changed
- README.md updated

### 2025-09-26
#### Fixed
- README.md updated

### 2023-09-07
#### Added
- GalacticShrine.BaseDeDonnees project

#### Removed
- GalacticShrine.Toolkit project merged into GalacticShrine

### 2023-08-15
#### Added
- GalacticShrine.Configuration project

### 2023-08-14
#### Changed
- Gs project renamed to GalacticShrine
- Gs.Toolkit project renamed to GalacticShrine.Toolkit

#### Removed
- Gs.Database project
- Gs.Toolkit.Update project

### 2023-08-08
#### Added
- Gs.Database project

### 2023-08-02
#### Removed
- Gs.Toolkit.Terminal project

#### Changed
- Gs.Toolkit.Terminal files merged into Gs project

### 2023-07-31
#### Added
- Gs project
- Gs.Toolkit projects
- Gs.Toolkit.Update project
- Gs.Toolkit.Terminal project
