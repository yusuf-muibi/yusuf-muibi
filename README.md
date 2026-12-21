<h1 align="center">Yusuf Muibi</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2F81F7&center=true&vCenter=true&width=640&lines=Backend+Engineer;AI+Engineer;Project+Delivery+Lead;I+turn+data+into+decisions+and+ideas+into+shipped+software" alt="Backend Engineer, AI Engineer, Project Delivery Lead" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Based_in-Lagos,_Nigeria-2ea44f?style=flat-square" alt="Lagos, Nigeria" />
  <img src="https://img.shields.io/badge/Open_to-Backend_and_AI_engineering_roles-blue?style=flat-square" alt="Open to backend and AI engineering roles" />
</p>

<p align="center">
  <a href="https://yusuf-muibi.github.io"><b>Portfolio</b></a> |
  <a href="https://www.linkedin.com/in/yusufmuibi">LinkedIn</a> |
  <a href="mailto:muibiyusuf01@gmail.com">muibiyusuf01@gmail.com</a> |
  <a href="mailto:muibiyusuf@hotmail.com">muibiyusuf@hotmail.com</a> |
  <a href="https://curatelearn.com">CurateLearn</a>
</p>

---

## About me

I build backend systems and AI features, and I run the projects that get them shipped. By day I analyse operations data across 500+ telecom sites at **IHS Towers** and turn it into dashboards that management acts on. I also work as an **AI Software Engineer** at **Ace Embedded**, where I helped build and launch **CurateLearn**, a live AI platform that creates personalised learning paths.

I care about APIs that are easy to use, schemas that are easy to change, tests that catch mistakes early, and plans that people can follow.

## What I do

| Backend engineering | AI engineering | Project delivery |
| :--- | :--- | :--- |
| REST APIs in Python and Node.js | Language model features in real products | Scope, plan, build, ship, measure |
| JWT authentication and role based access | Turning free text into structured, validated data | Stakeholder and vendor coordination |
| PostgreSQL, MySQL, MongoDB, Redis | Background jobs and scheduled automation | Reporting to senior leadership |
| Migrations, Docker, automated tests | Mocked AI services so tests stay fast and repeatable | Evidence based decisions from data |

## How I build a backend

```mermaid
flowchart LR
    A[Client or webhook] --> B[API layer<br/>FastAPI, Flask, Express]
    B --> C{Authentication<br/>and validation}
    C -->|valid| D[Business logic]
    C -->|rejected| X[Clear JSON error]
    D --> E[(PostgreSQL, MySQL<br/>or MongoDB)]
    D --> F[Cache and queues<br/>Redis, Bull]
    D --> G[AI service<br/>Gemini]
    D --> H[Scheduler<br/>APScheduler]
    E --> I[Dashboards<br/>Power BI]
```

Every project below follows the same habits: secrets live in environment variables, schema changes go through migrations, errors return consistent JSON, and behaviour is covered by automated tests.

## How I deliver projects

```mermaid
flowchart LR
    A[1. Find the problem<br/>with real data] --> B[2. Agree scope<br/>with stakeholders]
    B --> C[3. Plan and<br/>assign owners]
    C --> D[4. Build in<br/>short cycles]
    D --> E[5. Test and<br/>review]
    E --> F[6. Ship]
    F --> G[7. Measure results<br/>and adjust]
    G --> A
```

**Project ORCA, IHS Towers.** Diesel supply to sites often did not last to the end of the cycle, and nobody could say which team or contractor was behind it. I led a small team to build a dashboard connected to the refuelling tracker. It shows variances by field team and by company, so management can approach teams with evidence and decide which regions to move between contractors. The data is internal, so no code is published.

**CurateLearn, Ace Embedded.** I helped take an AI learning platform from concept to a live product at [curatelearn.com](https://curatelearn.com), and I support its business strategy and growth planning.

**Community leadership.** Computer Engineering Department President at Federal Polytechnic Ilaro, running student welfare through the COVID 19 period with all safety measures observed. Member of the JCI team that organised a talk for secondary school students in Lagos on domestic and gender based violence.

I am working towards the CAPM certification to formalise my project management practice.

## Featured projects

See how each request is handled, step by step, on [my portfolio](https://yusuf-muibi.github.io).

| Project | What it does | Built with | Tests |
| :--- | :--- | :--- | :---: |
| [**PenVia API**](https://github.com/yusuf-muibi/penvia-backend) | Personal budgeting backend with registration, login, income split, spending limits and budget alerts. Exact decimal money and safe repeated requests. | Flask, PostgreSQL, SQLAlchemy, Alembic, JWT, Docker | 30 |
| [**Nurse ETR Agent**](https://github.com/yusuf-muibi/nurse-etr-agent) | AI agent that turns a nurse's message into patient records, vitals, prescriptions and appointments, with reminders sent to a chat webhook. | FastAPI, Gemini API, APScheduler, SQLite | 74 |
| [**ML Foundations**](https://github.com/yusuf-muibi/mlfoundations) | Neural networks rebuilt from class exercises, each compared with the simplest method that could do the job, plus a small search engine. | Python, TensorFlow, scikit-learn | 12 |
| [**Country Currency API**](https://github.com/yusuf-muibi/country-currency-api) | Combines country data with live exchange rates, estimates GDP, and serves filtered queries and a generated summary image. | FastAPI, SQLAlchemy, Pillow | 12 |
| [**Files Manager**](https://github.com/yusuf-muibi/alx-files_manager) | File and folder API with token authentication in Redis and background jobs for thumbnails and emails. | Node.js, Express, MongoDB, Redis, Bull | |
| [**ExpenseMonitor**](https://github.com/yusuf-muibi/ExpenseMonitor) | Team expense tracker with hashed passwords, per user data and a JSON API. I led the backend. | Flask, SQLAlchemy | 14 |
| [**String Analyzer**](https://github.com/yusuf-muibi/hng_stage1) | API that analyses strings and answers natural language style filter queries. | FastAPI | 9 |

<details>
<summary><b>In progress and internal work</b></summary>

<br/>

+ **Fake job listing detection system** (Rome Business School capstone): a system for detecting fraudulent job adverts, in development with a team.
+ **Project ORCA**: described above, internal to IHS Towers.
+ **CurateLearn platform**: commercial product, code not public.

</details>

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=py,js,flask,fastapi,nodejs,express&theme=dark" alt="Languages and frameworks" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,sqlite,mongodb,redis,docker,git,github,linux,bash&theme=dark" alt="Data and tools" />
</p>

| Area | Tools |
| :--- | :--- |
| Languages | Python, JavaScript, SQL |
| Backend | FastAPI, Flask, Node.js, Express, REST design, JWT authentication |
| Data | PostgreSQL, MySQL, SQLite, MongoDB, Redis, SQLAlchemy, Alembic, Power BI |
| AI and automation | Gemini API, OpenAI API, Hugging Face models, prompt driven data extraction, APScheduler, Bull queues |
| Machine learning (coursework) | TensorFlow, neural networks, computer vision, model training in Python |
| Quality and delivery | pytest, Mocha, Docker, Docker Compose, Gunicorn, Git |

## Education

+ **Executive Masters in Data Science Management**, Rome Business School Nigeria (in progress)
+ **ALX Software Engineering Programme**
+ **BSc Computer Science, First Class**, Ladoke Akintola University of Technology
+ **HND Computer Engineering, Distinction**, Federal Polytechnic Ilaro

## Let us talk

I am looking for backend and AI engineering roles where I can build reliable systems and own delivery. Write to me at [muibiyusuf01@gmail.com](mailto:muibiyusuf01@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/yusufmuibi).
