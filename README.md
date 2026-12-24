<div align="center">
 
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:0E7490,100:38BDF8&height=230&section=header&text=Tushar%20Borate&fontSize=58&fontColor=F8FAFC&fontAlignY=38&desc=Full-Stack%20Developer%20%7C%20Systems%20%7C%20Applied%20ML&descSize=18&descAlignY=58" alt="Tushar Borate - Full-Stack Developer" />
 
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1200&color=38BDF8&center=true&vCenter=true&width=720&height=40&lines=MERN+stack+web+applications;Privacy-first+systems+and+secure+design;Offline-first+mesh+networking;Embedded+IoT+and+applied+machine+learning" alt="MERN web apps, privacy-first systems, offline-first networking, embedded IoT and applied ML" />
 
<br/>
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/tushar-borate-ba7a792b6)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:boratetushar46@gmail.com)
[![Repositories](https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tusharborate46?tab=repositories)
 
</div>
 
---
 
## About
 
```ts
const tushar = {
  role: "Full-Stack Developer",
  education: "B.Tech Computer Engineering @ MMCOE, Pune (2028)",
  focus: ["Web apps", "Privacy-first systems", "Offline-first networking", "Embedded IoT", "Applied ML"],
  experience: [
    "Team Lead & Frontend Developer Intern @ CIVIME",
    "Data Analyst & Digital Marketing Intern @ Brilliant Info Systems",
  ],
  building: ["CIVIME marketplace frontend", "WFH-WatchFace"],
  learning: ["Computer Networks"],
  openTo: ["Collaborations", "Hackathons", "Internships"],
};
```
 
## Experience & Education
 
| | Role | Organization | Period |
|---|---|---|---|
| **Work** | Team Lead & Frontend Developer Intern (Remote) | CIVIME | Dec 2026 – Present |
| **Work** | Data Analyst & Digital Marketing Intern (Onsite) | Brilliant Info Systems Pvt. Ltd. | Dec 2026 – Present |
| **Education** | B.Tech, Computer Engineering · CGPA 8.39 | Marathwada Mitra Mandal's College of Engineering, Pune | 2024 – 2028 |
 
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
Delay-tolerant Android messaging over a BLE mesh. Devices relay messages by gossip propagation and publish to a backend as soon as any node gets internet. Ed25519-signed messages, eventually consistent delivery.
 
`Java` `Android` `BLE` `Ed25519`
 
</td>
</tr>
<tr>
<td width="50%" valign="top">
 
### [F.R.I.D.A.Y. Voice Agent](https://github.com/tusharborate46/BOB-AI-agent)
Voice AI assistant. A LiveKit pipeline (speech-to-text, Gemini 2.5 Flash, text-to-speech) calls tools exposed by a FastMCP server over SSE.
 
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
 
### Architecture
 
```mermaid
flowchart LR
    classDef n fill:#0F172A,stroke:#38BDF8,color:#E2E8F0
    A["Browser<br/>face-api.js<br/>on-device matching"]:::n -- "128-d embedding only" --> B["Express API<br/>JWT auth"]:::n
    B -- "AES-256 encrypt" --> C[("Supabase<br/>PostgreSQL")]:::n
```
 
```mermaid
flowchart LR
    classDef n fill:#0F172A,stroke:#38BDF8,color:#E2E8F0
    A["Sender<br/>offline"]:::n -- BLE --> B["Relay<br/>offline"]:::n
    B -- BLE --> C["Gateway<br/>online"]:::n
    C -- Internet --> D["Backend"]:::n
```
 
<details>
<summary><b>More projects</b></summary>
 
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
 
## Tech Stack
 
**Languages**
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
 
**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
 
**Backend & Databases**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
 
**Tools & Platforms**
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
 
---
 
## GitHub Analytics
 
<div align="center">
 
<img height="170" src="https://github-readme-stats.vercel.app/api?username=tusharborate46&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tusharborate46&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Top languages" />
 
<img src="https://streak-stats.demolab.com/?user=tusharborate46&theme=tokyonight&hide_border=true" alt="Contribution streak" />
 
<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=tusharborate46&theme=tokyo-night&hide_border=true&area=true" alt="Contribution activity graph" />
 
</div>
 
<div align="center">
 
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:0E7490,100:38BDF8&height=120&section=footer" alt="" />
 
</div>
 
