<img src="assets/header.png" width="100%" alt="Pierre-Eric Tessa, Tech Lead .NET and Senior Software Engineer. Modernising business-critical .NET platforms without interruption: .NET Framework 4.x to .NET 10, Angular 8 to Angular 22, one tested and reversible step at a time."/>

<p align="center">
  <a href="https://tessa-pierre-eric.fr"><b>Portfolio ↗</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://www.linkedin.com/in/pierre-eric-tessa"><b>LinkedIn ↗</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://tessa-pierre-eric.fr/cv-pierre-eric-tessa.pdf"><b>CV (PDF, French) ↗</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="mailto:pierretessa@live.fr"><b>Email ↗</b></a>
</p>

<p align="center">Geneva, Switzerland · Swiss B permit · French and English</p>

<p align="center">
  <a href="#about">About</a> · <a href="#start-here">Start here</a> · <a href="#open-source">Open source</a> · <a href="#experience">Experience</a> · <a href="#what-i-do">What I do</a> · <a href="#stack">Stack</a> · <a href="#recommendations">Recommendations</a> · <a href="#contact">Contact</a>
</p>

<p align="center"><sub>🇫🇷 Version française en bas de page.</sub></p>

## About

I'm a Tech Lead .NET based in Geneva. Since 2017, my common thread has been taking over applications in production and bringing them, step by step, to current versions, without ever stopping the service. Nearly ten years on production systems, in the Geneva public sector, certification, insurance and commodity trading.

How I test: TDD on business logic with xUnit, integration tests against real databases with Testcontainers, and on legacy code, tests that freeze the current behaviour before porting it.

AI is part of my tooling, with strict guardrails: my own setup for coding agents (skills, hooks, architecture and testing conventions), used on my personal projects. It speeds up execution; architecture, tests and review stay in my hands.

<table>
<tr>
<td align="center" width="25%"><h3>20 s → 200 ms</h3><sub>Critical pages, same data, same infra</sub></td>
<td align="center" width="25%"><h3>−80%</h3><sub>Azure bill, in 2 months, same business, same features</sub></td>
<td align="center" width="25%"><h3>E → A</h3><sub>SonarQube rating on a critical platform</sub></td>
<td align="center" width="25%"><h3>0</h3><sub>Major production incidents over the whole period</sub></td>
</tr>
</table>

<sub>ASSUREA, 2022–2024. At the State of Geneva (OCSIN): from 10 to 1,100 automated tests, 97% coverage.</sub>

## Start here

| Project | Engineering question |
|---|---|
| [Testcontainers for .NET · PR #1844](https://github.com/testcontainers/testcontainers-dotnet/pull/1844) <sub>merged</sub> | How can one CI pipeline test a .NET library against more than one container runtime, Docker and Podman? |
| [dotnet-angular-saas-starter](https://github.com/Nossiffe/dotnet-angular-saas-starter) | What does a multi-tenant .NET 11 / Angular 22 SaaS look like when every change must pass blocking quality and security gates? |
| [dotnet-fedora-feasibility](https://github.com/Nossiffe/dotnet-fedora-feasibility) | Can a .NET desktop application (Pinta) be built inside Fedora, without network, from source only? |
| [PipeImmo case study](https://tessa-pierre-eric.fr/pipeimmo.html) | What does it take to design, build and run a SaaS alone, from architecture to production? <sub>Shut down by choice; demo on request.</sub> |

<details>
<summary><b>More about these projects</b></summary>

<br/>

**dotnet-angular-saas-starter** · Multi-tenant SaaS starter in .NET 11, Angular 22 and PostgreSQL 17: Clean Architecture, DDD and CQRS, a transactional outbox, secure defaults. Every change has to pass blocking CI gates, including analyzers, architecture tests, mutation testing of the Domain, a dependency audit, secret scanning and workflow linting, plus a CodeQL analysis. 🤖 *[Built with an AI coding agent under strict guardrails](https://github.com/Nossiffe/dotnet-angular-saas-starter#built-with-an-ai-coding-agent-under-strict-guardrails)*

**PipeImmo** · SaaS CRM for independent real estate agents, designed, built and operated alone up to an open beta in production, then shut down by choice. .NET 10 (REST API + real-time SignalR) · PostgreSQL · Angular 22 installable PWA (offline, native push) · Docker · OVHcloud (France) · GDPR compliant. Kanban pipeline, automated follow-ups, transcribed voice notes, AI home staging, e-signature, DVF market data, Stripe. It now runs in a demo environment: guided demo on request. 🔒 Private source code, read-only access available on request for interviews.

</details>

## Open source

**[Testcontainers for .NET](https://github.com/testcontainers/testcontainers-dotnet)** · [Merged pull request](https://github.com/testcontainers/testcontainers-dotnet/pull/1844) that prepares the CI to run the tests against more than one container runtime, starting with Podman on Linux.

**[Fedora](https://fedoraproject.org)** · Bringing the Pinta image editor back to Fedora, built from source without network: [package review request](https://bugzilla.redhat.com/show_bug.cgi?id=2599945), [public feasibility study](https://github.com/Nossiffe/dotnet-fedora-feasibility), and a [question to the Packaging Committee](https://forge.fedoraproject.org/packaging/guidelines/issues/1590) on where .NET applications should install their files. Along the way, I reported a .NET SDK version mismatch that broke offline builds in Rawhide, then that its fix was held back by a failing gating test; a Fedora .NET maintainer [waived the test within minutes](https://lists.fedoraproject.org/archives/list/dotnet-sig@lists.fedoraproject.org/message/PDENR7R2TSLMBFSD7W5GRRBXA53J2KA4/) so the fix could land. Also an [informal package review](https://bugzilla.redhat.com/show_bug.cgi?id=2591686#c8).

**[Cockpit](https://github.com/cockpit-project/cockpit-podman)** and **[Anaconda](https://github.com/rhinstaller/anaconda-webui)** · Pull requests in review on the Podman page of the Cockpit web console ([#2769](https://github.com/cockpit-project/cockpit-podman/pull/2769), [#2771](https://github.com/cockpit-project/cockpit-podman/pull/2771)) and on Fedora's web installer ([#1628](https://github.com/rhinstaller/anaconda-webui/pull/1628)).

**[AzerothCore](https://github.com/azerothcore/azerothcore-wotlk)** and **[cMaNGOS](https://github.com/cmangos)** · Open-source MMO server emulators in C++ / SQL: database and scripting fixes reviewed and merged by the maintainers, [a C++ core fix with unit tests](https://github.com/azerothcore/azerothcore-wotlk/pull/27953), and [merged pull requests in cMaNGOS](https://github.com/search?q=org%3Acmangos+author%3ANossiffe+is%3Amerged&type=pullrequests).

[![Merged pull requests in AzerothCore](https://img.shields.io/github/issues-search/azerothcore/azerothcore-wotlk?query=is%3Apr%20is%3Amerged%20author%3ANossiffe&style=flat-square&labelColor=05070D&color=3987E5&label=AzerothCore%20merged%20PRs)](https://github.com/azerothcore/azerothcore-wotlk/pulls?q=is%3Apr+author%3ANossiffe+is%3Amerged)

## Experience

**Tech Lead .NET · Hortis, mission at OCSIN, State of Geneva** <sub>Sept. 2025 – present · Geneva</sub><br/>
Leading the full rewrite of a critical hardware inventory application in **.NET MAUI**, **.NET 6 → 8** migration, Clean Architecture, DDD / TDD / MVVM / SOLID. Built a testing culture: from **10 to 1,100 automated tests**, **97%** coverage. Advanced planning tool for asset management, used by 4 sectors (React front end, Oracle).

**Senior Software Engineer · SQLI, mission at SGS** <sub>Dec. 2024 – Sept. 2025 · Geneva</sub><br/>
Modernisation of an international platform: **Angular 14 → 19**, **Electron 24 → 36**, move to SDK-style .NET projects and .NET 9 feasibility audit, on a critical application, with no service interruption.

**Senior then Staff Software Engineer / Tech Lead · ASSUREA (Meilleurtaux)** <sub>June 2022 – Dec. 2024 · Paris</sub><br/>
Fast-growing insurance platform used by 2,000+ brokers. Joined a two-person team in the middle of a crisis, with a CTO change along the way. Left behind 2 autonomous teams. **Angular 8 → 15**, DDD / CQRS. [Case study](https://tessa-pierre-eric.fr/etude-de-cas-assurea.html) <sub>(French)</sub>

<details>
<summary><b>ASSUREA, before and after</b></summary>

<br/>

| Before | After |
|---|---|
| Pages taking **20 seconds** to load | **200 ms**, same data, same infra |
| **Sonar E** code quality (critical) | **Sonar A** |
| Uncontrolled Azure bill | **−80% in 2 months**, same business, same features |
| Secrets in plain text in the code | Azure Key Vaults in place |
| 2 people | 2 teams of 4 devs + 1 PO each |

Zero major production incidents over the whole period.

</details>

<details>
<summary><b>Earlier</b></summary>

<br/>

**Kinougarde & Complétude** <sub>Sept. 2019 – June 2022 · Lyon</sub> · Angular 4 → 14 and PrimeNG 4 → 14, SQL Server optimisation on large business workloads.<br/>
**Orange Applications for Business** <sub>Nov. 2018 – Sept. 2019 · Lyon</sub> · Angular 4 → 5.2, Angular Material, Microsoft Teams virtual assistant.<br/>
**Avanade, mission at Louis Dreyfus Company** <sub>July 2017 – Oct. 2018 · Lyon</sub> · .NET business modules on a critical internal platform, Entity Framework, LINQ.

**Education** · M.Sc. in Computer Science, SUPINFO International University (2018)

</details>

## What I do

<table>
<tr>
<td width="33%" valign="top"><sub>01</sub><br/><b>Regain control of a drifting production system</b><br/><br/>SQL and EF Core performance, secrets and Key Vault, Azure costs and sizing, a quality gate in CI.</td>
<td width="33%" valign="top"><sub>02</sub><br/><b>Migrate without a big bang or a production freeze</b><br/><br/>.NET Framework to .NET 8 / 10, major Angular upgrades, Electron, .NET MAUI, non-regression tests.</td>
<td width="33%" valign="top"><sub>03</sub><br/><b>Structure the architecture and the team</b><br/><br/>Clean Architecture, DDD and CQRS aligned with the business, standards, code reviews, ADRs, hiring and upskilling.</td>
</tr>
</table>

## Stack

**Backend** ·
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_Framework_→_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![MAUI](https://img.shields.io/badge/.NET_MAUI-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white)
&nbsp;·&nbsp; DDD · CQRS · Clean Architecture · Service Bus

**Frontend** ·
![Angular](https://img.shields.io/badge/Angular_4_→_22-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=flat-square&logo=reactivex&logoColor=white)
![Material](https://img.shields.io/badge/Angular_Material-757575?style=flat-square&logo=angular&logoColor=white)
![PrimeNG](https://img.shields.io/badge/PrimeNG-DD0031?style=flat-square)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)

**Data** ·
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![Azure SQL](https://img.shields.io/badge/Azure_SQL-0078D4?style=flat-square)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Cosmos DB](https://img.shields.io/badge/Cosmos_DB-0078D4?style=flat-square)

**Cloud & DevOps** ·
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)

## Recommendations

<sub>Excerpts from LinkedIn recommendations, in the original French. [Read them in full ↗](https://www.linkedin.com/in/pierre-eric-tessa/details/recommendations/)</sub>

> *« […] Pierre-Éric s'est rapidement distingué par son excellente maîtrise technique et sa grande maturité professionnelle. […] il s'est imposé comme un véritable référent technique. »*<br/>
> **Charles Nodari** · Senior Account Manager, my direct manager (2026)

> *« Ses connaissances de C#/SQLServer et d'Angular/Typescript ont été un atout précieux dans l'équipe. Ses qualités techniques et son engagement permettent également à Pierre-Eric d'avoir une très bonne délivrabilité. »*<br/>
> **Antoine Jéhanno** · CTO, Product & Engineering Leader, my direct manager (2024)

<details>
<summary><b>More recommendations</b></summary>

<br/>

> *« […] vigilant sur les aspects sécurité et performances, il a aussi une capacité à accompagner les équipes et les tirer vers le haut en tant que Staff Engineer. »*<br/>
> **Nabil AL** · engineer, I was senior to him (2024)

> *« Grâce à ses interventions au niveau de l'optimisation du code, il a réussi à réduire fortement la facture Cloud du client durant sa mission ! […] Je recommande vraiment ce profil comme poste de tech lead ! »*<br/>
> **Gilles Tourreau** · Tech Lead, Azure & .NET, worked with me in a different team (2023)

</details>

## Contact

**Website** · [tessa-pierre-eric.fr](https://tessa-pierre-eric.fr)<br/>
**LinkedIn** · [in/pierre-eric-tessa](https://www.linkedin.com/in/pierre-eric-tessa)<br/>
**Email** · [pierretessa@live.fr](mailto:pierretessa@live.fr)<br/>
**Location** · Geneva · Swiss B permit · Switzerland & neighbouring France

<sub>Most of my work lives in my employers' private repositories. Public code only shows the tip of the iceberg.</sub>

> *The goal isn't just to keep production running today, it's to leave a healthy, understandable and livable stack for tomorrow's team.*

---

<details>
<summary>🇫🇷 <b>Version française</b></summary>

<br/>

**Tech Lead .NET · Genève · Permis B · Français et anglais**

Je suis tech lead .NET, basé à Genève. Mon fil rouge depuis 2017 : reprendre des applications en production et les amener, étape par étape, sur les versions courantes, sans jamais arrêter le service. Près de dix ans sur des systèmes en production, dans le secteur public genevois, la certification, l'assurance et le négoce.

Ma façon de tester : TDD sur la logique métier avec xUnit, tests d'intégration sur de vraies bases de données grâce à Testcontainers et, sur du code legacy, des tests qui figent le comportement avant de le porter.

L'IA fait partie de mon outillage, dans un cadre strict : un socle maison pour agents de code (skills, hooks, conventions d'architecture et de tests), utilisé sur mes projets personnels. Elle accélère l'exécution ; l'architecture, les tests et la revue restent sous contrôle.

**En chiffres** · pages critiques de 20 s à 200 ms · facture Azure −80 % en 2 mois · SonarQube de E à A · zéro incident majeur en production (ASSUREA, 2022–2024) · à l'État de Genève (OCSIN), de 10 à 1 100 tests automatisés, 97 % de couverture.

### Par où commencer

- **[Testcontainers for .NET · PR #1844](https://github.com/testcontainers/testcontainers-dotnet/pull/1844)** (fusionnée) : faire tourner les tests d'une bibliothèque .NET sur plusieurs moteurs de conteneurs, Docker et Podman.
- **[dotnet-angular-saas-starter](https://github.com/Nossiffe/dotnet-angular-saas-starter)** : un SaaS multi-tenant en .NET 11 et Angular 22, où chaque changement passe des contrôles qualité et sécurité bloquants.
- **[dotnet-fedora-feasibility](https://github.com/Nossiffe/dotnet-fedora-feasibility)** : construire une application de bureau .NET (Pinta) dans Fedora, sans réseau, uniquement depuis les sources.
- **[Étude de cas PipeImmo](https://tessa-pierre-eric.fr/pipeimmo.html)** : un SaaS conçu, développé et exploité seul, de l'architecture à la production en bêta ouverte, puis arrêté volontairement ; démo sur demande.

Le starter : Clean Architecture, DDD et CQRS, outbox transactionnelle, sécurité par défaut ; chaque changement doit passer des contrôles CI bloquants (analyseurs, tests d'architecture, mutation testing du Domain, audit des dépendances, détection de secrets, lint des workflows) et une analyse CodeQL. 🤖 *[Développé avec un agent de code IA, sous des garde-fous stricts](https://github.com/Nossiffe/dotnet-angular-saas-starter#built-with-an-ai-coding-agent-under-strict-guardrails)*. PipeImmo : .NET 10 (API REST + SignalR) · PostgreSQL · Angular 22 en PWA · Docker · OVHcloud (France) · conforme RGPD ; il tourne aujourd'hui en environnement de démo, démo guidée sur demande. 🔒 Code source privé, accès en lecture possible sur demande pour un entretien.

### Open source

**Testcontainers for .NET** · [pull request fusionnée](https://github.com/testcontainers/testcontainers-dotnet/pull/1844) qui prépare la CI à lancer les tests sur plusieurs moteurs de conteneurs, en commençant par Podman sous Linux.

**Fedora** · retour de l'éditeur d'images Pinta dans Fedora, construit depuis les sources sans réseau : [demande de revue du paquet](https://bugzilla.redhat.com/show_bug.cgi?id=2599945), [étude de faisabilité publique](https://github.com/Nossiffe/dotnet-fedora-feasibility), [question au comité des règles d'empaquetage](https://forge.fedoraproject.org/packaging/guidelines/issues/1590) sur l'endroit où une application .NET doit installer ses fichiers. En chemin, j'ai signalé un décalage de versions du SDK .NET qui cassait les constructions hors ligne dans Rawhide, puis que sa correction était bloquée par un test automatique en échec ; un mainteneur .NET de Fedora [a levé ce test en quelques minutes](https://lists.fedoraproject.org/archives/list/dotnet-sig@lists.fedoraproject.org/message/PDENR7R2TSLMBFSD7W5GRRBXA53J2KA4/) pour que la correction passe. Aussi une [revue de paquet informelle](https://bugzilla.redhat.com/show_bug.cgi?id=2591686#c8).

**Cockpit et Anaconda** · pull requests en revue sur la page Podman de la console web Cockpit ([#2769](https://github.com/cockpit-project/cockpit-podman/pull/2769), [#2771](https://github.com/cockpit-project/cockpit-podman/pull/2771)) et sur l'installateur web de Fedora ([#1628](https://github.com/rhinstaller/anaconda-webui/pull/1628)).

**AzerothCore et cMaNGOS** · émulateurs de serveurs MMO open source en C++ / SQL : corrections de base de données et de scripts relues et fusionnées par les mainteneurs, [un correctif C++ du cœur avec des tests unitaires](https://github.com/azerothcore/azerothcore-wotlk/pull/27953) et [des pull requests fusionnées dans cMaNGOS](https://github.com/search?q=org%3Acmangos+author%3ANossiffe+is%3Amerged&type=pullrequests).

### Expérience

**Tech Lead .NET · Hortis, mission à l'OCSIN, État de Genève** (sept. 2025 – aujourd'hui) · refonte complète d'une application critique de gestion d'inventaire matériel en **.NET MAUI**, migration **.NET 6 → 8**, Clean Architecture, DDD / TDD / MVVM / SOLID ; culture de test de **10 à 1 100 tests automatisés**, **97 %** de couverture ; outil de plannings avancés pour la gestion des actifs, utilisé par 4 secteurs (front React, Oracle).

**Senior Software Engineer · SQLI, mission chez SGS** (déc. 2024 – sept. 2025) · modernisation d'une plateforme internationale : **Angular 14 → 19**, **Electron 24 → 36**, passage des projets .NET au format SDK-style et audit de faisabilité .NET 9, sans interruption de service.

**Senior puis Staff Software Engineer / Tech Lead · ASSUREA (Meilleurtaux)** (juin 2022 – déc. 2024) · plateforme d'assurance pour 2 000+ courtiers. Arrivé à 2 dans le chaos, changement de CTO en cours de route, reparti avec 2 équipes autonomes. Pages de 20 s à 200 ms, Sonar E → A, facture Azure −80 % en 2 mois, Key Vaults Azure en place, de 2 personnes à 2 équipes de 4 devs + 1 PO, zéro incident majeur en production. [Étude de cas](https://tessa-pierre-eric.fr/etude-de-cas-assurea.html).

**Avant** · Kinougarde & Complétude, Lyon (Angular 4 → 14, PrimeNG) · Orange Applications for Business, Lyon (Angular 4 → 5.2) · Avanade, mission chez Louis Dreyfus Company (.NET, Entity Framework). **Formation** · M.Sc. Informatique, SUPINFO International University (2018).

### Ce que je fais

**01 · Reprendre le contrôle d'une prod qui dérive** · performance SQL et EF Core, secrets et Key Vault, coûts et dimensionnement Azure, quality gate en CI.<br/>
**02 · Migrer sans big bang ni gel de la prod** · .NET Framework vers .NET 8 / 10, montées de versions Angular majeures, Electron, .NET MAUI, tests de non-régression.<br/>
**03 · Structurer l'architecture et l'équipe** · Clean Architecture, DDD et CQRS alignés sur le métier, standards, revues de code, ADR, recrutement et montée en compétence.

### Me contacter

**Site** · [tessa-pierre-eric.fr](https://tessa-pierre-eric.fr) · **LinkedIn** · [in/pierre-eric-tessa](https://www.linkedin.com/in/pierre-eric-tessa) · **Email** · [pierretessa@live.fr](mailto:pierretessa@live.fr)<br/>
**Localisation** · Genève · Permis B · Suisse & France voisine

<sub>L'essentiel de mon travail vit dans les dépôts privés de mes employeurs. Le code public ne montre que la partie émergée.</sub>

> *L'objectif, ce n'est pas juste de faire tourner la prod aujourd'hui, c'est de laisser une stack saine, compréhensible et vivable pour l'équipe de demain.*

</details>

<img src="assets/footer.png" width="100%" alt=""/>
