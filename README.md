<div align="center">

<img width="100%" src="assets/header.svg" alt="Tzivi Rotberd, Full Stack Developer" />

<br/>

<img src="assets/badge-role.svg" alt="Full Stack Developer" />
<img src="assets/badge-degree.svg" alt="Software Engineering, GPA 94" />
<img src="assets/badge-agile.svg" alt="Agile and Code Review" />

<br/><br/>

<a href="mailto:tzivi65@gmail.com"><img src="assets/btn-email.svg" alt="Email" /></a>
<a href="https://github.com/Tzivi-git"><img src="assets/btn-github.svg" alt="GitHub" /></a>
<a href="https://YOUR-PORTFOLIO-LINK"><img src="assets/btn-portfolio.svg" alt="Portfolio" /></a>

<br/><br/>

<img width="100%" src="assets/at-a-glance.svg" alt="At a glance" />

</div>

<br/>

## ✨ About Me

I'm a **Full Stack Developer** who loves building complete systems, from the database schema and backend APIs to a polished, responsive interface. I'm a **Software Engineering graduate with high honors** (GPA 94), and I join existing projects fast: I read the code deeply, learn new tools on my own, and keep looking for ways to improve what's already there.

I bring **systems thinking**, high motivation, and strong teamwork, together with independence and a real sense of ownership.

```ts
const tzivi = {
  role: "Full Stack Developer",
  education: "Software Engineering, Practical Engineer (Mahat), GPA 94",
  backendHome: [".NET Core", "C#", "Python (Flask)", "Node.js"],
  frontendHome: ["Angular", "TypeScript", "React"],
  worksBest: ["Agile teams", "Code Review", "Layered Architecture"],
  superpowers: [
    "Fast onboarding into existing codebases",
    "Self-driven learning of new tech",
    "Systems thinking",
  ],
  languages: { Hebrew: "native", English: "advanced" },
  currentlyExploring: ["AI & Machine Learning", "Algorithms & Data Structures"],
  openTo: "Full Stack roles where I can build, learn and grow 🚀",
};
```

<br/>

## 🛠️ Tech Stack

<div align="center">

**⚙️ Backend**<br/>
<img src="assets/stack-backend.svg" alt="Backend technologies" />

**🎨 Frontend**<br/>
<img src="assets/stack-frontend.svg" alt="Frontend technologies" />

**🗄️ Databases**<br/>
<img src="assets/stack-database.svg" alt="Databases" />

**🧰 Tools**<br/>
<img src="assets/stack-tools.svg" alt="Tools" />

**📚 Familiar with (from studies)**<br/>
<img src="assets/stack-familiar.svg" alt="Familiar with" />

</div>

<details>
<summary><b>📋 Full skills list (click to expand)</b></summary>
<br/>

| Area | Details |
|:--|:--|
| **Backend** | C# (.NET Core), EF Core, LINQ, Python (Flask), Node.js |
| **Frontend** | Angular, TypeScript, PrimeNG, React, HTML5, CSS3/SCSS |
| **Databases** | Oracle, SQL Server, MySQL, SQLite, Redis |
| **Tools** | Git, Azure DevOps, Swagger, Postman, Docker, Figma |
| **Practices** | Agile, Code Review, Layered Architecture, Dependency Injection |
| **From studies** | Java, MongoDB, AWS, Linux, WinForms |

</details>

<br/>

## 💼 Professional Experience

### 🏛️ Practicum, Full Stack Developer · Israel Ministry of Education
`08/2026 – 11/2026` · 3 months · Agile team of 9 developers

<table>
<tr>
<td width="50%" valign="top">

#### 🎨 Client Side
- Built features in **Angular** and **TypeScript** with **PrimeNG** components
- **Reactive Forms** and state management with **Signals**
- Implemented screens from **Figma** designs
- Extended shared team components **without breaking existing screens**

</td>
<td width="50%" valign="top">

#### ⚙️ Server Side
- Developed endpoints in **.NET Web API** and **C#**
- **Layered architecture**: Controller → Service → Repository
- **Dependency Injection** and testing in **Swagger**
- **LINQ** queries in **EF Core** against **Oracle**, including LEFT JOINs across multiple tables

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ⚡ Caching
- Worked with a **Redis** cache: reading lists, registering them in the lists mechanism, and refreshing stale data structures

</td>
<td width="50%" valign="top">

#### 🤝 Team Workflow
- Sprints in **Azure DevOps**
- A **Git branch per task**
- **Pull Requests** and **Code Review**, fixing code according to review comments

</td>
</tr>
</table>

<div align="center">
<img src="assets/proj-practicum.svg" alt="Practicum stack" />
</div>

<br/>

### 🧭 The architecture I work with

```mermaid
flowchart LR
    A([🖥️ Angular Client]) -->|HTTP| B[Controller]
    B --> C[Service]
    C --> D[Repository]
    D --> E[(Oracle DB)]
    C -.-> F[(Redis Cache)]
    classDef ui fill:#8b5cf6,stroke:#8b5cf6,color:#fff;
    classDef api fill:#2dd4bf,stroke:#2dd4bf,color:#0b1020;
    classDef data fill:#fbbf24,stroke:#fbbf24,color:#0b1020;
    class A ui
    class B,C,D api
    class E,F data
```

<br/>

## 🚀 Featured Projects

### 🍲 Recipe Sharing Platform
<img src="assets/proj-recipe.svg" alt="Recipe platform stack" />

A full stack platform for sharing recipes, with smart matching and ranking.

- 🐍 Server in **Python + Flask**, object-oriented design with **inheritance**, and **SQLAlchemy (ORM)** over **SQLite**
- 🔐 **JWT** authentication and **Bcrypt** password hashing
- 🛡️ **Three permission levels**, enforced with decorators on the server and **Angular Guards** on the client
- 🎨 **Angular 17** + TypeScript UI with **Reactive Forms** and **HttpClient**
- 🧮 **Real-time match-scoring and ranking algorithm** using Python Sets
- 🖼️ Automatic **image-processing pipeline** with **Pillow**

<a href="https://github.com/Tzivi-git"><img src="assets/btn-repo.svg" alt="View on GitHub" /></a>

<br/>

### 💰 Grants Management System
<img src="assets/proj-grants.svg" alt="Grants system stack" />

A system for managing grants, with eligibility logic that updates in real time.

- ⚛️ Client in **React**, server in **Node.js**
- 🗃️ State management with **Redux Toolkit**
- ✅ **Eligibility logic** implemented with **real-time optimization**

<a href="https://github.com/Tzivi-git"><img src="assets/btn-repo.svg" alt="View on GitHub" /></a>

<br/>

### 🖥️ Automation CLI Tool
<img src="assets/proj-cli.svg" alt="CLI tool stack" />

A command-line tool that automates repetitive workflows.

- 🧰 Built with **System.CommandLine** on **.NET**, packaged as a tool
- 🪄 **Interactive Wizard** for guided usage
- 🔎 Path **validation logic**

<a href="https://github.com/Tzivi-git"><img src="assets/btn-repo.svg" alt="View on GitHub" /></a>

<br/>

## 🧠 How I Work

<div align="center">

| 🔍 Understand | 🏗️ Design | 💻 Build | 🔁 Improve |
|:---:|:---:|:---:|:---:|
| Requirements first, then the code | Layered architecture, clean separation | Clean, readable, tested code | Code review and continuous refactoring |

</div>

- ✅ **Clean code** and **scalable architecture** over quick hacks
- ✅ **Design principles**: layers, Dependency Injection, separation of concerns
- ✅ Learning new tools **independently and fast**
- ✅ Full ownership: from requirements analysis to a working feature

<br/>

## 🎓 Education & Training

| | |
|:--|:--|
| 🏫 **Software Engineering, Practical Engineer** | Mahat, Darchei Rachel Seminary · **GPA 94** · `2024 – 2026` |
| 📜 **Additional training** | Algorithms & Data Structures · Operating Systems & Data Communications · AI & Machine Learning · Business English |
| 🌍 **Languages** | Hebrew (native) · English (advanced) |

<br/>

## 📬 Let's Connect

I'm open to Full Stack opportunities and always happy to talk tech.

<div align="center">

<a href="mailto:tzivi65@gmail.com"><img src="assets/btn-email.svg" alt="Email" /></a>
<a href="https://YOUR-PORTFOLIO-LINK"><img src="assets/btn-portfolio.svg" alt="Portfolio" /></a>

<br/>

*"Good software is built by people who care about the details."*

<img width="100%" src="assets/footer.svg" alt="" />

</div>
