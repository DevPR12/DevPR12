<a href="https://github.com/DevPR12">
  <img src="./assets/hero.svg" alt="Devashish Rahate — Full-Stack Developer" width="100%" />
</a>

<p align="center">
  <a href="mailto:rahatedevashish@gmail.com"><img src="https://img.shields.io/badge/📬_Hire_me-rahatedevashish@gmail.com-10b981?style=for-the-badge&labelColor=0d1117" alt="Hire me" /></a>
  <img src="https://img.shields.io/badge/Status-Open_to_work-60a5fa?style=for-the-badge&labelColor=0d1117" alt="Open to work" />
  <img src="https://komarev.com/ghpvc/?username=DevPR12&label=Profile+views&color=10b981&style=for-the-badge&abbreviated=true" alt="views" />
</p>

<p align="center">
  <a href="#about">About</a> •
  <a href="#projects">Projects</a> •
  <a href="#why">Why hire me</a> •
  <a href="#tech">Tech</a> •
  <a href="#analytics">Analytics</a> •
  <a href="#guestbook">Guestbook</a> •
  <a href="#contact">Contact</a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=34D399&center=true&vCenter=true&width=700&lines=Turning+real-world+problems+into+shipped+products;AI+%C3%97+Full-Stack%3A+Gemini+%2B+Next.js+%2B+PostgreSQL;Real-time+systems+with+Socket.io+%26+MongoDB;Docker+%E2%86%92+AWS+ECS+%E2%86%92+GitHub+Actions" alt="typing" />
</p>

<a id="about"></a>

## 🧑‍💻 About Me

```ts
const devashish = {
  role:        "Full-Stack Developer",
  focus:       ["AI-powered web apps", "Real-time systems", "Products for social good"],
  shipped:     { greenify: "AI waste management", sangivani: "Emergency blood-donor network" },
  stack:       { frontend: ["Next.js", "React", "TypeScript", "Tailwind"],
                 backend:  ["Node.js", "Express", "Flask"],
                 data:     ["PostgreSQL", "MongoDB", "Drizzle ORM"],
                 ai:       ["Google Gemini"], ops: ["Docker", "AWS ECS", "GitHub Actions"] },
  practising:  "DSA in Java — documenting every LeetCode solution",
  lookingFor:  "SDE internships & full-time roles",
} as const;
```

---

<a id="projects"></a>

## 🚀 Featured Work

<table>
<tr>
<td width="52%" valign="top">

### ♻️ Greenify
**AI-powered waste management platform**

A citizen snaps a photo of waste → **Gemini** classifies and verifies it → a collector gets a routed task on a live map → the citizen earns reward points.

- 🤖 Multimodal LLM classification & verification
- 📍 Live tracking and routing with Google Maps
- 🗂️ Role-based dashboards (citizen / collector)
- 🏆 Gamified rewards + sustainability chatbot

<p>
<img src="https://img.shields.io/badge/Next.js_15-000?style=flat-square&logo=nextdotjs" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black" />
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&logo=clerk&logoColor=white" />
</p>

<a href="https://github.com/DevPR12/Greenify"><img src="https://img.shields.io/badge/View_code-→-10b981?style=for-the-badge&labelColor=0d1117" /></a>

</td>
<td width="48%" valign="middle">
<a href="https://github.com/DevPR12/Greenify"><img src="https://raw.githubusercontent.com/DevPR12/Greenify/main/dashboard.png" alt="Greenify dashboard" /></a>
</td>
</tr>
</table>

<details>
<summary><b>🏗️ How Greenify works — architecture</b></summary>

```mermaid
flowchart LR
    U([👤 Citizen]) -->|photo + location| FE[Next.js App Router<br/>TypeScript · Tailwind]
    C([🚛 Collector]) -->|accept & verify| FE
    FE <-->|auth / sessions| CL[Clerk]
    FE -->|image| AI[Google Gemini<br/>classify & verify]
    AI -->|waste type · qty| API[Route Handlers]
    FE --> API
    API <-->|Drizzle ORM| DB[(PostgreSQL · Neon)]
    FE <-->|maps & routes| GM[Google Maps API]
    API -->|points| RW[🏆 Rewards engine]
```
</details>

<table>
<tr>
<td width="48%" valign="middle">
<a href="https://github.com/DevPR12/Sangivani"><img src="https://github.com/user-attachments/assets/c7fc1544-6274-4294-82af-8d55387d9ed0" alt="Sangivani" /></a>
</td>
<td width="52%" valign="top">

### 🩸 Sangivani
**Real-time blood donation & emergency SOS**

When every minute matters: a patient raises a request → donors within **5 km** are found and alerted instantly → live blood-bank stock comes from the government **e-RaktKosh** API.

- ⚡ Real-time updates over Socket.io
- 🚨 SOS alerts + automated email notifications
- 🗺️ Live donor map (Leaflet + OpenStreetMap)
- 📱 Installable PWA, JWT-secured API

<p>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000?style=flat-square&logo=express" />
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio" />
</p>

<a href="https://github.com/DevPR12/Sangivani"><img src="https://img.shields.io/badge/View_code-→-ef4444?style=for-the-badge&labelColor=0d1117" /></a>

</td>
</tr>
</table>

<details>
<summary><b>🏗️ How Sangivani works — architecture</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor P as 🧑‍⚕️ Patient
    participant W as React PWA
    participant S as Express API
    participant DB as MongoDB
    participant R as e-RaktKosh
    actor D as 🩸 Donors (≤5 km)
    P->>W: Raise urgent request
    W->>S: POST /receiver (JWT)
    S->>DB: Geo-query nearby available donors
    S->>R: Fetch live blood-bank stock
    S-->>D: Socket.io push + email alert
    D-->>S: Accept request
    S-->>W: Live donor location & ETA
```
</details>

<details>
<summary><b>📂 More projects</b></summary>
<br>

| | Project | Highlights | Stack |
|---|---|---|---|
| 🧠 | [**DSA**](https://github.com/DevPR12/DSA) | 24+ LeetCode solutions with explanations, incl. Hard: Sudoku Solver, Regex Matching, Basic Calculator | Java · SQL |
| 🐳 | [**Flask on AWS ECS**](https://github.com/DevPR12/devops-fa1) | Containerised Python service with health checks, deployed on ECS | Python · Docker · AWS |
| 🔐 | [**Cryptography**](https://github.com/DevPR12/Cryptography-Codes) | RSA + digital signatures, Diffie-Hellman with MITM attack demo, SHA over sockets, secure image transfer | Security · Networking |
| 📊 | [**Power BI**](https://github.com/DevPR12/Power-BI) | Interactive business dashboard with drill-downs | Power BI · DAX |

</details>

---

<a id="why"></a>

## 💼 What I Bring to a Team

| | |
|---|---|
| 🧩 **End-to-end ownership** | I take a feature from idea to UI, API, database and deployment |
| 🤖 **Practical AI** | I put LLMs into real workflows (image classification, verification, chatbots), not just demos |
| ⚡ **Real-time & geo** | Socket.io push, live maps, radius search on location data |
| 🔐 **Security mindset** | Auth with Clerk / JWT, plus hands-on cryptography (RSA, DH, hashing) |
| 🚢 **Ship it** | Docker, AWS ECS and CI/CD with GitHub Actions — this profile auto-updates itself |
| 🧠 **Fundamentals** | Regular DSA practice in Java, with written explanations |

---

<a id="tech"></a>

## 🛠️ Tech Arsenal

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,java,python,html,css&theme=dark" alt="languages" /><br/>
  <img src="https://skillicons.dev/icons?i=nextjs,react,redux,tailwind,nodejs,express,flask&theme=dark" alt="frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,firebase,docker,aws,githubactions,vercel,git,postman&theme=dark" alt="data and devops" />
</p>
<p align="center"><sub><b>Also:</b> Google Gemini API · Socket.io · Drizzle ORM · Clerk · JWT · Leaflet · Google Maps API · Nodemailer · Power BI</sub></p>

---

<a id="analytics"></a>

## 📊 GitHub Analytics

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=DevPR12&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=34d399&icon_color=60a5fa&count_private=true&include_all_commits=true&rank_icon=github" alt="stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=DevPR12&layout=donut-vertical&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=34d399&langs_count=6&exclude_repo=Swarajya_ab2_07" alt="languages" />
</p>

<details>
<summary><b>🔬 Deep-dive metrics</b> — isometric calendar, habits, achievements (auto-generated)</summary>
<br>
<p align="center"><img src="./metrics.svg" alt="detailed metrics" /></p>
</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DevPR12/DevPR12/output/snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/DevPR12/DevPR12/output/snake.svg" alt="contribution snake" width="100%" />
  </picture>
</p>

<details>
<summary><b>⚡ Live activity feed</b> — updated automatically every day</summary>
<br>

<!--START_SECTION:activity-->
<!--END_SECTION:activity-->

</details>

---

<a id="guestbook"></a>

## 📖 Sign My Guestbook

Passing by? Leave a note. It appears below **automatically** within a minute, powered by a GitHub Action I wrote.

<p align="center">
  <a href="https://github.com/DevPR12/DevPR12/issues/new?title=Guestbook%3A+Hi+Devashish!&body=Write+your+message+in+the+title+after+%22Guestbook%3A%22+%E2%80%94+then+click+Create.%0A%0A_This+issue+closes+automatically._"><img src="https://img.shields.io/badge/✍️_Sign_the_guestbook-10b981?style=for-the-badge&labelColor=0d1117" alt="Sign guestbook" /></a>
</p>

<!--START_SECTION:guestbook-->
<!--END_SECTION:guestbook-->

---

<a id="contact"></a>

## 🤝 Let's Connect

<p align="center">
  <b>I'm actively looking for SDE internships and full-time roles.</b><br/>
  If you're building something meaningful, I'd love to help.
</p>

<p align="center">
  <a href="mailto:rahatedevashish@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/DevPR12?tab=repositories"><img src="https://img.shields.io/badge/All_repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repos" /></a>
</p>

<p align="center"><sub>⚙️ This profile updates itself with GitHub Actions: snake, metrics, activity feed and guestbook.</sub></p>
