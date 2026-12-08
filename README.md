<p align="center">
  <img src="assets/banner.svg" alt="Leonardo Dimas — Quality Assurance Engineer. Web, API and mobile test automation." width="100%">
</p>

<p align="center">
  <strong>Software quality, from acceptance criteria to release.</strong><br>
  Web &nbsp;·&nbsp; API &nbsp;·&nbsp; Mobile &nbsp;·&nbsp; Performance
</p>

<p align="center">
  <a href="#selected-qa-projects">Explore my QA work</a> &nbsp; / &nbsp;
  <a href="README.pt-BR.md">Leia em português</a>
</p>

---

## Hi, I'm Leonardo

I'm a **Quality Assurance Engineer based in Brazil**, with **5 years of experience** in manual and automated testing across web, mobile, back-end and desktop applications.

My professional experience includes **CSP Tech, C6 Bank, 639App, Farmacias APP and Keener.io**. I work with acceptance criteria, regression testing, API validation, SQL checks and release validation, helping teams turn business requirements into testable behavior.

- **Test automation:** reusable tests for critical journeys, integrated into delivery pipelines.
- **Risk and traceability:** BDD/Gherkin scenarios, test plans and defect reporting connected to acceptance criteria.
- **Beyond the UI:** API integrations, database validation and performance testing.

## Tools I work with

| Area | Tools and practices |
| :--- | :--- |
| Web automation | Cypress · Playwright · Robot Framework |
| Mobile & desktop | Appium · Robot Framework · WinAppDriver |
| APIs & data | Postman · Newman · REST · SQL · MySQL · Azure SQL |
| Performance | k6 · JMeter |
| Delivery & collaboration | Git · CI/CD · Azure DevOps · Jira · Confluence · Zephyr Scale |
| Test design | BDD/Gherkin · Cucumber · TDD · Regression testing |

The projects below also demonstrate **JavaScript, TypeScript, WebdriverIO and GitHub Actions**. My Flutter work is presented separately as a development project.

## Selected QA projects

### 01 / Evidence-driven testing — OrangeHRM AI Audit

**Playwright · JavaScript · axe-core · Codex · GitHub Actions**

A contract-guided audit that connects browser observations to reproducible issues, Page Object regression tests and technical review comments. Findings are checked again in a clean browser context before publication.

**Look inside:** accessibility checks, validated case IDs, issue deduplication and unit tests for unsupported findings and unsafe review inputs. The deterministic `rules` mode is explicitly separate from AI-assisted decisions.

[Explore the repository](https://github.com/LeonardoDH/orangehrm-ai-audit) · [Read the documented evidence](https://github.com/LeonardoDH/orangehrm-ai-audit/blob/main/docs/validation.md)

### 02 / Back-end behavior — ServeRest API Tests

**Playwright · TypeScript · REST · GitHub Actions**

API tests covering user CRUD, login, required fields, duplicate email addresses and missing or invalid tokens on a protected endpoint. Test data is generated per run, with cleanup after the suite and HTML/JUnit reporting in CI.

**Look inside:** positive and negative scenarios, verification after updates and deletion, and explicit documentation of ServeRest's behavior. Rate-limit testing is opt-in and requires a compatible environment.

[Explore the repository](https://github.com/LeonardoDH/Desafio---Api) · [Read the test cases](https://github.com/LeonardoDH/Desafio---Api/tree/main/tests)

### 03 / Mobile journeys — Native Demo App Automation

**WebdriverIO · Appium · JavaScript · Mocha · Chai · Allure**

An Android automation project for WebdriverIO's native demo app, organized by feature: login, signup, forms and navigation. It combines Page Objects, data-driven scenarios and screenshots attached to failure reports.

**Look inside:** shared interaction helpers, test-data factories and environment-specific configuration. Android is the documented execution target; the iOS configuration is a reference. CI stabilization remains an improvement area.

[Explore the repository](https://github.com/LeonardoDH/native-demo-app-automation) · [Browse the features](https://github.com/LeonardoDH/native-demo-app-automation/tree/main/test/features)

### 04 / Web fundamentals — Signup with Playwright

**Playwright · JavaScript · Faker · GitHub Actions**

A focused registration example against Automation Exercise, using a Page Object, generated email addresses and an assertion that the user reaches a logged-in state. A compact example of how I separate browser interactions from a test scenario.

**Scope:** one happy-path flow; broader negative coverage and test-data cleanup are next improvements.

[Explore the repository](https://github.com/LeonardoDH/Playwright_CI-CD)

## Also building: application development

**[Hatsune Task / taskflow](https://github.com/LeonardoDH/taskflow)** — a personal task-management app built with **Flutter, Dart, Firebase and Provider**. It includes authentication, task CRUD, priorities, filters and Firestore streams, organized into data, state and presentation layers by feature.

This is a development portfolio project. Automated tests need to be updated to match the app, and deployment security rules need independent validation before production use.

## Get in touch

Open to QA, test automation and software quality roles, including international teams.

<p align="center">
  <a href="https://www.linkedin.com/in/leonardo-dimas-5a23251bb/"><img src="https://img.shields.io/badge/LinkedIn-Leonardo%20Dimas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn: Leonardo Dimas"></a>
  <a href="mailto:leonardo.dimasdh@gmail.com"><img src="https://img.shields.io/badge/Email-leonardo.dimasdh%40gmail.com-0F766E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email: leonardo.dimasdh@gmail.com"></a>
</p>

---

<p align="center"><strong>Clear requirements. Reproducible evidence. Informed releases.</strong></p>
