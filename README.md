<div align="center">

<img src="./assets/banner.svg" alt="Shah Dhairya, full-stack developer" width="100%" />

<p>
<a href="https://shahdhairyah.in">Portfolio</a> &nbsp;✦&nbsp;
<a href="https://linkedin.com/in/shahdhairyah">LinkedIn</a> &nbsp;✦&nbsp;
<a href="https://shahdhairyah.in/Dhairya-Shah-Resume.pdf">Résumé</a> &nbsp;✦&nbsp;
<a href="mailto:admin@shahdhairyah.in">admin@shahdhairyah.in</a>
</p>

</div>

## I. The editor’s note

I’m a Computer Engineering student at **A.D. Patel Institute of Technology** (CVM University), Anand, Gujarat, and a full-stack developer affiliated with **InnoBrain Technologies**. I like software that has to survive real users: a queue at an event gate, a department’s attendance register, a workshop floor.

```ts
const dhairya = {
  building: ["EntryGo", "ADIT CMS", "FQR"],
  studyingFor: "GATE CSE 2028",
  designTaste: "luxury editorial: serif, warm dark, antique gold",
};
```

## II. Cover stories

<img src="./assets/entrygo.svg" alt="EntryGo: Great events. Seamless entry." width="100%" />

### 🎟️ [EntryGo](https://github.com/shahdhairyah/EntryGo) · *Great events. Seamless entry.*
Event operations, digital passes and real-time gate admission, with any phone as the scanner.
`JavaScript` `Supabase` · **[Live →](https://entrygo.live)**

```mermaid
flowchart LR
  A[Organiser adds guests] --> B[Each guest gets a QR pass]
  B --> C[Gate phone scans]
  C -->|first scan| D[✅ Admit]
  C -->|repeat scan| E[⛔ Reject]
```

<img src="./assets/adit-cms.svg" alt="ADIT CMS: One campus, role-based portals." width="100%" />

### 🎓 [ADIT CMS](https://github.com/shahdhairyah/CMS)
Role-based college management for students, faculty, HOD, admins and librarians: attendance, assignments, fees, library, exams and reports. Some admin and librarian screens are still in progress.
`React` `PHP` `MySQL` · **[Live →](https://adit.shahdhairyah.in)**

<img src="./assets/iti-skilltrack.svg" alt="ITI SkillTrack: Practical training, on record." width="100%" />

### 🛠️ [ITI SkillTrack](https://github.com/shahdhairyah/ITI_SkillTrack_SSIP_2025_SFIC_2026)
Practical training, attendance and competency records for Industrial Training Institutes, with geo-tagged photo proof and dual approval.
`React` `PHP` `MySQL` · **[Live →](https://iti.rf.gd)**

<details>
<summary><b>📖 Case study: EntryGo</b></summary>
<br/>

**The problem.** Club events need fast entry without special scanner hardware.

**The build.** QR passes, a browser gate terminal and Supabase for live admission data.

```mermaid
sequenceDiagram
  participant O as Organiser
  participant S as Supabase
  participant G as Gate phone
  O->>S: Create event and passes
  G->>S: Scan pass
  alt first scan
    S-->>G: Admit
  else already used
    S-->>G: Reject
  end
```

</details>

<details>
<summary><b>📖 Case study: ADIT CMS</b></summary>
<br/>

**The problem.** A department runs attendance, fees, library and exams for several kinds of user.

**The build.** A React front end over PHP and MySQL with a portal for each role.

```mermaid
flowchart TB
  S[Students] --> R[React app]
  F[Faculty] --> R
  H[HOD] --> R
  A[Admins] --> R
  L[Librarians] --> R
  R --> P[PHP API]
  P --> M[(MySQL)]
```

</details>

<details>
<summary><b>📖 Case study: ITI SkillTrack</b></summary>
<br/>

**The problem.** Practical training needs records that can be verified.

**The build.** Attendance tracking against the 80% threshold, geo-tagged photo proof and dual approval.

```mermaid
flowchart LR
  T[Trainee submits photo] --> A{First approval}
  A --> B{Second approval}
  B --> C[Competency record]
```

</details>

## III. The lab

| Project | What it explores | Built with |
|---|---|---|
| [**BHU-NEXA**](https://github.com/shahdhairyah/SIH16-2026) | Land-acquisition workflow with GIS mapping (SIH 2026 prototype, demo data) | TypeScript, Leaflet |
| [**SentinelAudit AI**](https://github.com/shahdhairyah/sih26155) · [demo](https://sih26155.vercel.app) | Multi-vendor network config compliance auditor, fully in the browser | React |
| [**FQR**](https://github.com/shahdhairyah/FQR) | Restaurant scan-and-order system, early phase | TypeScript, Supabase |
| [**Renewable Forecasting**](https://github.com/shahdhairyah/hackout-26) · [demo](https://techx26.vercel.app) | Dashboard frontend for grid-operator forecasting | React, Vite |
| [**LEDGER**](https://github.com/shahdhairyah/6Hours-frontendarena-Hackathon) | “Your Life, In Receipts”, an interactive story | JavaScript |
| [**Virasat Atlas**](https://github.com/shahdhairyah/Hackcult_2026_IIT_Gandhinagar_Virasat_Atlas) | Hackcult 2026, IIT Gandhinagar | PHP |

## IV. Honours

<img src="./assets/timeline.svg" alt="Awards timeline, 2023 to 2026" width="100%" />

| Year | Milestone |
|:--:|---|
| **2026** | 🏛️ Gujarat Gaurav Award, for a Smart Gujarat urban water-logging project |
| **2025** | ⚡ CVMU Hackathon, among the top 181 teams |
| **2024** | 💡 Creato State Innovation Award |
| **2023** | 🏆 SSIP Hackathon, 4th place in sector |

## V. The toolkit

<div align="center">

<img src="https://skillicons.dev/icons?i=react,ts,js,vite,tailwind,html,css&theme=dark" alt="React, TypeScript, JavaScript, Vite, Tailwind, HTML, CSS" />
<br/>
<img src="https://skillicons.dev/icons?i=php,mysql,postgres,supabase,cloudflare,vercel,git,github&theme=dark" alt="PHP, MySQL, PostgreSQL, Supabase, Cloudflare, Vercel, Git, GitHub" />

</div>

<details>
<summary><b>📎 From the archive</b></summary>
<br/>

[Smart Assignments Submission System](https://github.com/shahdhairyah/Smart_Assignments_Submission_System) · [Expense Tracker](https://github.com/shahdhairyah/Expense-Tracker) · [Attendance System](https://github.com/shahdhairyah/Attendance-system) · [Weather App](https://github.com/shahdhairyah/Weather-App)

</details>

---

<div align="center">

*Have a problem worth building for?* **[Write to me →](mailto:admin@shahdhairyah.in)**

</div>
