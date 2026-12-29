# Profile README: all code in one file

Save this as `ALL_CODE.md`, then run the unpack script to create the real files.

## unpack.py

```python
import re,os
t=open('ALL_CODE.md',encoding='utf-8').read()
for name,body in re.findall(r'^~~~~ file=(\S+)\n(.*?)^~~~~$',t,re.M|re.S):
    os.makedirs(os.path.dirname(name) or '.',exist_ok=True)
    open(name,'w',encoding='utf-8').write(body)
```

## README.md

~~~~ file=README.md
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
~~~~

## assets/adit-cms.svg

~~~~ file=assets/adit-cms.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 260" role="img" aria-label="ADIT CMS: One campus, role-based portals.">
<style>text{font-family:Georgia,serif}.u{animation:u 1s ease-out both}.t{animation:t 3s ease-in-out infinite}.f{stroke-dasharray:8 8;animation:f 1.5s linear infinite}@keyframes u{from{opacity:0;transform:translateY(12px)}}@keyframes t{50%{opacity:.15}}@keyframes f{to{stroke-dashoffset:-16}}@media (prefers-reduced-motion:reduce){*{animation:none!important}}</style>
<rect width="1200" height="260" rx="16" fill="#14110F"/>
<circle class="t" style="animation-delay:0.97s" cx="195.0" cy="163.2" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.61s" cx="444.2" cy="32.8" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.11s" cx="523.0" cy="35.4" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.27s" cx="979.1" cy="47.2" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.88s" cx="1119.3" cy="147.0" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.93s" cx="74.0" cy="208.9" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="156.6" cy="87.9" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.54s" cx="694.7" cy="160.6" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.64s" cx="92.8" cy="33.1" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="516.0" cy="89.1" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="367.7" cy="194.8" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.73s" cx="686.3" cy="135.5" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.19s" cx="354.0" cy="235.6" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.25s" cx="898.3" cy="53.4" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.12s" cx="795.1" cy="188.2" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.63s" cx="383.9" cy="173.0" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.74s" cx="549.2" cy="204.8" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.42s" cx="790.4" cy="33.3" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.94s" cx="1172.0" cy="200.8" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.16s" cx="795.6" cy="25.0" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.50s" cx="155.8" cy="33.0" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.39s" cx="307.2" cy="106.0" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.24s" cx="541.1" cy="140.9" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="1022.2" cy="81.3" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="1045.7" cy="230.7" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.53s" cx="289.1" cy="71.3" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.77s" cx="324.8" cy="20.9" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="677.0" cy="229.7" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.55s" cx="736.4" cy="168.8" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.70s" cx="924.8" cy="212.4" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="482.8" cy="42.8" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.19s" cx="98.1" cy="65.9" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="81.0" cy="20.1" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="441.8" cy="25.6" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.84s" cx="192.3" cy="75.5" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="162.5" cy="206.8" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.40s" cx="581.2" cy="38.9" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="327.1" cy="202.3" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.07s" cx="1123.1" cy="136.2" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.63s" cx="51.4" cy="136.2" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="827.6" cy="77.4" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.50s" cx="915.4" cy="137.2" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="278.7" cy="198.5" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.56s" cx="955.1" cy="200.0" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.68s" cx="620.5" cy="98.2" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="344.1" cy="77.0" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="538.8" cy="226.1" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="443.0" cy="68.5" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.59s" cx="257.1" cy="157.3" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="576.2" cy="163.7" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.25s" cx="786.3" cy="220.2" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.25s" cx="574.5" cy="59.3" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.00s" cx="949.0" cy="233.8" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.20s" cx="1118.3" cy="179.5" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="195.3" cy="219.1" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.44s" cx="978.8" cy="235.7" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="656.4" cy="48.8" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="773.6" cy="135.8" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="1031.2" cy="201.8" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="359.8" cy="72.9" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.78s" cx="506.1" cy="48.8" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.06s" cx="551.5" cy="148.3" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.26s" cx="1084.6" cy="130.4" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.57s" cx="41.7" cy="116.8" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="947.0" cy="57.9" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="665.5" cy="91.7" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.67s" cx="929.8" cy="43.3" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="341.2" cy="189.9" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.69s" cx="901.6" cy="220.7" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.84s" cx="606.4" cy="132.7" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="638.6" cy="125.2" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.10s" cx="1036.8" cy="227.3" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="1114.2" cy="204.8" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="532.9" cy="36.0" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.22s" cx="796.6" cy="192.5" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="850.7" cy="165.3" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.65s" cx="1142.4" cy="68.3" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.19s" cx="585.2" cy="237.8" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="520.6" cy="133.4" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.59s" cx="389.5" cy="178.9" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.66s" cx="530.9" cy="24.0" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.87s" cx="614.2" cy="34.1" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.37s" cx="1147.2" cy="43.1" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.12s" cx="923.6" cy="79.5" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.27s" cx="1077.2" cy="200.2" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.45s" cx="1086.2" cy="145.5" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.27s" cx="86.7" cy="171.4" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.22s" cx="1108.5" cy="159.6" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.25s" cx="1013.2" cy="34.7" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="413.4" cy="141.7" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.80s" cx="169.9" cy="135.9" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="207.3" cy="31.1" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="373.8" cy="187.1" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.50s" cx="226.4" cy="96.3" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="37.8" cy="181.3" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.57s" cx="570.7" cy="225.6" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="521.3" cy="128.9" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="607.8" cy="171.3" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="985.5" cy="175.5" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="423.2" cy="32.0" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="879.4" cy="76.2" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.25s" cx="995.9" cy="211.5" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.85s" cx="301.0" cy="84.5" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.47s" cx="537.2" cy="77.9" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.92s" cx="654.6" cy="73.8" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="433.6" cy="20.2" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.42s" cx="603.2" cy="64.2" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="326.4" cy="39.7" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="46.1" cy="86.9" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="633.9" cy="185.1" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.15s" cx="1039.7" cy="105.7" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="193.4" cy="179.3" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="988.9" cy="216.2" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="962.2" cy="50.6" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="988.5" cy="197.0" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.75s" cx="1055.7" cy="170.2" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="56.1" cy="49.3" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="989.6" cy="142.9" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.88s" cx="809.6" cy="127.6" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.39s" cx="888.0" cy="130.7" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.98s" cx="96.6" cy="182.1" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.22s" cx="328.0" cy="180.5" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.22s" cx="1151.9" cy="128.7" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.44s" cx="813.1" cy="188.7" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.93s" cx="109.9" cy="52.4" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="373.1" cy="144.9" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="331.8" cy="167.8" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="357.4" cy="133.6" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.40s" cx="157.5" cy="216.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.93s" cx="1106.1" cy="23.9" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="1143.0" cy="118.9" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.63s" cx="1116.9" cy="66.4" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="627.9" cy="229.6" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="610.1" cy="215.1" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="1061.3" cy="127.0" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="590.4" cy="119.2" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.42s" cx="419.0" cy="89.5" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="890.9" cy="204.6" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="847.1" cy="218.3" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="475.8" cy="239.7" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="516.5" cy="80.5" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="988.2" cy="82.8" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="328.2" cy="132.4" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="1129.2" cy="214.5" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="1079.6" cy="227.0" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.16s" cx="77.4" cy="181.1" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.26s" cx="767.6" cy="83.0" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="167.7" cy="123.9" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.89s" cx="877.3" cy="234.8" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="369.0" cy="142.6" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.50s" cx="207.5" cy="65.7" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.49s" cx="275.2" cy="219.4" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.35s" cx="181.9" cy="62.3" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="125.7" cy="72.6" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="1049.2" cy="184.9" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="628.0" cy="102.9" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.19s" cx="341.9" cy="232.9" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="750.4" cy="209.8" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.81s" cx="308.2" cy="107.9" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.86s" cx="1004.5" cy="212.0" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.10s" cx="843.0" cy="217.1" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="20.2" cy="106.1" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="1012.3" cy="233.9" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="199.1" cy="134.9" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="857.2" cy="162.4" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.37s" cx="659.7" cy="28.7" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="1087.1" cy="162.0" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="312.1" cy="160.0" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="101.6" cy="135.4" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.16s" cx="279.4" cy="152.2" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.90s" cx="554.4" cy="231.0" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.65s" cx="571.4" cy="71.6" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="837.4" cy="87.6" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.49s" cx="802.4" cy="112.4" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.00s" cx="1093.2" cy="69.9" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.01s" cx="507.8" cy="170.2" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.39s" cx="877.4" cy="131.1" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="381.6" cy="200.4" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.66s" cx="902.1" cy="84.9" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.49s" cx="237.3" cy="69.1" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.00s" cx="1120.6" cy="52.2" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.64s" cx="1150.0" cy="51.2" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="476.3" cy="217.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="1177.1" cy="225.0" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="1105.6" cy="184.2" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.99s" cx="459.2" cy="102.3" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.51s" cx="23.3" cy="81.6" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="163.5" cy="232.1" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.07s" cx="973.0" cy="200.8" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.15s" cx="569.2" cy="102.0" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.58s" cx="442.5" cy="217.3" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="961.7" cy="188.7" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.10s" cx="92.6" cy="222.4" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.24s" cx="1062.3" cy="94.6" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="735.7" cy="77.7" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="339.7" cy="20.8" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.75s" cx="755.4" cy="227.5" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="571.2" cy="230.5" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.16s" cx="311.2" cy="114.6" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="232.2" cy="196.6" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.47s" cx="916.5" cy="153.6" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.96s" cx="439.8" cy="192.1" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.59s" cx="893.3" cy="74.4" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.10s" cx="661.0" cy="91.7" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.65s" cx="1165.9" cy="78.3" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="598.2" cy="176.1" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="503.5" cy="156.5" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.24s" cx="1002.5" cy="166.2" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="360.8" cy="144.7" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.21s" cx="251.1" cy="74.4" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="1045.6" cy="147.2" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.19s" cx="1171.2" cy="131.6" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="777.9" cy="238.0" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.42s" cx="970.2" cy="204.9" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.12s" cx="360.7" cy="46.2" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.92s" cx="696.5" cy="224.6" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.60s" cx="541.0" cy="77.2" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="142.7" cy="151.2" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.65s" cx="447.7" cy="51.1" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="715.3" cy="163.4" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.03s" cx="399.6" cy="169.2" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="256.0" cy="195.0" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.19s" cx="137.6" cy="107.0" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.92s" cx="125.7" cy="56.0" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="348.6" cy="87.7" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="677.2" cy="98.6" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="1176.1" cy="100.0" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="256.3" cy="21.3" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.27s" cx="971.6" cy="109.4" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.38s" cx="208.6" cy="23.3" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.92s" cx="1075.4" cy="39.6" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="605.2" cy="52.1" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.56s" cx="1093.6" cy="43.9" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.41s" cx="1141.6" cy="63.4" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.83s" cx="1151.6" cy="126.2" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="470.0" cy="218.9" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.47s" cx="205.9" cy="192.9" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="1001.8" cy="202.4" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.65s" cx="483.7" cy="133.9" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.37s" cx="306.6" cy="179.5" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.12s" cx="672.3" cy="186.6" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.51s" cx="156.6" cy="151.9" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.88s" cx="375.2" cy="112.4" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.28s" cx="784.3" cy="118.3" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.07s" cx="737.9" cy="127.7" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.29s" cx="924.8" cy="120.8" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.42s" cx="144.2" cy="48.3" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.28s" cx="532.7" cy="132.2" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.91s" cx="115.4" cy="181.4" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="82.9" cy="130.9" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.85s" cx="178.0" cy="208.6" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="965.4" cy="62.6" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="1129.7" cy="221.5" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.37s" cx="1099.5" cy="34.4" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.27s" cx="204.2" cy="217.2" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.45s" cx="186.5" cy="130.5" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="324.9" cy="131.3" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.11s" cx="231.2" cy="55.5" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="1058.7" cy="57.1" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.35s" cx="635.6" cy="160.0" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="664.0" cy="147.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="1171.8" cy="158.6" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.39s" cx="327.1" cy="237.9" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="907.0" cy="117.3" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="76.0" cy="200.4" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.92s" cx="1161.5" cy="148.9" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="22.1" cy="27.4" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="521.4" cy="132.8" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.40s" cx="283.6" cy="163.7" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="431.8" cy="43.4" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="697.0" cy="149.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.87s" cx="570.9" cy="49.6" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.73s" cx="193.2" cy="41.1" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.61s" cx="927.3" cy="108.4" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.03s" cx="768.1" cy="143.7" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.94s" cx="534.8" cy="226.2" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="1068.1" cy="29.7" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.22s" cx="295.7" cy="32.8" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="659.1" cy="227.0" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="725.4" cy="131.5" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.44s" cx="222.6" cy="88.1" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.15s" cx="1051.6" cy="192.3" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.02s" cx="999.5" cy="183.9" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="544.9" cy="69.7" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="65.0" cy="93.8" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="1000.6" cy="176.6" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.66s" cx="525.8" cy="193.5" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.80s" cx="764.7" cy="232.3" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.64s" cx="37.7" cy="77.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="1115.8" cy="184.2" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.64s" cx="401.1" cy="72.6" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="823.7" cy="166.4" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.41s" cx="994.1" cy="173.5" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.31s" cx="860.6" cy="145.5" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.64s" cx="742.2" cy="37.1" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="51.2" cy="43.5" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="184.5" cy="26.3" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="755.3" cy="173.3" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.20s" cx="704.9" cy="99.9" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="1053.9" cy="34.5" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.74s" cx="1115.4" cy="43.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="59.9" cy="206.5" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="977.1" cy="158.9" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="133.5" cy="186.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.96s" cx="511.6" cy="24.6" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.85s" cx="850.3" cy="101.0" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.89s" cx="604.3" cy="207.3" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.09s" cx="499.0" cy="116.0" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.04s" cx="837.4" cy="138.3" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="125.4" cy="200.4" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.00s" cx="254.4" cy="187.7" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="589.4" cy="128.1" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.55s" cx="593.7" cy="96.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.78s" cx="1114.9" cy="82.4" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.10s" cx="598.0" cy="44.2" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.24s" cx="934.0" cy="173.4" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.88s" cx="432.5" cy="108.3" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.67s" cx="120.0" cy="215.5" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="325.3" cy="218.3" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="1045.4" cy="71.4" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="895.2" cy="185.7" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="398.9" cy="54.2" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.99s" cx="880.7" cy="57.3" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="691.8" cy="47.7" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.66s" cx="296.0" cy="62.1" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="998.6" cy="54.0" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.74s" cx="398.8" cy="134.9" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.98s" cx="239.6" cy="234.5" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="1136.4" cy="42.4" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="942.1" cy="181.3" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.13s" cx="875" cy="39" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.66s" cx="1072" cy="159" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.70s" cx="620" cy="141" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.36s" cx="607" cy="168" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.70s" cx="66" cy="186" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.07s" cx="320" cy="169" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.46s" cx="711" cy="221" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.05s" cx="454" cy="165" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.88s" cx="1100" cy="96" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.01s" cx="1140" cy="77" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.56s" cx="1165" cy="93" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.21s" cx="1054" cy="51" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.00s" cx="877" cy="164" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.90s" cx="897" cy="108" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.78s" cx="617" cy="23" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.75s" cx="319" cy="129" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.07s" cx="42" cy="110" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.96s" cx="906" cy="135" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.39s" cx="251" cy="184" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.64s" cx="998" cy="168" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.09s" cx="39" cy="52" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.15s" cx="1068" cy="36" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.78s" cx="1094" cy="184" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.40s" cx="315" cy="195" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.81s" cx="659" cy="178" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.02s" cx="714" cy="151" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.59s" cx="412" cy="104" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.65s" cx="722" cy="55" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.43s" cx="1048" cy="150" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.20s" cx="837" cy="90" r="1.6" fill="#C9A24B"/>
<rect x="14" y="14" width="1172" height="232" rx="8" fill="none" stroke="#C9A24B" stroke-opacity=".4"/>
<text x="50" y="82" font-size="48" fill="#F3EBDD" class="u">ADIT CMS</text>
<text x="50" y="120" font-size="22" fill="#C9A24B" class="u" font-style="italic">One campus, role-based portals.</text>
<g class="u" style="animation-delay:0.0s">
<rect x="50" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="160" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Students</text>
</g>
<path class="f" d="M274 188H336" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.2s">
<rect x="340" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="450" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Faculty</text>
</g>
<path class="f" d="M564 188H626" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.4s">
<rect x="630" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="740" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">HOD</text>
</g>
<path class="f" d="M854 188H916" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.6000000000000001s">
<rect x="920" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="1030" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Library</text>
</g>
</svg>
~~~~

## assets/banner.svg

~~~~ file=assets/banner.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 380" width="1200" height="380" role="img" aria-label="Shah Dhairya, full-stack developer" xmlns:c2pa="http://c2pa.org/manifest">
<style>
.s{font-family:Georgia,'Times New Roman',serif}.m{font-family:ui-monospace,Menlo,Consolas,monospace}
.r{animation:up 1.1s ease-out both}.r2{animation-delay:.25s}.r3{animation-delay:.5s}
.line{stroke-dasharray:1000;animation:draw 2.2s ease-out both}
.orb{transform-origin:990px 190px;animation:spin 28s linear infinite}
.orb2{transform-origin:990px 190px;animation:spin 18s linear infinite reverse}
@keyframes up{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
@keyframes draw{from{stroke-dashoffset:1000}to{stroke-dashoffset:0}}
@keyframes spin{to{transform:rotate(360deg)}}
@media (prefers-reduced-motion:reduce){*{animation:none!important}}
.t{animation:t 3s ease-in-out infinite}@keyframes t{50%{opacity:.1}}
</style>
<rect width="1200" height="380" rx="18" fill="#14110F"/>
<circle class="t" style="animation-delay:0.59s" cx="760.1" cy="56.3" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.17s" cx="59.4" cy="155.7" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="600.6" cy="235.0" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="720.3" cy="157.6" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.72s" cx="518.8" cy="215.2" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.26s" cx="285.1" cy="265.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="832.1" cy="309.8" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.92s" cx="546.5" cy="126.4" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="506.7" cy="286.0" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="310.1" cy="164.0" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.86s" cx="494.8" cy="249.6" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.55s" cx="779.2" cy="284.6" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.47s" cx="1150.6" cy="33.0" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="926.9" cy="339.8" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="686.5" cy="204.0" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="761.5" cy="301.9" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="1119.6" cy="91.4" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="904.7" cy="61.6" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.07s" cx="85.7" cy="113.3" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="505.6" cy="163.0" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.06s" cx="327.6" cy="96.3" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="631.4" cy="94.4" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="265.9" cy="64.0" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="755.8" cy="179.5" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.68s" cx="1138.1" cy="140.1" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="966.8" cy="179.2" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.64s" cx="165.2" cy="303.5" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.55s" cx="330.2" cy="147.9" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.28s" cx="235.6" cy="20.9" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.84s" cx="304.2" cy="122.6" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.29s" cx="759.3" cy="244.1" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="1011.2" cy="39.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.72s" cx="929.5" cy="67.7" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="37.4" cy="23.9" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="310.0" cy="54.5" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="920.5" cy="137.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="938.3" cy="77.1" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.83s" cx="926.3" cy="247.3" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.36s" cx="993.0" cy="87.1" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="880.6" cy="169.1" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.67s" cx="326.8" cy="99.6" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="87.8" cy="178.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.47s" cx="597.9" cy="203.4" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.02s" cx="995.3" cy="179.1" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.00s" cx="995.1" cy="147.5" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="107.5" cy="236.6" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.09s" cx="727.2" cy="252.1" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="1158.8" cy="193.6" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.69s" cx="59.3" cy="264.2" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="1019.6" cy="144.5" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.58s" cx="913.9" cy="91.6" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.27s" cx="662.7" cy="301.1" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="488.3" cy="191.3" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.52s" cx="1151.0" cy="242.6" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="387.8" cy="121.7" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="929.7" cy="33.6" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.66s" cx="652.7" cy="36.9" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.02s" cx="240.3" cy="333.3" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="935.3" cy="329.3" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="747.1" cy="256.8" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="266.5" cy="246.8" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.29s" cx="137.6" cy="81.6" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="1080.3" cy="242.9" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.47s" cx="932.4" cy="211.1" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.91s" cx="509.3" cy="128.3" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.93s" cx="1103.3" cy="38.6" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.12s" cx="157.9" cy="295.5" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.76s" cx="537.9" cy="24.8" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.78s" cx="1107.8" cy="353.5" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="138.4" cy="239.1" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="38.0" cy="21.6" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.37s" cx="1141.0" cy="50.0" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.39s" cx="40.6" cy="264.6" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="237.4" cy="37.0" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="1012.4" cy="268.1" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="842.7" cy="176.6" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="1138.6" cy="263.9" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="774.8" cy="297.9" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="866.2" cy="76.4" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.46s" cx="89.3" cy="145.0" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="805.2" cy="69.3" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="768.1" cy="234.1" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.16s" cx="932.0" cy="341.3" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.70s" cx="359.2" cy="40.6" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="979.8" cy="132.9" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.93s" cx="984.3" cy="224.4" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.29s" cx="1050.2" cy="148.1" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.81s" cx="1059.5" cy="294.5" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="325.1" cy="163.7" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.45s" cx="1049.4" cy="34.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.44s" cx="1026.0" cy="214.4" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.55s" cx="956.2" cy="252.8" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.04s" cx="118.7" cy="208.2" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="890.2" cy="336.8" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.82s" cx="806.1" cy="178.2" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="891.3" cy="289.2" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="955.6" cy="282.5" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.74s" cx="1060.4" cy="320.9" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.43s" cx="703.6" cy="84.3" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.54s" cx="833.2" cy="143.4" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="620.0" cy="70.7" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.99s" cx="453.9" cy="56.1" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.36s" cx="201.1" cy="223.1" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.56s" cx="43.9" cy="31.4" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.60s" cx="584.1" cy="212.8" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.34s" cx="514.1" cy="341.8" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="1137.6" cy="106.4" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="229.7" cy="48.4" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.67s" cx="1030.0" cy="175.8" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.73s" cx="94.5" cy="223.3" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="1132.8" cy="107.4" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.92s" cx="1129.4" cy="247.7" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.35s" cx="205.3" cy="348.4" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="64.8" cy="107.0" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="1069.3" cy="304.7" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.36s" cx="843.1" cy="239.9" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.17s" cx="188.0" cy="276.7" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="366.6" cy="221.1" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.32s" cx="395.7" cy="107.4" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.44s" cx="215.5" cy="101.1" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="34.6" cy="263.9" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.11s" cx="1096.1" cy="95.0" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.60s" cx="1050.9" cy="67.5" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="1097.4" cy="306.4" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="414.1" cy="299.8" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.88s" cx="185.6" cy="95.4" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="661.9" cy="69.2" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.80s" cx="497.7" cy="72.9" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="408.0" cy="77.1" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="1067.7" cy="58.8" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.17s" cx="1058.2" cy="247.2" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.43s" cx="352.0" cy="107.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="1169.6" cy="359.3" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="355.7" cy="324.7" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="360.5" cy="352.7" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.42s" cx="415.5" cy="67.6" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.50s" cx="630.8" cy="83.2" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.74s" cx="273.2" cy="214.3" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.54s" cx="913.7" cy="262.0" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.24s" cx="121.4" cy="226.9" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.82s" cx="259.0" cy="228.2" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="696.2" cy="88.8" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="493.4" cy="265.4" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="408.9" cy="306.2" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="37.9" cy="329.5" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="328.9" cy="83.3" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.10s" cx="209.6" cy="146.2" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="623.0" cy="171.6" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="848.9" cy="297.6" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.96s" cx="845.0" cy="149.7" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="1032.5" cy="344.4" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="635.4" cy="202.7" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.90s" cx="279.5" cy="82.0" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="967.9" cy="30.2" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.10s" cx="246.3" cy="26.0" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.73s" cx="626.6" cy="258.9" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.61s" cx="851.8" cy="35.4" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="600.9" cy="115.1" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.22s" cx="178.9" cy="221.2" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.44s" cx="684.5" cy="273.8" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="1107.6" cy="152.2" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="629.7" cy="154.5" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.33s" cx="412.7" cy="101.7" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.31s" cx="1158.2" cy="293.5" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.45s" cx="1003.3" cy="38.2" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="1103.8" cy="104.8" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="442.7" cy="200.5" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="605.5" cy="27.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="920.8" cy="338.6" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="1045.9" cy="320.8" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.92s" cx="328.3" cy="250.7" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.63s" cx="1092.3" cy="231.2" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.56s" cx="523.1" cy="343.3" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.92s" cx="771.1" cy="60.9" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="616.0" cy="111.3" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="192.2" cy="62.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.88s" cx="491.6" cy="118.0" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="653.7" cy="305.5" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="774.4" cy="88.4" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.38s" cx="655.7" cy="228.4" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="301.0" cy="95.3" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.15s" cx="699.4" cy="24.0" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="296.7" cy="209.3" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.85s" cx="1165.5" cy="120.5" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="97.5" cy="316.2" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.19s" cx="469.9" cy="169.6" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="281.2" cy="346.2" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="410.9" cy="139.8" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="1006.0" cy="299.2" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.22s" cx="882.2" cy="278.3" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.35s" cx="841.9" cy="331.0" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.61s" cx="25.0" cy="280.3" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.49s" cx="1136.8" cy="214.5" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.35s" cx="1032.4" cy="226.5" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="551.2" cy="265.8" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.17s" cx="664.2" cy="150.7" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.36s" cx="1005.5" cy="189.8" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.55s" cx="372.7" cy="69.3" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.74s" cx="122.0" cy="332.9" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.53s" cx="992.3" cy="346.0" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.28s" cx="1076.3" cy="23.6" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.69s" cx="596.9" cy="332.9" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.62s" cx="1178.1" cy="195.9" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.06s" cx="471.8" cy="141.6" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="1119.6" cy="250.0" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="454.3" cy="156.3" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.72s" cx="1040.6" cy="347.9" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="744.5" cy="358.7" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="966.4" cy="78.0" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.94s" cx="978.2" cy="194.3" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.68s" cx="820.3" cy="299.0" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.66s" cx="508.2" cy="73.2" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="605.7" cy="84.0" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="719.6" cy="140.1" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.91s" cx="69.1" cy="159.9" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.92s" cx="821.2" cy="21.3" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.53s" cx="700.0" cy="247.2" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.49s" cx="661.8" cy="110.4" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="1176.6" cy="215.3" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="201.9" cy="278.2" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="217.8" cy="197.6" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.84s" cx="955.7" cy="41.1" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="394.5" cy="263.3" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.51s" cx="329.3" cy="53.8" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.75s" cx="424.7" cy="172.9" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.16s" cx="1053.0" cy="218.1" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="739.4" cy="104.8" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="1011.5" cy="127.0" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.45s" cx="372.3" cy="224.9" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.49s" cx="1121.7" cy="102.6" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.16s" cx="276.8" cy="125.1" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="939.6" cy="102.8" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="236.4" cy="350.3" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="153.3" cy="201.5" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="95.9" cy="61.9" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="304.1" cy="85.0" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.71s" cx="60.5" cy="245.9" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.47s" cx="838.8" cy="51.5" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.51s" cx="168.2" cy="170.7" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.41s" cx="204.7" cy="140.0" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="1131.7" cy="90.7" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="283.6" cy="173.9" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.12s" cx="322.5" cy="325.9" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.10s" cx="305.7" cy="226.8" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="162.4" cy="194.4" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.81s" cx="915.2" cy="150.8" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.70s" cx="380.5" cy="152.6" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.53s" cx="1007.2" cy="129.2" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="671.9" cy="142.9" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.89s" cx="96.5" cy="125.8" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="851.4" cy="116.0" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.73s" cx="919.0" cy="320.1" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.40s" cx="340.8" cy="30.1" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.99s" cx="427.7" cy="160.3" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.10s" cx="308.2" cy="307.9" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="230.7" cy="59.2" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="846.6" cy="33.8" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.49s" cx="249.8" cy="123.0" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.12s" cx="380.7" cy="237.0" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="681.4" cy="263.7" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="813.8" cy="138.7" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.50s" cx="920.7" cy="117.4" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.56s" cx="724.6" cy="36.1" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="938.1" cy="91.4" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.25s" cx="119.9" cy="256.2" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.24s" cx="981.3" cy="115.6" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="511.8" cy="336.3" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.22s" cx="982.8" cy="233.6" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.16s" cx="830.0" cy="165.6" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="168.1" cy="279.1" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="954.7" cy="108.8" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="759.5" cy="204.9" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="435.1" cy="160.0" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="178.4" cy="260.4" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.71s" cx="300.4" cy="195.2" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.81s" cx="427.7" cy="121.8" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="673.4" cy="133.4" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.64s" cx="902.2" cy="77.5" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.80s" cx="555.0" cy="280.5" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="355.6" cy="142.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="345.8" cy="87.0" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="151.1" cy="130.3" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="215.0" cy="44.4" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.98s" cx="890.5" cy="48.6" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.94s" cx="673.8" cy="57.0" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="240.2" cy="204.6" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.76s" cx="767.6" cy="233.4" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="311.6" cy="103.6" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="918.3" cy="305.5" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="760.2" cy="307.5" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.51s" cx="930.2" cy="302.3" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.98s" cx="234.1" cy="300.6" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="659.3" cy="145.6" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.72s" cx="67.9" cy="212.7" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="838.5" cy="327.8" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="599.5" cy="73.5" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.74s" cx="113.1" cy="253.9" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.33s" cx="1145.0" cy="50.5" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="241.3" cy="265.8" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="1012.2" cy="287.6" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.85s" cx="787.5" cy="195.0" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="528.9" cy="246.5" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="210.8" cy="120.6" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.69s" cx="423.8" cy="86.4" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="554.2" cy="350.2" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.60s" cx="1150.3" cy="347.0" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="89.6" cy="250.0" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.89s" cx="682.5" cy="344.0" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.94s" cx="367.2" cy="136.8" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="239.1" cy="250.8" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="786.2" cy="146.5" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.25s" cx="634.8" cy="212.0" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="229.4" cy="322.6" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="1020.1" cy="106.2" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="311.8" cy="186.4" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.68s" cx="684.3" cy="58.4" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.77s" cx="113.1" cy="158.7" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="1021.6" cy="207.2" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.27s" cx="153.0" cy="356.8" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="983.0" cy="153.3" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="673.1" cy="283.5" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.33s" cx="86.8" cy="100.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.05s" cx="709.4" cy="92.5" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.12s" cx="514.1" cy="322.1" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="673.0" cy="332.0" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.50s" cx="884.7" cy="136.1" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="977.7" cy="61.7" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.21s" cx="1119.7" cy="265.4" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.81s" cx="135.6" cy="206.6" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="1093.4" cy="249.6" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.58s" cx="538.3" cy="305.0" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="44.3" cy="57.5" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="662.9" cy="118.6" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="187.3" cy="317.6" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.07s" cx="957.5" cy="342.6" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="195.1" cy="190.6" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="61.1" cy="82.0" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="475.4" cy="181.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.54s" cx="476.4" cy="316.8" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.23s" cx="402.0" cy="93.5" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.77s" cx="70.6" cy="77.7" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.40s" cx="689.4" cy="151.9" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.02s" cx="691.8" cy="133.5" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.38s" cx="1164.2" cy="35.4" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.01s" cx="336.3" cy="112.9" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.79s" cx="680.0" cy="199.6" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.98s" cx="59.6" cy="210.6" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="918.2" cy="235.3" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="346.6" cy="290.4" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="810.3" cy="123.4" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.22s" cx="610.3" cy="236.0" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.65s" cx="490.9" cy="40.6" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="1166.6" cy="183.7" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.73s" cx="292.4" cy="138.7" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.02s" cx="1030.3" cy="174.1" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="370.8" cy="77.4" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.90s" cx="377.9" cy="267.1" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.81s" cx="414.9" cy="333.2" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.24s" cx="227.3" cy="217.4" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.07s" cx="918.3" cy="165.6" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.20s" cx="582.0" cy="325.7" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="46.8" cy="76.0" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="273.2" cy="155.9" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.81s" cx="1022.3" cy="240.4" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="1137.2" cy="224.3" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="1035.6" cy="136.0" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="642.8" cy="317.7" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.77s" cx="266.2" cy="131.1" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.95s" cx="490.2" cy="250.8" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.17s" cx="500.6" cy="35.5" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.00s" cx="593.5" cy="223.3" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.39s" cx="35.8" cy="334.6" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.96s" cx="85.0" cy="228.7" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="128.4" cy="73.1" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.30s" cx="124.2" cy="296.8" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.62s" cx="702.6" cy="208.7" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.80s" cx="403.8" cy="272.0" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.13s" cx="905.4" cy="283.8" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="1153.8" cy="174.1" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.57s" cx="1111.5" cy="64.8" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.43s" cx="780.2" cy="283.2" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.97s" cx="284.7" cy="277.2" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="175.6" cy="40.5" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.67s" cx="230.9" cy="339.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.45s" cx="225.8" cy="270.8" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.49s" cx="53.7" cy="284.6" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="598.8" cy="236.3" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="553.7" cy="130.1" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.32s" cx="870.7" cy="42.2" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="1022.3" cy="40.4" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="1086.2" cy="341.3" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="312.2" cy="109.2" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="255.7" cy="278.1" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.90s" cx="1173.4" cy="93.6" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.47s" cx="1021.2" cy="315.5" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.25s" cx="974.5" cy="116.1" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.46s" cx="1053.5" cy="74.9" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="545.5" cy="216.9" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.63s" cx="1044.9" cy="142.5" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="231.5" cy="313.7" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.89s" cx="48.3" cy="57.9" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.03s" cx="1077.5" cy="71.3" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="215.7" cy="252.1" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="1085.5" cy="263.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.94s" cx="58.2" cy="99.8" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.07s" cx="63.9" cy="191.6" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.29s" cx="141.6" cy="26.8" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="1039.1" cy="61.0" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.41s" cx="517.0" cy="80.9" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.44s" cx="876.3" cy="190.2" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.06s" cx="595.7" cy="332.4" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.65s" cx="1142.3" cy="320.3" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.82s" cx="225.6" cy="110.0" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="610.2" cy="158.8" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="32.3" cy="254.0" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.63s" cx="656.6" cy="254.7" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="852.6" cy="155.8" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.26s" cx="1148.6" cy="151.6" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="185.9" cy="359.4" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.82s" cx="1094.5" cy="106.6" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="299.3" cy="87.5" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.53s" cx="929.4" cy="328.9" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="396.3" cy="239.7" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="1147.1" cy="20.3" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.56s" cx="611.7" cy="221.4" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="750.2" cy="272.7" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="476.5" cy="198.9" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="393.7" cy="233.8" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="730.5" cy="110.1" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.42s" cx="857.0" cy="197.5" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.66s" cx="184.8" cy="335.3" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.57s" cx="631.9" cy="296.5" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.52s" cx="973.4" cy="176.5" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="1057.1" cy="315.0" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="985.3" cy="298.0" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="311.7" cy="55.0" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.41s" cx="624.8" cy="174.0" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.19s" cx="1176.5" cy="256.3" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.44s" cx="946.0" cy="278.0" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="445.6" cy="197.0" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="414.5" cy="149.6" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="681.8" cy="39.6" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.15s" cx="338.5" cy="130.2" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.50s" cx="125.9" cy="236.3" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.61s" cx="510.8" cy="289.4" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="70.9" cy="170.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="362.5" cy="158.7" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="428.7" cy="151.0" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.77s" cx="242.3" cy="350.3" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="792.1" cy="132.0" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.27s" cx="460.1" cy="198.8" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.70s" cx="898.2" cy="28.7" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.39s" cx="556.1" cy="305.5" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.42s" cx="1052.8" cy="169.5" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="976.6" cy="247.9" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="67.1" cy="251.1" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="913.1" cy="60.2" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.23s" cx="968.3" cy="54.6" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.26s" cx="674.7" cy="38.7" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.13s" cx="580.0" cy="38.6" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.25s" cx="697.4" cy="359.4" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="188.8" cy="133.7" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.02s" cx="1166.9" cy="113.4" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="315.8" cy="312.0" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="507.5" cy="37.4" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.60s" cx="950.3" cy="311.3" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.61s" cx="80.4" cy="202.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.39s" cx="587.2" cy="218.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="252.3" cy="332.6" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.15s" cx="384.5" cy="201.2" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.69s" cx="395.3" cy="113.0" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.87s" cx="844.2" cy="292.8" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="1104.4" cy="171.3" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.17s" cx="523.1" cy="237.4" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="103.4" cy="222.7" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.77s" cx="670.8" cy="292.2" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.02s" cx="803.0" cy="120.3" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.51s" cx="189.1" cy="332.1" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="130.5" cy="286.6" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="784.3" cy="107.6" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.06s" cx="199.6" cy="39.3" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="989.9" cy="119.8" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.75s" cx="389.7" cy="210.6" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.74s" cx="396.3" cy="306.0" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="1156.9" cy="153.1" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="763.3" cy="95.9" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.28s" cx="558.8" cy="267.6" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="152.7" cy="301.7" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.77s" cx="1175.5" cy="339.4" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.87s" cx="423.6" cy="275.1" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="127.9" cy="184.8" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="647.2" cy="50.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.81s" cx="1056.0" cy="307.4" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.77s" cx="57.6" cy="223.6" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="1115.5" cy="243.2" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.00s" cx="541.6" cy="104.1" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.54s" cx="933.8" cy="121.4" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="131.0" cy="207.5" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="555.2" cy="31.5" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="770.3" cy="64.9" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.06s" cx="454.7" cy="245.5" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.51s" cx="1112.2" cy="132.8" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="577.1" cy="70.7" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.64s" cx="155.8" cy="188.7" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.35s" cx="562.7" cy="75.8" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.52s" cx="445.6" cy="87.2" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.61s" cx="167.5" cy="101.6" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="1053.1" cy="25.1" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.47s" cx="937.6" cy="213.9" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="890.0" cy="72.2" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.09s" cx="476.2" cy="196.2" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.67s" cx="117.8" cy="216.7" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="929.5" cy="261.7" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.74s" cx="715.0" cy="354.2" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="822.5" cy="297.0" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="555.7" cy="333.1" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="497.9" cy="158.4" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.73s" cx="871.2" cy="250.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="182.8" cy="87.4" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="1152.1" cy="359.1" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.44s" cx="596.9" cy="284.9" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.25s" cx="758.2" cy="87.7" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.54s" cx="932.5" cy="51.4" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="208.2" cy="348.4" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.24s" cx="176.5" cy="301.7" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="884.2" cy="303.0" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.77s" cx="525.0" cy="300.6" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.61s" cx="366.8" cy="346.7" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="154.4" cy="349.3" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="992.5" cy="98.9" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.37s" cx="294.5" cy="187.5" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.06s" cx="844.1" cy="153.3" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.38s" cx="812.1" cy="340.2" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.22s" cx="121.0" cy="241.8" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="710.0" cy="304.3" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="587.3" cy="25.6" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.44s" cx="505.6" cy="225.6" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.01s" cx="267.8" cy="140.3" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.86s" cx="358.9" cy="49.9" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.10s" cx="532.8" cy="244.7" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="812.2" cy="34.1" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.55s" cx="334.9" cy="345.6" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="1052.2" cy="227.5" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="599.6" cy="345.0" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.97s" cx="239.8" cy="302.4" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.58s" cx="20.4" cy="79.6" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="958.9" cy="105.3" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="661.1" cy="313.2" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="1097.2" cy="323.9" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.23s" cx="743.9" cy="171.0" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="787.0" cy="234.9" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.57s" cx="804.8" cy="328.4" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="1152.4" cy="39.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.05s" cx="666.6" cy="172.2" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.67s" cx="865.5" cy="274.9" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.98s" cx="178.9" cy="344.0" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="701.6" cy="216.1" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="887.0" cy="238.1" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.29s" cx="357.8" cy="205.1" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.93s" cx="772.6" cy="293.7" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="1137.1" cy="261.3" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.83s" cx="207.8" cy="215.6" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.38s" cx="422.8" cy="67.6" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.63s" cx="208.1" cy="271.0" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="82.1" cy="121.2" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.90s" cx="1136.1" cy="83.6" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.83s" cx="248.9" cy="129.1" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="321.8" cy="154.0" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.89s" cx="329.5" cy="89.4" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.35s" cx="991.0" cy="236.6" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="196.4" cy="277.4" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="797.9" cy="275.9" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="1084.3" cy="200.0" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="321.3" cy="282.3" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="677.1" cy="140.2" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.80s" cx="302.3" cy="43.8" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.26s" cx="806.6" cy="160.3" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="376.1" cy="239.2" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="822.7" cy="283.4" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="881.2" cy="136.2" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.42s" cx="425.7" cy="83.2" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="624.6" cy="247.6" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.40s" cx="412.9" cy="42.4" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="1008.2" cy="247.1" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="685.5" cy="113.1" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.37s" cx="992.5" cy="71.4" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.26s" cx="600.7" cy="325.4" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="972.3" cy="240.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.39s" cx="836.8" cy="259.3" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.83s" cx="98.1" cy="225.1" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.82s" cx="267.2" cy="96.1" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="1150.8" cy="292.7" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.10s" cx="103.7" cy="305.1" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="749.9" cy="67.2" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="537.0" cy="208.7" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.12s" cx="979.8" cy="57.6" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="414.5" cy="132.6" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.65s" cx="940.4" cy="91.1" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="643.0" cy="30.4" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.09s" cx="605.4" cy="164.1" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<rect x="18" y="18" width="1164" height="344" rx="8" fill="none" stroke="#C9A24B" stroke-opacity=".45"/>
<circle class="t" style="animation-delay:2.24s" cx="435" cy="357" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.30s" cx="1134" cy="49" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.33s" cx="997" cy="41" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.05s" cx="1049" cy="107" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.29s" cx="516" cy="229" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.53s" cx="78" cy="133" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.39s" cx="1009" cy="219" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.73s" cx="83" cy="35" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.88s" cx="1133" cy="294" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.53s" cx="35" cy="257" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.97s" cx="662" cy="183" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.27s" cx="431" cy="48" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.59s" cx="807" cy="239" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.55s" cx="140" cy="70" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.38s" cx="1143" cy="42" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.22s" cx="777" cy="325" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.56s" cx="689" cy="73" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.35s" cx="881" cy="254" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.22s" cx="741" cy="69" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.72s" cx="187" cy="88" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.88s" cx="732" cy="329" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.09s" cx="731" cy="286" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.81s" cx="86" cy="42" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.70s" cx="1090" cy="77" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.83s" cx="995" cy="37" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.55s" cx="89" cy="29" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.15s" cx="896" cy="103" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.88s" cx="221" cy="54" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.60s" cx="62" cy="236" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.07s" cx="586" cy="271" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.95s" cx="1140" cy="222" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.30s" cx="443" cy="245" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.92s" cx="317" cy="325" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.95s" cx="842" cy="339" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.10s" cx="1074" cy="354" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.20s" cx="110" cy="32" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.19s" cx="682" cy="54" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.84s" cx="911" cy="260" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.97s" cx="510" cy="23" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.74s" cx="225" cy="73" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.64s" cx="223" cy="93" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.20s" cx="97" cy="338" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.18s" cx="358" cy="104" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.96s" cx="128" cy="218" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.61s" cx="874" cy="125" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.50s" cx="141" cy="300" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.91s" cx="874" cy="119" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.57s" cx="1028" cy="186" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.28s" cx="583" cy="351" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.91s" cx="988" cy="45" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.21s" cx="136" cy="47" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.39s" cx="401" cy="326" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.70s" cx="470" cy="310" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.51s" cx="878" cy="330" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.82s" cx="675" cy="127" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.89s" cx="47" cy="283" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.51s" cx="143" cy="325" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.82s" cx="167" cy="88" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.05s" cx="191" cy="201" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.45s" cx="1034" cy="349" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.32s" cx="535" cy="325" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.26s" cx="1027" cy="352" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.11s" cx="976" cy="133" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.43s" cx="243" cy="174" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.66s" cx="1178" cy="199" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.48s" cx="119" cy="321" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.40s" cx="935" cy="267" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.67s" cx="931" cy="246" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.62s" cx="181" cy="161" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.80s" cx="418" cy="36" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.81s" cx="523" cy="312" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.61s" cx="383" cy="200" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.24s" cx="886" cy="280" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.83s" cx="225" cy="339" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.66s" cx="630" cy="269" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.85s" cx="942" cy="291" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.76s" cx="639" cy="94" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.94s" cx="768" cy="348" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.52s" cx="746" cy="348" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.59s" cx="53" cy="193" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.29s" cx="75" cy="25" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.48s" cx="733" cy="207" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.77s" cx="1070" cy="50" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.76s" cx="744" cy="230" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.23s" cx="313" cy="27" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.56s" cx="983" cy="272" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.35s" cx="1115" cy="73" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.18s" cx="128" cy="178" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.78s" cx="1029" cy="317" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.77s" cx="135" cy="251" r="1.2" fill="#C9A24B"/>
<text class="m r" x="70" y="78" font-size="15" letter-spacing="5" fill="#C9A24B">THE BUILDER’S EDITION · 2026</text>
<text class="s r r2" x="66" y="185" font-size="88" fill="#F3EBDD">Shah Dhairya</text>
<path class="line" d="M70 218H690" stroke="#C9A24B" stroke-width="1.5"/>
<text class="s r r3" x="70" y="264" font-size="27" font-style="italic" fill="#D8CCB8">Full-stack developer. Ships for real gates, campuses and workshops.</text>
<text class="m r r3" x="70" y="325" font-size="15" letter-spacing="2" fill="#9B8F7C">REACT · TYPESCRIPT · PHP · MYSQL · SUPABASE</text>
<g fill="none" stroke="#C9A24B">
<circle cx="990" cy="190" r="118" stroke-opacity=".25"/>
<g class="orb"><circle cx="990" cy="190" r="96" stroke-dasharray="3 9"/><circle cx="1086" cy="190" r="5" fill="#C9A24B"/></g>
<g class="orb2"><circle cx="990" cy="190" r="70" stroke-opacity=".6" stroke-dasharray="120 40"/><circle cx="990" cy="120" r="4" fill="#F3EBDD" stroke="none"/></g>
</g>
<text class="s" x="990" y="208" text-anchor="middle" font-size="52" fill="#C9A24B">SD</text>
<metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTpmNTY2Mzc0OC1lZjc3LTQ2ZmQtOTYyNC02MDI1MzkwNzJlODAAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaPVIKGHfNeI7xsRMTdmHe5IAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDo3YjA1MmExZC1mYmNiLTRiYzctYTk2NC0wMzI4NGViNmQ5OGNscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoYnlfi7VDe/9O8HWH6L1bJgAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFgg9uy/tAsXVLGBCSSO6srjirbxnmrTWjm4HR/tCKoIp2+kZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaEA5rYGQzH792bCTn4kYKocAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYICo31vWWR914JbcgyL6+fUjwcmWJjixYSbtFbxPbS03mZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GQhMZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOmY1NjYzNzQ4LWVmNzctNDZmZC05NjI0LTYwMjUzOTA3MmU4MC9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjAyMTc4NjYyLTEzNjMtNDYyMS1hMTM4LWIwZDU3NzE2NWE2Y3JjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCD27L+0CxdUsYEJJI7qyuOKtvGeatNaObgdH+0Iqginb6JjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFgg3amM9AieoZT0jO0fDxsdLX++x5VSJ8JaSzJrTk9T452iY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggJIZcIveJC8DMWmFxKWjH53wa4yhVCne5NfiGqfDalY90Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQIcJ6MX7ct5CzZgGQxGiaO2I2K0h5iGC+E9xAwoHE5+vJnYEZF5A6Ut4g5FMvZ9A9gp4tpRUZo5bprbY97MXGNg=</c2pa:manifest></metadata></svg>
~~~~

## assets/entrygo.svg

~~~~ file=assets/entrygo.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 260" role="img" aria-label="EntryGo: Great events. Seamless entry.">
<style>text{font-family:Georgia,serif}.u{animation:u 1s ease-out both}.t{animation:t 3s ease-in-out infinite}.f{stroke-dasharray:8 8;animation:f 1.5s linear infinite}@keyframes u{from{opacity:0;transform:translateY(12px)}}@keyframes t{50%{opacity:.15}}@keyframes f{to{stroke-dashoffset:-16}}@media (prefers-reduced-motion:reduce){*{animation:none!important}}</style>
<rect width="1200" height="260" rx="16" fill="#14110F"/>
<circle class="t" style="animation-delay:1.89s" cx="860.5" cy="148.7" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="703.0" cy="69.8" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.99s" cx="952.8" cy="231.5" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.96s" cx="102.8" cy="125.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="811.9" cy="175.9" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="240.3" cy="108.6" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.58s" cx="873.8" cy="133.6" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.59s" cx="836.3" cy="63.3" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="833.4" cy="234.1" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="1087.1" cy="179.0" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.19s" cx="258.5" cy="22.9" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.17s" cx="751.0" cy="78.0" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.49s" cx="753.4" cy="238.1" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="223.2" cy="98.2" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.41s" cx="547.9" cy="42.5" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="921.9" cy="123.7" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.74s" cx="941.9" cy="124.8" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="146.3" cy="144.0" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.63s" cx="312.3" cy="24.7" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.13s" cx="1116.6" cy="235.7" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="465.6" cy="198.6" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.40s" cx="34.9" cy="67.1" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="30.6" cy="202.7" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.39s" cx="70.2" cy="215.6" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="395.1" cy="157.4" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="761.8" cy="65.3" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.72s" cx="463.8" cy="42.9" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="251.9" cy="120.4" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.91s" cx="840.1" cy="116.7" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.17s" cx="82.4" cy="123.5" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.02s" cx="847.9" cy="72.8" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="567.2" cy="51.2" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.80s" cx="92.8" cy="72.5" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="475.1" cy="193.4" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="880.3" cy="28.4" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.93s" cx="951.2" cy="28.4" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.72s" cx="1099.6" cy="68.3" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="760.8" cy="222.2" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="41.1" cy="186.6" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.92s" cx="843.6" cy="61.1" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.49s" cx="614.1" cy="43.3" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.67s" cx="1083.0" cy="20.5" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.67s" cx="972.8" cy="130.5" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.78s" cx="947.4" cy="37.1" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.64s" cx="357.5" cy="107.3" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="47.9" cy="202.5" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.37s" cx="161.7" cy="163.0" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.29s" cx="148.1" cy="234.8" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.06s" cx="129.1" cy="180.6" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.54s" cx="137.6" cy="100.9" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.29s" cx="191.5" cy="153.4" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="28.1" cy="36.5" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="714.6" cy="134.4" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.22s" cx="728.8" cy="162.7" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="944.0" cy="220.8" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.15s" cx="55.5" cy="169.8" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.29s" cx="1038.6" cy="59.6" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.33s" cx="839.5" cy="75.6" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="396.3" cy="40.8" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.94s" cx="778.7" cy="225.1" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.51s" cx="1173.3" cy="185.6" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="498.4" cy="24.6" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.66s" cx="1088.2" cy="92.3" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="1052.2" cy="194.8" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="977.5" cy="89.0" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.10s" cx="643.2" cy="232.4" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="773.9" cy="138.4" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.22s" cx="1080.0" cy="171.8" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.27s" cx="266.4" cy="83.2" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="321.8" cy="177.5" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.53s" cx="528.1" cy="171.1" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.24s" cx="893.6" cy="74.7" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="821.7" cy="66.0" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.89s" cx="766.2" cy="150.0" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="826.1" cy="86.9" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.20s" cx="36.9" cy="99.5" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="592.7" cy="233.3" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.82s" cx="912.5" cy="59.1" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.91s" cx="494.4" cy="171.7" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="130.0" cy="225.1" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.50s" cx="55.6" cy="202.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.57s" cx="951.3" cy="167.6" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.03s" cx="240.3" cy="219.1" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.98s" cx="700.9" cy="165.5" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="132.6" cy="236.2" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="680.8" cy="69.1" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="1009.0" cy="48.6" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="858.3" cy="50.4" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="444.8" cy="135.1" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.74s" cx="943.3" cy="82.8" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.29s" cx="279.8" cy="62.7" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.15s" cx="443.8" cy="161.1" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.61s" cx="78.7" cy="166.0" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="54.1" cy="116.4" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.38s" cx="845.4" cy="40.6" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.44s" cx="221.6" cy="70.8" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.35s" cx="98.8" cy="99.5" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.81s" cx="663.6" cy="35.7" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="672.9" cy="211.4" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.57s" cx="147.7" cy="227.6" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.72s" cx="218.0" cy="210.2" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.25s" cx="327.8" cy="223.3" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.19s" cx="106.3" cy="119.7" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="789.0" cy="99.5" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="578.6" cy="59.6" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="617.0" cy="25.4" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.22s" cx="643.1" cy="71.5" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.81s" cx="775.3" cy="51.9" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="878.8" cy="208.6" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="230.8" cy="69.9" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.70s" cx="115.1" cy="67.7" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="183.0" cy="62.1" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.75s" cx="1109.8" cy="108.4" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="1120.1" cy="71.3" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="1120.0" cy="128.3" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.86s" cx="271.0" cy="203.5" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:3.00s" cx="549.6" cy="69.8" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="492.1" cy="95.5" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.07s" cx="453.8" cy="55.7" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.00s" cx="724.7" cy="76.7" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.69s" cx="845.6" cy="50.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="1133.9" cy="52.8" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.57s" cx="694.4" cy="215.0" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="214.3" cy="148.8" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="1050.5" cy="165.6" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="332.0" cy="227.2" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.15s" cx="1081.1" cy="42.9" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.87s" cx="355.2" cy="232.7" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.26s" cx="634.1" cy="206.7" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="614.9" cy="45.7" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="700.1" cy="196.2" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.89s" cx="243.5" cy="36.7" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="230.6" cy="172.3" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.71s" cx="444.9" cy="135.3" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.22s" cx="879.9" cy="157.3" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.02s" cx="947.5" cy="22.1" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="842.6" cy="162.5" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="931.4" cy="71.2" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="260.3" cy="110.0" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.70s" cx="289.7" cy="181.8" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.99s" cx="909.6" cy="48.1" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.64s" cx="328.6" cy="27.8" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.22s" cx="508.1" cy="37.1" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.83s" cx="689.3" cy="98.2" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.31s" cx="223.5" cy="126.0" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="206.7" cy="101.3" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.30s" cx="989.2" cy="161.3" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="1140.9" cy="63.2" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.90s" cx="316.7" cy="200.7" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.55s" cx="1035.2" cy="149.5" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.05s" cx="640.4" cy="179.6" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="25.5" cy="58.1" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="286.8" cy="78.3" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.96s" cx="42.4" cy="45.1" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="192.4" cy="93.8" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.96s" cx="504.2" cy="125.3" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.16s" cx="117.4" cy="55.7" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.87s" cx="828.1" cy="77.8" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.19s" cx="416.4" cy="128.2" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="670.0" cy="31.3" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="466.9" cy="177.7" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.39s" cx="950.3" cy="40.7" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.57s" cx="841.0" cy="196.9" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="128.3" cy="166.0" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.41s" cx="243.6" cy="148.1" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="299.5" cy="76.9" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="860.3" cy="26.8" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.66s" cx="357.3" cy="160.8" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.84s" cx="1066.1" cy="65.0" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.99s" cx="322.5" cy="54.6" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="979.3" cy="177.6" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.38s" cx="379.2" cy="89.4" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.17s" cx="726.7" cy="39.6" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="195.5" cy="225.0" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.39s" cx="249.3" cy="46.3" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.56s" cx="440.9" cy="177.6" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.33s" cx="143.2" cy="35.4" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="313.0" cy="167.1" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="573.2" cy="176.7" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="538.3" cy="224.1" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.86s" cx="141.7" cy="120.3" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.84s" cx="63.4" cy="235.9" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.39s" cx="560.4" cy="156.3" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="890.8" cy="189.6" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="476.9" cy="40.7" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.15s" cx="354.1" cy="188.9" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.32s" cx="101.9" cy="56.1" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.50s" cx="216.2" cy="58.2" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.28s" cx="412.1" cy="47.1" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.92s" cx="155.7" cy="77.1" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.68s" cx="1068.9" cy="124.0" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.81s" cx="354.9" cy="122.4" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="170.4" cy="62.6" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.32s" cx="963.6" cy="94.5" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="564.3" cy="237.9" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.56s" cx="392.6" cy="58.0" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="237.5" cy="112.1" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="686.9" cy="22.3" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.82s" cx="1063.3" cy="229.4" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.55s" cx="969.9" cy="78.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="429.3" cy="103.2" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.68s" cx="1075.1" cy="110.3" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.66s" cx="896.5" cy="73.8" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.41s" cx="1169.1" cy="180.2" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.44s" cx="313.7" cy="164.3" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="175.0" cy="138.6" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="420.5" cy="205.6" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.64s" cx="181.3" cy="226.4" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="776.9" cy="30.6" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.64s" cx="548.6" cy="94.6" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.35s" cx="1029.0" cy="67.1" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="136.5" cy="92.0" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.39s" cx="283.4" cy="35.5" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.22s" cx="250.2" cy="121.7" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.41s" cx="1126.7" cy="88.2" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.68s" cx="565.7" cy="217.9" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="1033.8" cy="146.1" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="981.9" cy="134.1" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.25s" cx="1041.3" cy="166.4" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="441.4" cy="230.9" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.37s" cx="1080.6" cy="27.7" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="852.3" cy="114.4" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.57s" cx="971.7" cy="193.6" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="884.0" cy="196.4" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.65s" cx="1171.2" cy="115.4" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.13s" cx="1098.5" cy="64.4" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="869.4" cy="61.1" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.50s" cx="795.4" cy="51.5" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:3.00s" cx="670.9" cy="194.9" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.73s" cx="659.6" cy="187.1" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="1091.8" cy="65.6" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="1062.5" cy="218.1" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="1101.8" cy="143.2" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="952.0" cy="113.2" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.78s" cx="340.2" cy="112.5" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.40s" cx="127.1" cy="21.2" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.15s" cx="888.1" cy="72.2" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.55s" cx="223.5" cy="152.6" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.61s" cx="699.2" cy="178.6" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="844.3" cy="80.0" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="81.0" cy="227.7" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="100.8" cy="195.3" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="553.6" cy="160.5" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.01s" cx="909.2" cy="73.9" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="495.7" cy="156.0" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.49s" cx="273.5" cy="38.7" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="605.3" cy="60.4" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="1148.7" cy="127.0" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.41s" cx="249.6" cy="150.2" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.51s" cx="105.0" cy="174.3" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="430.7" cy="113.5" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.07s" cx="474.6" cy="53.5" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.72s" cx="27.4" cy="206.9" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.06s" cx="750.7" cy="222.5" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="365.9" cy="141.9" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.21s" cx="1121.2" cy="52.0" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.55s" cx="937.6" cy="149.8" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="1116.0" cy="140.9" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.55s" cx="153.9" cy="217.5" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="394.9" cy="125.5" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="1058.4" cy="97.0" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="761.4" cy="124.9" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.16s" cx="726.6" cy="192.9" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="469.7" cy="99.8" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.62s" cx="340.0" cy="93.1" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="820.4" cy="24.8" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="954.5" cy="52.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.17s" cx="326.0" cy="181.4" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.73s" cx="1118.5" cy="141.2" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.27s" cx="1093.1" cy="115.5" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.24s" cx="1016.0" cy="104.9" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="894.1" cy="151.3" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.11s" cx="84.9" cy="47.3" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.12s" cx="750.9" cy="44.7" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.54s" cx="726.7" cy="167.9" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="1155.7" cy="115.6" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="289.9" cy="234.4" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.12s" cx="223.1" cy="59.6" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="875.1" cy="33.0" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="58.9" cy="116.7" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.73s" cx="543.8" cy="213.9" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.01s" cx="479.3" cy="227.5" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.74s" cx="670.5" cy="51.3" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.15s" cx="821.2" cy="21.0" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.36s" cx="617.2" cy="21.2" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="796.4" cy="145.4" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="1133.5" cy="230.2" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="387.0" cy="102.9" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="939.0" cy="193.4" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.97s" cx="818.1" cy="90.0" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.79s" cx="728.6" cy="54.9" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.47s" cx="339.1" cy="223.0" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="898.1" cy="52.8" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.72s" cx="1072.4" cy="149.0" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.80s" cx="121.2" cy="191.0" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.83s" cx="151.9" cy="211.7" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="317.7" cy="180.7" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="592.9" cy="178.8" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="342.4" cy="101.5" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.83s" cx="1177.6" cy="113.9" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="899.9" cy="120.4" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.20s" cx="1122.0" cy="124.0" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.25s" cx="188.1" cy="169.5" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.96s" cx="647.5" cy="182.9" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.91s" cx="456.8" cy="74.8" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.10s" cx="574.4" cy="39.1" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.68s" cx="59.9" cy="122.2" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.16s" cx="865.8" cy="95.5" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="178.5" cy="199.2" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="600.2" cy="94.0" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="569.7" cy="192.9" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.74s" cx="276.5" cy="219.4" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="914.6" cy="158.8" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.56s" cx="534.5" cy="41.6" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.42s" cx="811.1" cy="183.8" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.39s" cx="974.6" cy="231.6" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="813.3" cy="141.9" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.50s" cx="179.0" cy="123.5" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.80s" cx="446.5" cy="141.9" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.77s" cx="208.1" cy="214.9" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="1158.7" cy="50.9" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.90s" cx="466.6" cy="140.4" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.09s" cx="257.3" cy="47.3" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.89s" cx="673.1" cy="228.6" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="1121.3" cy="159.5" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="797.1" cy="99.3" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.90s" cx="1144.3" cy="73.7" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.19s" cx="31.4" cy="141.7" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.52s" cx="157.1" cy="204.1" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.05s" cx="1094.9" cy="238.3" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="523" cy="58" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.11s" cx="1176" cy="26" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.61s" cx="233" cy="61" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.06s" cx="703" cy="184" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.45s" cx="611" cy="233" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.95s" cx="1043" cy="93" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.89s" cx="1119" cy="90" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.84s" cx="985" cy="144" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.07s" cx="143" cy="111" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.95s" cx="563" cy="225" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.55s" cx="502" cy="172" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.43s" cx="434" cy="36" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.83s" cx="336" cy="69" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.02s" cx="140" cy="203" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.48s" cx="504" cy="151" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.28s" cx="356" cy="230" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.00s" cx="95" cy="117" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.87s" cx="1135" cy="34" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.13s" cx="716" cy="68" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.17s" cx="618" cy="32" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.24s" cx="691" cy="110" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.36s" cx="971" cy="150" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.80s" cx="1129" cy="180" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.36s" cx="978" cy="112" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.34s" cx="929" cy="105" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.79s" cx="342" cy="98" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.83s" cx="39" cy="179" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.33s" cx="155" cy="225" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.63s" cx="207" cy="202" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.13s" cx="799" cy="80" r="1.2" fill="#C9A24B"/>
<rect x="14" y="14" width="1172" height="232" rx="8" fill="none" stroke="#C9A24B" stroke-opacity=".4"/>
<text x="50" y="82" font-size="48" fill="#F3EBDD" class="u">EntryGo</text>
<text x="50" y="120" font-size="22" fill="#C9A24B" class="u" font-style="italic">Great events. Seamless entry.</text>
<g class="u" style="animation-delay:0.0s">
<rect x="50" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="160" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Guest list</text>
</g>
<path class="f" d="M274 188H336" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.2s">
<rect x="340" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="450" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">QR pass</text>
</g>
<path class="f" d="M564 188H626" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.4s">
<rect x="630" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="740" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Gate scan</text>
</g>
<path class="f" d="M854 188H916" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.6000000000000001s">
<rect x="920" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="1030" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Live stats</text>
</g>
</svg>
~~~~

## assets/iti-skilltrack.svg

~~~~ file=assets/iti-skilltrack.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 260" role="img" aria-label="ITI SkillTrack: Practical training, on record.">
<style>text{font-family:Georgia,serif}.u{animation:u 1s ease-out both}.t{animation:t 3s ease-in-out infinite}.f{stroke-dasharray:8 8;animation:f 1.5s linear infinite}@keyframes u{from{opacity:0;transform:translateY(12px)}}@keyframes t{50%{opacity:.15}}@keyframes f{to{stroke-dashoffset:-16}}@media (prefers-reduced-motion:reduce){*{animation:none!important}}</style>
<rect width="1200" height="260" rx="16" fill="#14110F"/>
<circle class="t" style="animation-delay:2.14s" cx="22.1" cy="30.8" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="383.1" cy="145.1" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.25s" cx="1066.9" cy="149.7" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="255.2" cy="59.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="1101.2" cy="78.8" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.55s" cx="395.2" cy="232.6" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="98.0" cy="202.7" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="885.6" cy="79.5" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="787.7" cy="229.8" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.98s" cx="743.0" cy="163.8" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="659.5" cy="99.0" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="184.3" cy="54.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.77s" cx="949.0" cy="55.2" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.72s" cx="670.1" cy="110.8" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.05s" cx="87.4" cy="113.0" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.27s" cx="300.6" cy="201.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.28s" cx="573.8" cy="105.3" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.30s" cx="277.9" cy="167.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="603.6" cy="223.2" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.54s" cx="100.6" cy="38.1" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.27s" cx="772.6" cy="113.2" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="1106.5" cy="73.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.92s" cx="396.2" cy="220.2" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.29s" cx="212.5" cy="30.0" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.54s" cx="771.7" cy="54.4" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="608.0" cy="93.8" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="851.5" cy="132.3" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.01s" cx="522.6" cy="165.5" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="24.1" cy="69.0" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="121.9" cy="171.2" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.00s" cx="328.8" cy="167.5" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.20s" cx="818.6" cy="114.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="649.9" cy="237.9" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="602.7" cy="127.5" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.01s" cx="594.9" cy="197.9" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.80s" cx="964.9" cy="124.2" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="167.4" cy="170.9" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.73s" cx="1152.5" cy="29.9" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="150.9" cy="90.8" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.75s" cx="858.7" cy="96.6" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.10s" cx="846.2" cy="80.9" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.31s" cx="24.2" cy="40.1" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="758.6" cy="54.2" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.15s" cx="153.6" cy="103.7" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="69.1" cy="97.8" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.99s" cx="389.2" cy="220.0" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.60s" cx="702.3" cy="233.3" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="676.4" cy="63.2" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="411.4" cy="102.2" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="278.2" cy="81.0" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="505.8" cy="166.1" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="339.9" cy="189.4" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.34s" cx="620.2" cy="74.8" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="455.2" cy="83.9" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.13s" cx="969.5" cy="126.2" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.64s" cx="544.4" cy="98.7" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="895.5" cy="181.3" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="929.9" cy="164.0" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.91s" cx="824.5" cy="80.0" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="57.5" cy="231.6" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.01s" cx="1141.2" cy="197.0" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.01s" cx="145.9" cy="195.0" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.46s" cx="448.3" cy="79.4" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="1058.6" cy="206.7" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="508.6" cy="89.1" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.55s" cx="203.0" cy="81.8" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.56s" cx="404.5" cy="207.4" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.28s" cx="243.1" cy="190.0" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="1067.2" cy="116.7" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="316.1" cy="24.5" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="32.9" cy="101.8" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.00s" cx="808.3" cy="157.4" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.06s" cx="802.2" cy="154.4" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="1012.2" cy="220.0" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="686.6" cy="90.8" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.98s" cx="767.5" cy="152.4" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.37s" cx="266.9" cy="88.5" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="1066.7" cy="45.5" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.72s" cx="1013.6" cy="73.6" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="64.0" cy="195.2" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.81s" cx="920.4" cy="125.4" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.16s" cx="461.2" cy="70.1" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.33s" cx="996.9" cy="140.6" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="141.3" cy="77.2" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="1171.9" cy="40.0" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.64s" cx="22.5" cy="40.6" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="521.8" cy="131.7" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="618.7" cy="236.0" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="592.7" cy="101.8" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.63s" cx="1038.0" cy="98.7" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.84s" cx="673.5" cy="82.5" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="448.5" cy="45.2" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="400.0" cy="92.3" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="504.2" cy="230.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="207.9" cy="165.7" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="490.8" cy="71.2" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.37s" cx="985.0" cy="102.5" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.09s" cx="274.9" cy="231.3" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="596.5" cy="123.9" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.52s" cx="768.5" cy="172.6" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.93s" cx="177.9" cy="154.9" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="384.2" cy="141.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="735.2" cy="49.6" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="653.6" cy="155.7" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="277.7" cy="117.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.70s" cx="893.6" cy="100.1" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="973.7" cy="163.6" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.84s" cx="58.5" cy="225.5" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="330.4" cy="206.1" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="624.0" cy="23.5" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="983.0" cy="171.5" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="255.5" cy="217.7" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="410.4" cy="34.5" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.87s" cx="160.1" cy="55.1" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.84s" cx="1087.3" cy="219.2" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.97s" cx="530.6" cy="195.1" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="960.4" cy="181.1" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.27s" cx="1093.1" cy="141.5" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="186.5" cy="173.8" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.36s" cx="548.9" cy="63.3" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.84s" cx="884.0" cy="202.9" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="479.5" cy="69.3" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.86s" cx="447.1" cy="132.2" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="894.1" cy="183.9" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.07s" cx="263.3" cy="96.4" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="491.0" cy="135.4" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.76s" cx="567.3" cy="131.5" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.59s" cx="858.1" cy="97.7" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.28s" cx="340.1" cy="159.8" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="691.2" cy="67.9" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="946.5" cy="75.9" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.66s" cx="717.8" cy="157.7" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.33s" cx="358.8" cy="209.8" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="965.6" cy="116.1" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.86s" cx="239.4" cy="42.2" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="193.0" cy="68.7" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.16s" cx="192.7" cy="60.3" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.57s" cx="571.1" cy="138.3" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.51s" cx="990.7" cy="23.7" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="64.4" cy="188.9" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.61s" cx="272.4" cy="191.8" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.18s" cx="284.8" cy="146.0" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="576.7" cy="34.4" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.07s" cx="197.9" cy="141.2" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="993.1" cy="211.5" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="117.5" cy="75.6" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.47s" cx="310.4" cy="86.0" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="934.6" cy="179.0" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="29.6" cy="92.4" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="925.2" cy="239.1" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.11s" cx="898.0" cy="110.6" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="382.5" cy="36.0" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="531.2" cy="116.2" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.49s" cx="572.1" cy="59.2" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.67s" cx="492.9" cy="165.4" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.38s" cx="686.8" cy="73.9" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="112.6" cy="101.2" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.93s" cx="35.4" cy="157.9" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.53s" cx="565.2" cy="48.8" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="864.9" cy="65.0" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="783.0" cy="24.8" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="712.8" cy="94.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.01s" cx="352.8" cy="193.9" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.64s" cx="957.4" cy="45.4" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.20s" cx="1106.1" cy="25.5" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="228.4" cy="106.9" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="161.9" cy="135.0" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.90s" cx="464.4" cy="115.8" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="393.3" cy="162.2" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="896.2" cy="81.3" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="540.8" cy="212.3" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="904.9" cy="80.8" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.56s" cx="513.4" cy="226.5" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.71s" cx="670.6" cy="111.6" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.33s" cx="1082.1" cy="86.6" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.13s" cx="93.2" cy="223.3" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.90s" cx="850.4" cy="24.3" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="569.1" cy="23.5" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="114.5" cy="39.9" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.55s" cx="178.9" cy="200.6" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="299.5" cy="204.7" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.23s" cx="133.2" cy="227.8" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="1021.4" cy="42.1" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="701.6" cy="178.6" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.49s" cx="236.5" cy="116.2" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="366.9" cy="80.5" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="949.4" cy="129.1" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="610.2" cy="130.9" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="498.2" cy="216.4" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.94s" cx="1055.4" cy="237.8" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="964.6" cy="154.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.99s" cx="771.3" cy="198.1" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.24s" cx="1021.4" cy="58.6" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="245.0" cy="121.8" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.29s" cx="786.4" cy="43.0" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.95s" cx="817.3" cy="29.5" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="473.6" cy="113.5" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="878.9" cy="163.0" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="617.9" cy="61.3" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.89s" cx="921.8" cy="238.4" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="299.2" cy="183.4" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="986.7" cy="213.4" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.36s" cx="571.4" cy="88.7" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="997.6" cy="205.8" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.51s" cx="200.6" cy="145.0" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.01s" cx="138.9" cy="54.1" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="1003.6" cy="92.4" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.91s" cx="330.3" cy="106.9" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.31s" cx="460.7" cy="22.8" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="20.5" cy="231.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="48.2" cy="41.9" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.75s" cx="604.7" cy="74.2" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="451.8" cy="237.7" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.37s" cx="1003.9" cy="24.6" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.43s" cx="826.8" cy="141.0" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.46s" cx="646.2" cy="78.5" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.57s" cx="841.6" cy="146.1" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.88s" cx="715.1" cy="222.8" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.70s" cx="398.3" cy="224.1" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="406.6" cy="175.4" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.94s" cx="788.5" cy="226.2" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="555.7" cy="187.1" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="738.8" cy="198.0" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.05s" cx="1055.4" cy="48.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="407.8" cy="228.9" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="940.0" cy="159.0" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.92s" cx="222.4" cy="36.7" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.05s" cx="577.7" cy="110.7" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="1005.7" cy="191.5" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.71s" cx="373.6" cy="128.1" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.94s" cx="606.2" cy="91.1" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.99s" cx="255.0" cy="93.8" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.28s" cx="84.3" cy="113.0" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="1140.7" cy="204.1" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.74s" cx="34.5" cy="104.4" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.86s" cx="96.0" cy="139.3" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="489.1" cy="42.5" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="713.9" cy="45.5" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.61s" cx="1164.5" cy="186.9" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.64s" cx="791.4" cy="80.8" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="1058.4" cy="74.5" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="363.3" cy="187.5" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.00s" cx="649.9" cy="224.2" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.74s" cx="676.6" cy="238.3" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.38s" cx="660.6" cy="179.9" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.87s" cx="574.5" cy="159.5" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="1118.5" cy="23.1" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.63s" cx="89.2" cy="193.9" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.94s" cx="948.4" cy="72.4" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.68s" cx="837.5" cy="136.3" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.98s" cx="700.6" cy="230.0" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.86s" cx="306.8" cy="133.5" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.04s" cx="952.0" cy="58.5" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="1105.2" cy="24.1" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="1106.2" cy="55.9" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.19s" cx="655.5" cy="224.2" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="200.7" cy="49.4" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.10s" cx="693.3" cy="46.8" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.52s" cx="186.1" cy="200.5" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.65s" cx="1109.9" cy="198.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.00s" cx="1026.1" cy="201.7" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.30s" cx="916.9" cy="159.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="400.2" cy="203.5" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="812.9" cy="170.6" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.70s" cx="339.7" cy="75.4" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.41s" cx="1017.1" cy="215.6" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="800.9" cy="46.8" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.30s" cx="375.3" cy="41.6" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="561.4" cy="199.4" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.32s" cx="424.8" cy="213.6" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.22s" cx="893.3" cy="40.1" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.25s" cx="306.3" cy="166.0" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.23s" cx="541.5" cy="26.8" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.73s" cx="934.9" cy="177.1" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="831.3" cy="48.0" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.88s" cx="347.3" cy="182.6" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.98s" cx="347.6" cy="210.1" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.44s" cx="460.6" cy="222.8" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.35s" cx="677.5" cy="209.8" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.78s" cx="139.6" cy="130.4" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.47s" cx="521.6" cy="237.9" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.15s" cx="993.7" cy="216.3" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.37s" cx="758.4" cy="182.9" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.98s" cx="376.9" cy="133.3" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="563.0" cy="220.7" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="574.5" cy="232.2" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.76s" cx="762.7" cy="211.9" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.97s" cx="49.0" cy="206.5" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="981.3" cy="67.0" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.41s" cx="496.9" cy="63.2" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.19s" cx="123.2" cy="235.2" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="501.0" cy="146.8" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="754.5" cy="100.4" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="621.9" cy="148.3" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="499.8" cy="97.2" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.52s" cx="1109.4" cy="150.0" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.28s" cx="310.0" cy="89.4" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="1156.0" cy="143.9" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.16s" cx="204.6" cy="96.1" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.67s" cx="294.2" cy="191.7" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.61s" cx="638.2" cy="29.4" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.00s" cx="819.4" cy="103.7" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="370.2" cy="34.7" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="280.3" cy="29.6" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.10s" cx="874.6" cy="157.6" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="290.2" cy="60.9" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.45s" cx="545.8" cy="177.4" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.42s" cx="711.2" cy="163.9" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.69s" cx="241.1" cy="234.2" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="760.9" cy="42.0" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="998.0" cy="22.8" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.61s" cx="927.8" cy="178.1" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.70s" cx="837.0" cy="85.7" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="902.3" cy="146.1" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.96s" cx="459.2" cy="237.0" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.63s" cx="54.5" cy="140.0" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="385.4" cy="65.8" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.65s" cx="896.5" cy="127.7" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="273.0" cy="123.8" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.78s" cx="792.1" cy="188.1" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.33s" cx="870.0" cy="167.2" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.61s" cx="713.5" cy="180.3" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="417.8" cy="41.1" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.19s" cx="690.0" cy="58.1" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.35s" cx="891.4" cy="52.5" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="617.4" cy="79.4" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="348.7" cy="185.0" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="315.7" cy="228.9" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.04s" cx="402.9" cy="90.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.29s" cx="1061.9" cy="25.3" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.67s" cx="175" cy="35" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.14s" cx="1049" cy="184" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.63s" cx="1083" cy="31" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.95s" cx="932" cy="93" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.96s" cx="111" cy="171" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.86s" cx="1022" cy="108" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.87s" cx="721" cy="233" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.13s" cx="1025" cy="48" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.91s" cx="809" cy="76" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.03s" cx="482" cy="222" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.56s" cx="29" cy="223" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.85s" cx="288" cy="144" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.11s" cx="998" cy="165" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.14s" cx="596" cy="36" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.87s" cx="233" cy="71" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.64s" cx="121" cy="108" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.34s" cx="1166" cy="185" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.83s" cx="872" cy="143" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.43s" cx="722" cy="214" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.65s" cx="603" cy="133" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.42s" cx="294" cy="136" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.39s" cx="395" cy="143" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.18s" cx="490" cy="45" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.39s" cx="494" cy="145" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.62s" cx="734" cy="225" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.53s" cx="915" cy="80" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.46s" cx="1101" cy="240" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.11s" cx="340" cy="63" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.39s" cx="1110" cy="195" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.06s" cx="390" cy="218" r="1.2" fill="#C9A24B"/>
<rect x="14" y="14" width="1172" height="232" rx="8" fill="none" stroke="#C9A24B" stroke-opacity=".4"/>
<text x="50" y="82" font-size="48" fill="#F3EBDD" class="u">ITI SkillTrack</text>
<text x="50" y="120" font-size="22" fill="#C9A24B" class="u" font-style="italic">Practical training, on record.</text>
<g class="u" style="animation-delay:0.0s">
<rect x="50" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="160" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Attendance</text>
</g>
<path class="f" d="M274 188H336" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.2s">
<rect x="340" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="450" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Photo proof</text>
</g>
<path class="f" d="M564 188H626" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.4s">
<rect x="630" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="740" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Approval</text>
</g>
<path class="f" d="M854 188H916" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.6000000000000001s">
<rect x="920" y="160" width="220" height="56" rx="28" fill="none" stroke="#C9A24B"/>
<text x="1030" y="195" font-size="21" fill="#F3EBDD" text-anchor="middle">Competency</text>
</g>
</svg>
~~~~

## assets/timeline.svg

~~~~ file=assets/timeline.svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 260" role="img" aria-label="Timeline of awards from 2023 to 2026">
<style>text{font-family:Georgia,serif}.u{animation:u 1s ease-out both}.t{animation:t 3s ease-in-out infinite}.f{stroke-dasharray:8 8;animation:f 1.5s linear infinite}@keyframes u{from{opacity:0;transform:translateY(12px)}}@keyframes t{50%{opacity:.15}}@keyframes f{to{stroke-dashoffset:-16}}@media (prefers-reduced-motion:reduce){*{animation:none!important}}</style>
<rect width="1200" height="260" rx="16" fill="#14110F"/>
<circle class="t" style="animation-delay:0.93s" cx="35.7" cy="217.9" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.64s" cx="155.4" cy="100.8" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.54s" cx="310.1" cy="147.2" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.92s" cx="630.1" cy="190.3" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="1084.9" cy="194.1" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.43s" cx="402.3" cy="49.5" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.82s" cx="134.4" cy="223.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.10s" cx="832.7" cy="72.4" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.50s" cx="426.6" cy="129.6" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.58s" cx="746.7" cy="113.5" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="844.8" cy="29.1" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.35s" cx="192.7" cy="136.2" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.38s" cx="131.7" cy="157.1" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="272.3" cy="188.3" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.80s" cx="412.0" cy="107.6" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.03s" cx="1140.9" cy="216.0" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.64s" cx="1111.8" cy="45.8" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="889.3" cy="152.2" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="138.7" cy="192.4" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="814.2" cy="110.3" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="1102.8" cy="104.6" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.41s" cx="962.3" cy="86.3" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="587.5" cy="37.4" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.03s" cx="513.1" cy="234.3" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.87s" cx="115.6" cy="174.9" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.82s" cx="38.3" cy="223.3" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.79s" cx="965.1" cy="80.5" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.77s" cx="333.8" cy="29.0" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.98s" cx="878.1" cy="66.2" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.69s" cx="791.2" cy="148.3" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="1117.9" cy="20.7" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.17s" cx="1177.4" cy="43.0" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.52s" cx="868.8" cy="29.3" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="589.8" cy="51.9" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.41s" cx="172.5" cy="212.7" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.80s" cx="297.5" cy="121.2" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="1052.4" cy="132.5" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.97s" cx="269.6" cy="23.6" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.94s" cx="163.8" cy="112.0" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.76s" cx="581.9" cy="213.3" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.19s" cx="899.9" cy="86.4" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="663.6" cy="151.0" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.50s" cx="419.1" cy="201.3" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.93s" cx="157.2" cy="66.2" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.17s" cx="884.7" cy="162.6" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.55s" cx="672.3" cy="222.6" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="703.0" cy="128.7" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.72s" cx="169.6" cy="113.7" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="670.7" cy="99.6" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.28s" cx="450.9" cy="233.8" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.05s" cx="856.9" cy="106.9" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.78s" cx="445.7" cy="72.6" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.62s" cx="1109.2" cy="82.9" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="87.7" cy="216.4" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.72s" cx="315.6" cy="173.6" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.41s" cx="469.4" cy="71.4" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="1015.2" cy="45.2" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.96s" cx="849.6" cy="121.0" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.18s" cx="868.9" cy="35.1" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.00s" cx="569.2" cy="216.1" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="135.6" cy="149.5" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="1097.3" cy="180.7" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.69s" cx="417.4" cy="146.0" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="963.5" cy="60.0" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="1115.7" cy="229.4" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.82s" cx="148.5" cy="110.3" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.91s" cx="417.4" cy="27.5" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="218.5" cy="87.3" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.70s" cx="617.7" cy="76.0" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.83s" cx="927.5" cy="54.3" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="1073.5" cy="56.4" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.40s" cx="267.9" cy="93.1" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.28s" cx="488.4" cy="124.5" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.32s" cx="1067.7" cy="113.6" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.75s" cx="1154.3" cy="135.6" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.14s" cx="335.0" cy="49.7" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.08s" cx="830.4" cy="121.4" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="225.4" cy="94.0" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.63s" cx="22.8" cy="176.4" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="321.5" cy="66.6" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.65s" cx="399.1" cy="74.7" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.84s" cx="421.7" cy="194.0" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="1046.5" cy="163.9" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="210.6" cy="76.8" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.47s" cx="699.5" cy="114.5" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="893.9" cy="95.1" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="317.0" cy="206.5" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="433.4" cy="215.6" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.30s" cx="250.7" cy="197.3" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.93s" cx="810.9" cy="82.1" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="1162.3" cy="29.5" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.05s" cx="236.6" cy="115.9" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.74s" cx="210.9" cy="158.5" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="228.4" cy="212.3" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.52s" cx="300.4" cy="133.0" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.66s" cx="863.3" cy="216.7" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.13s" cx="983.8" cy="24.1" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="718.6" cy="192.0" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.88s" cx="1007.3" cy="171.6" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.06s" cx="941.1" cy="109.9" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.98s" cx="390.3" cy="49.4" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.21s" cx="167.2" cy="104.7" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.66s" cx="488.3" cy="196.0" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="1102.7" cy="210.1" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.30s" cx="641.5" cy="193.3" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.35s" cx="316.2" cy="41.4" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="492.7" cy="138.4" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.12s" cx="942.9" cy="195.1" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.95s" cx="188.7" cy="187.5" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.11s" cx="418.2" cy="53.8" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.38s" cx="962.0" cy="94.7" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.54s" cx="884.9" cy="214.2" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="488.3" cy="209.5" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.67s" cx="440.5" cy="80.2" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="374.0" cy="38.6" r="0.42" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.89s" cx="65.5" cy="198.2" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.66s" cx="645.8" cy="110.3" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.27s" cx="1087.0" cy="42.6" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.02s" cx="763.3" cy="197.5" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="80.0" cy="22.3" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.34s" cx="197.1" cy="136.9" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.47s" cx="631.9" cy="218.2" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.19s" cx="575.6" cy="81.1" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.35s" cx="809.3" cy="86.9" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.46s" cx="945.9" cy="100.0" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.05s" cx="542.7" cy="143.8" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="1133.9" cy="21.6" r="0.84" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.14s" cx="587.7" cy="207.0" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.01s" cx="848.1" cy="201.1" r="0.52" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.98s" cx="772.4" cy="30.0" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.23s" cx="681.1" cy="90.8" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="110.7" cy="220.0" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="535.5" cy="87.8" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.04s" cx="1151.6" cy="230.4" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="107.3" cy="47.2" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.38s" cx="510.1" cy="236.9" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="277.1" cy="68.8" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.82s" cx="85.5" cy="136.2" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.02s" cx="670.8" cy="151.4" r="0.48" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="819.5" cy="177.1" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.39s" cx="351.7" cy="28.8" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="235.9" cy="209.2" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.56s" cx="966.7" cy="127.4" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.81s" cx="875.6" cy="236.6" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.02s" cx="429.8" cy="96.8" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="998.9" cy="94.4" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="374.2" cy="58.7" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.77s" cx="977.7" cy="33.9" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.20s" cx="1161.3" cy="226.1" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.12s" cx="1178.5" cy="137.7" r="0.87" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.76s" cx="49.6" cy="228.2" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.68s" cx="438.3" cy="147.1" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.84s" cx="1037.4" cy="76.5" r="0.79" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.06s" cx="503.0" cy="227.7" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.10s" cx="694.9" cy="72.1" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="130.3" cy="222.4" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.09s" cx="424.1" cy="51.6" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.99s" cx="947.6" cy="120.9" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.91s" cx="1094.6" cy="137.2" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.56s" cx="1158.4" cy="180.7" r="0.70" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.53s" cx="494.3" cy="143.0" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.60s" cx="1016.3" cy="25.4" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.72s" cx="189.7" cy="222.8" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="497.4" cy="150.1" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="127.2" cy="176.9" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="956.7" cy="209.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.52s" cx="26.0" cy="185.9" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.09s" cx="41.5" cy="114.9" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="1157.6" cy="66.1" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.08s" cx="144.9" cy="69.0" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.96s" cx="396.2" cy="89.5" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.49s" cx="486.7" cy="174.1" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.39s" cx="233.9" cy="42.3" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.36s" cx="1085.0" cy="43.1" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.01s" cx="449.6" cy="48.2" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.27s" cx="568.3" cy="124.0" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.83s" cx="511.1" cy="60.9" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.65s" cx="1059.9" cy="238.9" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.99s" cx="278.4" cy="158.7" r="0.74" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.74s" cx="820.8" cy="239.8" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="526.5" cy="163.5" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.61s" cx="420.8" cy="236.5" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.92s" cx="572.7" cy="183.9" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.79s" cx="796.8" cy="20.3" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.11s" cx="520.7" cy="25.9" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="254.6" cy="208.4" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="435.1" cy="156.4" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.79s" cx="924.6" cy="20.9" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.96s" cx="1043.3" cy="130.1" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.90s" cx="727.1" cy="197.9" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.34s" cx="473.0" cy="135.3" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.32s" cx="1169.0" cy="222.2" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.21s" cx="832.2" cy="51.1" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.49s" cx="800.7" cy="158.7" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.80s" cx="1088.2" cy="137.1" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.02s" cx="424.7" cy="34.9" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="965.1" cy="20.9" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.33s" cx="861.9" cy="198.1" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.38s" cx="160.2" cy="22.9" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.53s" cx="981.9" cy="133.6" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.57s" cx="159.6" cy="91.5" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="501.4" cy="189.7" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.74s" cx="1164.9" cy="190.4" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.89s" cx="115.2" cy="185.1" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="416.2" cy="237.5" r="0.34" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.30s" cx="168.6" cy="239.4" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.11s" cx="623.3" cy="188.8" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="883.5" cy="174.6" r="0.83" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="1004.0" cy="182.2" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.22s" cx="677.7" cy="36.9" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="163.1" cy="30.7" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.19s" cx="734.3" cy="65.3" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.48s" cx="738.3" cy="70.0" r="0.64" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.18s" cx="332.0" cy="52.7" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.90s" cx="1101.9" cy="57.9" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="88.6" cy="86.5" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="1075.1" cy="147.0" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="931.0" cy="100.6" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.94s" cx="939.2" cy="47.9" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.67s" cx="783.3" cy="48.8" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="27.1" cy="77.0" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="22.9" cy="77.2" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.97s" cx="500.8" cy="99.2" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.06s" cx="991.2" cy="182.4" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="290.6" cy="218.1" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="971.1" cy="216.1" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.50s" cx="671.1" cy="45.8" r="0.49" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.85s" cx="801.3" cy="158.3" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.13s" cx="99.8" cy="23.6" r="0.80" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.59s" cx="1069.9" cy="36.7" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.52s" cx="421.7" cy="64.1" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="985.9" cy="103.9" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.78s" cx="686.0" cy="168.1" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.15s" cx="136.3" cy="195.3" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.41s" cx="342.4" cy="160.9" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.57s" cx="1010.1" cy="185.5" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.60s" cx="216.5" cy="73.2" r="0.39" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.23s" cx="426.3" cy="215.0" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="274.1" cy="150.1" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.08s" cx="129.0" cy="144.5" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.24s" cx="916.4" cy="72.9" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.59s" cx="414.5" cy="228.2" r="0.54" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.27s" cx="646.7" cy="204.7" r="0.89" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.31s" cx="644.9" cy="177.7" r="0.68" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.88s" cx="1145.9" cy="187.2" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.71s" cx="529.8" cy="70.9" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.66s" cx="843.3" cy="127.7" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.12s" cx="860.8" cy="237.7" r="0.90" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.40s" cx="326.1" cy="167.2" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.82s" cx="538.6" cy="98.6" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.41s" cx="637.7" cy="87.8" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.45s" cx="101.9" cy="57.8" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.04s" cx="600.1" cy="136.6" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.40s" cx="41.4" cy="143.1" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.84s" cx="428.0" cy="90.3" r="0.75" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="943.3" cy="21.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.62s" cx="447.9" cy="107.9" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.90s" cx="529.5" cy="146.6" r="0.88" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.93s" cx="709.8" cy="202.2" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.11s" cx="1130.8" cy="137.6" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.20s" cx="884.2" cy="102.2" r="0.69" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.85s" cx="1085.1" cy="101.1" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.68s" cx="278.3" cy="79.6" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.94s" cx="154.1" cy="66.3" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.23s" cx="500.6" cy="192.3" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.38s" cx="156.0" cy="215.8" r="0.51" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.44s" cx="567.1" cy="216.1" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="194.8" cy="129.2" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.49s" cx="1034.6" cy="146.2" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.45s" cx="577.1" cy="123.1" r="0.36" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.79s" cx="1089.3" cy="179.2" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.83s" cx="1018.6" cy="229.8" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.15s" cx="1031.3" cy="56.2" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.41s" cx="614.1" cy="148.2" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.41s" cx="183.4" cy="178.0" r="0.62" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.93s" cx="987.0" cy="226.6" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="100.0" cy="105.5" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="882.8" cy="219.1" r="0.38" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.52s" cx="1142.3" cy="215.5" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.31s" cx="549.3" cy="133.9" r="0.77" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.56s" cx="344.2" cy="236.6" r="0.31" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.83s" cx="130.2" cy="185.1" r="0.55" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.78s" cx="279.1" cy="213.0" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.14s" cx="120.1" cy="36.7" r="0.53" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.92s" cx="431.6" cy="177.7" r="0.32" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.55s" cx="645.7" cy="41.6" r="0.65" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.34s" cx="399.8" cy="202.7" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.36s" cx="143.1" cy="31.5" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.91s" cx="1143.4" cy="233.1" r="0.82" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.37s" cx="938.6" cy="187.7" r="0.58" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.99s" cx="714.8" cy="46.0" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.39s" cx="728.2" cy="157.3" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.03s" cx="31.4" cy="234.0" r="0.46" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.79s" cx="1025.4" cy="44.5" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.69s" cx="672.2" cy="153.9" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.82s" cx="732.0" cy="189.6" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.34s" cx="278.2" cy="163.7" r="0.35" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.32s" cx="311.0" cy="195.2" r="0.63" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.07s" cx="1138.0" cy="147.8" r="0.44" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.70s" cx="1012.3" cy="101.1" r="0.56" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.73s" cx="1165.2" cy="160.5" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.75s" cx="392.7" cy="124.1" r="0.73" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.06s" cx="608.8" cy="89.1" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.46s" cx="562.0" cy="158.5" r="0.47" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.77s" cx="611.7" cy="137.2" r="0.43" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.30s" cx="599.5" cy="98.2" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.51s" cx="1066.4" cy="226.4" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.21s" cx="752.7" cy="25.4" r="0.81" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.04s" cx="410.8" cy="117.1" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.48s" cx="443.4" cy="193.1" r="0.71" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.76s" cx="139.8" cy="67.8" r="0.45" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.09s" cx="762.3" cy="146.0" r="0.85" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.66s" cx="1085.3" cy="123.2" r="0.61" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.84s" cx="558.6" cy="226.1" r="0.59" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.01s" cx="430.3" cy="63.5" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.53s" cx="571.8" cy="224.0" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="55.5" cy="174.2" r="0.66" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.96s" cx="600.5" cy="27.9" r="0.57" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.51s" cx="718.2" cy="29.7" r="0.37" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.71s" cx="652.1" cy="56.2" r="0.72" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.77s" cx="1023.5" cy="162.0" r="0.78" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.26s" cx="557.6" cy="198.3" r="0.50" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.43s" cx="1024.2" cy="175.0" r="0.30" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.19s" cx="666.4" cy="229.9" r="0.67" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.63s" cx="142.0" cy="146.7" r="0.41" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.00s" cx="193.1" cy="122.0" r="0.33" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.97s" cx="769.8" cy="219.0" r="0.76" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:0.23s" cx="1027.9" cy="139.4" r="0.86" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.48s" cx="114.3" cy="174.9" r="0.40" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:2.95s" cx="645.5" cy="218.5" r="0.60" fill="#C9A24B" fill-opacity=".45"/>
<circle class="t" style="animation-delay:1.24s" cx="303" cy="115" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.00s" cx="688" cy="95" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.50s" cx="578" cy="29" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.34s" cx="1159" cy="139" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.57s" cx="114" cy="179" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.62s" cx="337" cy="148" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.41s" cx="508" cy="38" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.14s" cx="944" cy="232" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.21s" cx="731" cy="180" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.25s" cx="798" cy="175" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.95s" cx="44" cy="145" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.91s" cx="349" cy="95" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.03s" cx="43" cy="222" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.20s" cx="900" cy="85" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.39s" cx="532" cy="134" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.99s" cx="834" cy="236" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.28s" cx="914" cy="158" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.62s" cx="734" cy="72" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.38s" cx="957" cy="211" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.94s" cx="1014" cy="195" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.60s" cx="751" cy="234" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.56s" cx="206" cy="137" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:0.02s" cx="828" cy="188" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.69s" cx="916" cy="107" r="1.6" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.34s" cx="761" cy="106" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.15s" cx="840" cy="232" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.85s" cx="483" cy="73" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:2.55s" cx="475" cy="123" r="0.8" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.07s" cx="399" cy="69" r="1.2" fill="#C9A24B"/>
<circle class="t" style="animation-delay:1.33s" cx="78" cy="136" r="1.2" fill="#C9A24B"/>
<path class="f" d="M80 130H1120" stroke="#C9A24B" stroke-width="2"/>
<g class="u" style="animation-delay:0.0s">
<circle cx="150" cy="130" r="11" fill="#14110F" stroke="#C9A24B" stroke-width="3"/>
<text x="150" y="88" font-size="34" fill="#C9A24B" text-anchor="middle">2023</text>
<text x="150" y="178" font-size="22" fill="#F3EBDD" text-anchor="middle">SSIP Hackathon</text>
<text x="150" y="208" font-size="18" fill="#9B8F7C" text-anchor="middle">4th in sector</text>
</g>
<g class="u" style="animation-delay:0.3s">
<circle cx="450" cy="130" r="11" fill="#14110F" stroke="#C9A24B" stroke-width="3"/>
<text x="450" y="88" font-size="34" fill="#C9A24B" text-anchor="middle">2024</text>
<text x="450" y="178" font-size="22" fill="#F3EBDD" text-anchor="middle">Creato</text>
<text x="450" y="208" font-size="18" fill="#9B8F7C" text-anchor="middle">State Innovation Award</text>
</g>
<g class="u" style="animation-delay:0.6s">
<circle cx="750" cy="130" r="11" fill="#14110F" stroke="#C9A24B" stroke-width="3"/>
<text x="750" y="88" font-size="34" fill="#C9A24B" text-anchor="middle">2025</text>
<text x="750" y="178" font-size="22" fill="#F3EBDD" text-anchor="middle">CVMU Hackathon</text>
<text x="750" y="208" font-size="18" fill="#9B8F7C" text-anchor="middle">Top 181 teams</text>
</g>
<g class="u" style="animation-delay:0.8999999999999999s">
<circle cx="1050" cy="130" r="11" fill="#14110F" stroke="#C9A24B" stroke-width="3"/>
<text x="1050" y="88" font-size="34" fill="#C9A24B" text-anchor="middle">2026</text>
<text x="1050" y="178" font-size="22" fill="#F3EBDD" text-anchor="middle">Gujarat Gaurav</text>
<text x="1050" y="208" font-size="18" fill="#9B8F7C" text-anchor="middle">Award</text>
</g>
</svg>
~~~~
