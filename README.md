<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D0221,40:7C3AED,75:FF00C8,100:00F7FF&height=240&section=header&text=TUSHAR%20BORATE&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=I%20build%20systems%20that%20work%20when%20the%20cloud%20doesn%27t&descSize=19&descAlignY=60" alt="Tushar Borate - I build systems that work when the cloud doesn't" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=1500&pause=500&color=00FF9C&background=0D1117&multiline=true&repeat=true&width=720&height=260&lines=%24+whoami;%3E+Tushar+Borate+%7C+Full-Stack+Developer;%24+cat+focus.txt;%3E+privacy+%7C+offline-first+%7C+embedded+%7C+ML;%24+git+log+--recent;%3E+CIVIME+frontend+%2B+WFH-WatchFace;%24+status+--collab;%3E+OPEN.+Send+me+your+craziest+idea." alt="Terminal: Tushar Borate, Full-Stack Developer. Focus: privacy, offline-first, embedded, ML. Open to collaboration." />

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-7C3AED?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/tushar-borate-ba7a792b6)
[![Email](https://img.shields.io/badge/EMAIL_ME-FF00C8?style=for-the-badge&logo=gmail&logoColor=white)](mailto:boratetushar46@gmail.com)
[![Repositories](https://img.shields.io/badge/ALL_REPOS-00B8D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tusharborate46?tab=repositories)

</div>

---

## Problems I like solving

<table>
<tr>
<td width="25%" align="center" valign="top">

### 👁️
**Face verification<br/>without the cloud**

Matching runs in the browser. Only an encrypted embedding is ever stored.

[`WFH-WatchFace`](https://github.com/tusharborate46/wfh-watchface)

</td>
<td width="25%" align="center" valign="top">

### 📡
**Messaging<br/>without internet**

Phones relay signed messages over BLE until one gets online.

[`Offline Mesh`](https://github.com/tusharborate46/Resilient-Offline-Mesh-Communication-Protocol)

</td>
<td width="25%" align="center" valign="top">

### 🖐️
**Control<br/>without a keyboard**

An ESP32 reads hand gestures in real time to drive IoT devices.

[`XGestura`](https://github.com/tusharborate46/XGestura)

</td>
<td width="25%" align="center" valign="top">

### 🎙️
**An assistant<br/>you just talk to**

A voice agent that calls real tools through an MCP server.

[`F.R.I.D.A.Y.`](https://github.com/tusharborate46/BOB-AI-agent)

</td>
</tr>
</table>

---

## Now

```ts
const tushar = {
  role: "Full-Stack Developer (MERN)",
  education: "B.Tech Computer Engineering @ MMCOE, Pune · CGPA 8.39 · 2028",
  experience: [
    "Team Lead & Frontend Developer Intern @ CIVIME (remote)",
    "Data Analyst & Digital Marketing Intern @ Brilliant Info Systems (onsite)",
  ],
  building: ["CIVIME marketplace frontend", "WFH-WatchFace"],
  learning: ["Computer Networks"],
  openTo: ["Collaborations", "Hackathons", "Internships"],
};
```

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### [WFH-WatchFace](https://github.com/tusharborate46/wfh-watchface)
Privacy-first remote employee verification. Face matching runs on the employee's device, so no images, video or raw biometrics leave the browser. Only an AES-256 encrypted 128-d embedding is stored. Separate employee and manager portals.

`React` `Vite` `Tailwind` `Express` `Supabase` `face-api.js`

</td>
<td width="50%" valign="top">

### [Offline Mesh Communication Protocol](https://github.com/tusharborate46/Resilient-Offline-Mesh-Communication-Protocol)
Delay-tolerant Android messaging over a BLE mesh. Devices relay by gossip propagation and publish to a backend once any node reaches the internet. Ed25519-signed messages, eventually consistent delivery.

`Java` `Android` `BLE` `Ed25519`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [F.R.I.D.A.Y. Voice Agent](https://github.com/tusharborate46/BOB-AI-agent)
A LiveKit voice pipeline (speech-to-text, Gemini 2.5 Flash, text-to-speech) that calls tools exposed by a FastMCP server over SSE.

`Python` `LiveKit` `FastMCP` `Gemini`

</td>
<td width="50%" valign="top">

### [TrafficSense](https://github.com/tusharborate46/DSML_mini_project)
Streamlit dashboard that classifies hourly traffic congestion (Low to Very High) from time, weather and holiday features. Compares Decision Tree, Random Forest and Logistic Regression with a chronological split.

`Python` `Streamlit` `ML`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [XGestura](https://github.com/tusharborate46/XGestura)
Real-time hand-gesture recognition on an ESP32 with a motion sensor, built for gesture-based control of IoT devices.

`C++` `ESP32` `IMU`

</td>
<td width="50%" valign="top">

### [CIVIME Home](https://github.com/tusharborate46/CIVIME)
Frontend for the CIVIME marketplace homepage, built while leading the web team.

`TypeScript` `Vite`

</td>
</tr>
</table>

<details>
<summary><b>▶ How the offline mesh delivers a message</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant S as Sender (offline)
    participant R as Relay (offline)
    participant G as Gateway (online)
    participant B as Backend
    S->>R: Signed message over BLE
    Note over R: Verify signature, drop duplicates, store
    R->>G: Gossip relay over BLE
    G->>B: Publish once internet is available
```

</details>

<details>
<summary><b>▶ How WFH-WatchFace keeps biometrics private</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant E as Employee browser
    participant A as Express API
    participant D as Supabase
    Note over E: face-api.js runs locally, frames never leave the device
    E->>E: Camera frame to 128-d embedding
    E->>A: Embedding only (JWT auth)
    A->>A: AES-256 encrypt
    A->>D: Store encrypted embedding
```

</details>

<details>
<summary><b>▶ More projects</b></summary>

<br/>

| Project | Description | Stack |
|---|---|---|
| [Hostel Complaint Tracker](https://github.com/tusharborate46/EDI-Hostel_Complaint_Tracker_and_Escalation_Matrix) | Complaint portal with a severity-based SLA matrix and escalation path visualization (EDI project). | HTML, CSS, JavaScript |
| [Secure Notes Portal](https://github.com/tusharborate46/PPL-Mini-Project-Encrypt-Decrypt-store-) | Notes stored with AES-GCM encryption, served by Java's built-in `HttpServer` with no frameworks. | Java |
| [Anki Clone](https://github.com/tusharborate46/Anki_Clone) | Flashcard and spaced-repetition app built for a DBMS lab. | Java, Spring Boot, MySQL |
| [Student Achievement Wall of Fame](https://github.com/tusharborate46/StudentAchivement) | Web portal to record and showcase student achievements. | Node.js, MySQL, JavaScript |
| [ContentStudio](https://github.com/tusharborate46/AI-Bharat) | Blog drafts, summaries, captions and posting strategy, with light/dark theme. | HTML, CSS, JavaScript |
| [CrisisSync](https://github.com/tusharborate46/Solution_Challenge) | Emergency response system with mobile SOS and a live dashboard. | Node.js, Express, Socket.io, MongoDB, React, React Native |

</details>

---

## Build Log

```mermaid
timeline
    title Shipping, month by month
    2024 : Phone Directory in C
    2025 : C++ practicals
    Q1 2026 : ContentStudio : Fake Certificate Detector : Student Achievement Wall of Fame : CrisisSync
    Apr 2026 : Offline Mesh Protocol : XGestura : Anki Clone : Secure Notes Portal
    Jun 2026 : F.R.I.D.A.Y. voice agent
    Aug to Oct 2026 : Hostel Complaint Tracker : TrafficSense
    Dec 2026 : CIVIME team lead : Brilliant Info Systems : WFH-WatchFace and CIVIME frontend
```

---

## Loadout

<div align="center">

<img src="https://skillicons.dev/icons?i=js,ts,react,nodejs,express,mongodb,mysql,postgres,supabase,tailwind,vite,html,css&theme=dark&perline=13" alt="JavaScript, TypeScript, React, Node.js, Express, MongoDB, MySQL, PostgreSQL, Supabase, Tailwind, Vite, HTML, CSS" />

<img src="https://skillicons.dev/icons?i=python,java,cpp,c,androidstudio,arduino,git,github,postman,vscode&theme=dark&perline=10" alt="Python, Java, C++, C, Android Studio, Arduino, Git, GitHub, Postman, VS Code" />

</div>

---

## Power Level

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=tusharborate46&show_icons=true&hide_border=true&bg_color=0D0221&title_color=00F7FF&text_color=C9D1D9&icon_color=FF00C8" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tusharborate46&layout=compact&langs_count=8&hide_border=true&bg_color=0D0221&title_color=00F7FF&text_color=C9D1D9" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=tusharborate46&hide_border=true&background=0D0221&stroke=7C3AED&ring=FF00C8&fire=FF6B35&currStreakNum=ffffff&currStreakLabel=FF00C8&sideNums=00F7FF&sideLabels=00F7FF&dates=AAAAAA" alt="Contribution streak" />

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=tusharborate46&bg_color=0D0221&color=00F7FF&line=FF00C8&point=ffffff&area=true&area_color=7C3AED&hide_border=true" alt="Contribution activity graph" />

<img width="100%" src="https://raw.githubusercontent.com/tusharborate46/tusharborate46/output/github-contribution-grid-snake-dark.svg" alt="Snake eating my contributions" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2500&pause=1000&color=00FF9C&center=true&vCenter=true&width=700&height=50&lines=Got+an+idea%3F+Let's+build+it;Hardware%2C+networks%2C+or+web.+I'm+in." alt="Got an idea? Let's build it." />

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00F7FF,35:FF00C8,70:7C3AED,100:0D0221&height=140&section=footer" alt="" />

</div>
</div>
 
<div align="center">
 
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:0E7490,100:38BDF8&height=120&section=footer" alt="" />
 
</div>
 
