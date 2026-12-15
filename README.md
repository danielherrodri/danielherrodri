<div align="center">

<img src="assets/profile-hero.svg" alt="Daniel Rodríguez Herrera, backend and integration engineer. I design backend systems that keep working when a provider fails, load spikes or operations change." width="100%"/>

<br/>

**Backend engineering** · **Systems integration** · **Growing into technical leadership**

[![Portfolio](https://img.shields.io/badge/Portfolio-danielherrodri.tech-111418?style=flat-square)](https://danielherrodri.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-111418?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-rodriguez-herrera)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-111418?style=flat-square&logo=gmail&logoColor=white)](mailto:daniel199907@gmail.com)
![Based in](https://img.shields.io/badge/Based%20in-Cuernavaca%2C%20Mexico-FF5A1F?style=flat-square)

</div>

---

## About me

I'm a **backend and integration engineer**. I design backend systems that keep working when a provider fails, load spikes, or operations change.

I've been building software since **2021**, first at **izzi telecom** and now at **BBVA Technology**. Most of my work starts with an operational problem: an incident, a manual hand-off, or two systems that don't talk to each other. I trace the root cause, map the business rules, make the design decision, and check the result.

I'm working toward **leading technical initiatives**: writing the design, weighing the trade-offs, and taking it to production with the team.

## What I work on

| Focus | How I approach it |
| :-- | :-- |
| **Backend services** | REST APIs, relational data models, queues, and the business rules behind them |
| **Systems integration** | Connecting services and providers so data moves without manual hand-offs |
| **Reliability under failure** | Root-cause analysis, retries, the Outbox pattern, and controls for when a provider fails |
| **Performance under load** | Making heavy queries lighter and less frequent so operations hold at peak hours |
| **Design decisions** | Short design docs: context, decision, what I ruled out, and what it costs |

## Professional experience

### BBVA Technology <sub>2024 – Present</sub>

**Backend engineering · Integration · Operational reliability**

- Redesigned how a bulk notification service handles failures. The provider got saturated and answered 429, and failed notifications were lost without a trace. I proposed storing each notification in an **Outbox, in the same transaction as the change**, and dispatching it at the pace the provider can handle. **My lead approved it, and it now runs in part of the modules.**
- Trace incidents across applications, APIs, and operational workflows to their causes, and turn improvement proposals into working software.

### izzi telecom <sub>2021 – 2024</sub>

**Backend and full-stack development · Internal business applications**

- Built, on my own, the **activity assignment system** the call center used nationwide. Work came in from Excel or the database, and each manager split it with their own rules. The system assigns by each manager's rules, only to available agents, with a required close for every ticket.
- Kept **collections running at peak hours without new servers**. Reports and call assignment were saturating the infrastructure, so I made the heaviest queries lighter and less frequent, and spread the records so assignments didn't lock up.
- Developed and maintained internal applications across backend, databases, and web interfaces using Laravel, PHP, JavaScript, Node.js, Vue.js, MySQL, and SQL Server.

## Featured projects

### 01 / Nexo

**SaaS for professional practices in Mexico** · *In development*

A modular platform for independent dental and accounting practices, shaped by conversations about appointments, fees, documents, and collaboration.

I lead product definition, priorities, acceptance criteria, and delivery review. Development combines a navigable prototype, backend work, and automated checks, with attention to permissions, straightforward workflows, and controlled operating costs.

`Python` · `FastAPI` · `PostgreSQL` · `JavaScript` · `Firebase Authentication` · `Playwright` · `GitHub Actions`

**Current status:** In development and commercial validation. Private repository; not a production service.

### 02 / Shalom

**Community software · Volunteer initiative** · *In development*

Software for **Iglesia Cristiana Shalom** covering children's ministry workflows and a broader platform for families, volunteers, and administrators.

The work includes an existing **QR attendance system for Shalom Kids** and a separate **community platform prototype**. I lead requirements, workflow design, development with AI assistance, documentation, and usability review.

The public walkthrough uses fictional data. The future React/Django foundation is separate from — and does **not yet replace** — the operational Kids system.

`Google Apps Script` · `Python` · `Django REST Framework` · `PostgreSQL` · `React` · `TypeScript` · `Playwright` · `Docker`

**Explore:** [Platform walkthrough](https://danielherrodri.github.io/shalom-plataforma/bosquejo.html) · [Public demo](https://danielherrodri.github.io/shalom-plataforma/)

**Current status:** Public prototype and version 1 foundation in development; source repository is private.

### 03 / AI-assisted development methodology

**Reusable engineering workflow** · *Open repository*

A reusable template built from lessons learned in my own projects. It separates implementation from independent review and brings together project-control documents, decision records, CI checks, release automation, and configuration validation.

AI helps execute the work; **I define the goals, acceptance criteria, evidence, and final delivery decisions**.

`Markdown` · `Python` · `GitHub Actions`

**Explore:** [Repository and methodology (Spanish)](https://github.com/danielherrodri/plantilla-metodologia-desarrollo-ia)

## Technical toolkit

Tools I've used across professional work and independent projects:

| Area | Technologies |
| :-- | :-- |
| **Languages** | Java · Python · PHP · JavaScript · TypeScript · SQL |
| **Backend** | Laravel · Django · Django REST Framework · FastAPI · Node.js |
| **Frontend** | HTML · CSS · Vue.js · React · Vite |
| **Databases** | MySQL · SQL Server · PostgreSQL |
| **Quality & delivery** | Playwright · Git · GitHub Actions · Docker |
| **Cloud & identity** | Google Cloud · Cloud Run · Firebase Authentication |

## Beyond code

I run **[NoMeVendasHumo.mx](https://instagram.com/nomevendashumo.mx)**, a Spanish-language project about fabrics, materials, and build quality. I explore what products are made of and whether their construction supports their marketing claims.

That curiosity carries over to engineering: **understand how something works, then check the evidence.**

---

<div align="center">

**[danielherrodri.tech](https://danielherrodri.tech)** · [LinkedIn](https://www.linkedin.com/in/daniel-rodriguez-herrera) · Cuernavaca, Morelos, Mexico

</div>
