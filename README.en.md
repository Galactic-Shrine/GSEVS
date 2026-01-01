<center>
  <img src="http://stargate.galactique.free.fr/Galactic-Shrine/Logos/1.3.1.png" alt="Logo" width="700" height="150" /><br/>
</center>

# G.S.E.V.S. – Galactic-Shrine Environment for Visual Studio *(GSEVS – .NET 8 / 9 / 10)*

GSEVS is the **main orchestration repository** of the *Galactic-Shrine* environment, designed for building **.NET applications and libraries** using **Visual Studio**.

> **Note**  
> `G.S.E.V.S.` is the official project name.  
> `GSEVS` is used as the technical name (repositories, directories, CLI).

This repository **does not directly contain DLL source code**, but instead provides:

- the global project structure
- shared build rules
- documentation
- scripts
- tools required for dynamic module assembly

---

## 🎯 Project Goals

- Provide a **modular and scalable environment**
- Enable working with **a large number of independent DLLs**
- Automatically generate:
  - Visual Studio solutions (`.sln` / `.slnx`)
  - based on the actual modules in use
- Prepare the integration of a **GSEVS CLI** to orchestrate:
  - module downloading
  - dependency management
  - solution generation

---

## 🧩 Overall Architecture

- **Main repository (this repository)**  
  - documentation
  - licenses
  - scripts
  - global configuration (`Directory.Build.props`)
  - CLI (coming soon)

- **Module repositories (separate)**  
  Examples:
  - `GSEVS-EN-GalacticShrine`
  - `GSEVS-EN-GalacticShrine-Configuration`
  - etc.

Each module is an independent DLL with its own `.csproj` file.

---

## 🛠️ Solution Generation

The following files are **not versioned in this repository**:

- `.sln`
- `.slnx`

They are intended to be **generated automatically** based on:

- selected modules
- required dependencies
- the chosen configuration (via CLI or scripts)

---

## 📦 Technologies

- .NET 8 / 9 / 10
- C#
- Visual Studio
- Git / GitHub
- GitHub Actions
- GSEVS CLI *(coming soon)*

---

## 📄 Branches

> The list of branches will be documented here.

---

## 👥 Contributors

If you encounter an issue with another participant, please refer to the  
[CODE OF CONDUCT](CODE_OF_CONDUCT.en.md).

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

---

## 📜 License

This project is licensed under the **Mozilla Public License 2.0**.

➡️ See the [LICENSE](LICENSE.en.md) file for details.
