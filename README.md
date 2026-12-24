# Tushar Borate
 
**Full-Stack Developer · Computer Engineering Student · Pune, India**
 
I build full-stack web applications and privacy-focused systems, with side interests in distributed communication, embedded IoT and applied machine learning. Day to day I work in the MERN stack, with Supabase and MySQL for data.
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-tushar--borate-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/tushar-borate-ba7a792b6)
[![Email](https://img.shields.io/badge/Email-boratetushar46%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:boratetushar46@gmail.com)
[![Repositories](https://img.shields.io/badge/GitHub-Repositories-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/tusharborate46?tab=repositories)
 
---
 
## Experience
 
| Role | Organization | Period |
|---|---|---|
| Team Lead & Frontend Developer Intern (Remote) | CIVIME | Dec 2026 – Present |
| Data Analyst & Digital Marketing Intern (Onsite) | Brilliant Info Systems Pvt. Ltd. | Dec 2026 – Present |
 
## Education
 
**B.Tech, Computer Engineering** — Marathwada Mitra Mandal's College of Engineering (MMCOE), Pune
CGPA 8.39 · Expected graduation 2028
 
---
 
## Featured Projects
 
| Project | Description | Stack |
|---|---|---|
| [**WFH-WatchFace**](https://github.com/tusharborate46/wfh-watchface) | Privacy-first remote employee verification. Face matching runs on the employee's device; no images, video or raw biometrics leave the browser. Only an AES-256 encrypted 128-d face embedding is stored. Separate employee and manager portals. | React, Vite, Tailwind CSS, Express, Supabase (PostgreSQL), face-api.js |
| [**Resilient Offline Mesh Communication Protocol**](https://github.com/tusharborate46/Resilient-Offline-Mesh-Communication-Protocol) | Delay-tolerant Android messaging over a BLE mesh. Devices relay messages with gossip propagation and publish to a backend when any node gets internet access. Messages are signed with Ed25519 and delivery is eventually consistent. | Java, Android, BLE |
| [**F.R.I.D.A.Y.**](https://github.com/tusharborate46/BOB-AI-agent) | Voice AI assistant. A LiveKit voice pipeline (speech-to-text, Gemini 2.5 Flash, text-to-speech) calls tools exposed by a FastMCP server over SSE. | Python, LiveKit Agents, FastMCP, Gemini |
| [**TrafficSense**](https://github.com/tusharborate46/DSML_mini_project) | Streamlit dashboard that classifies hourly traffic congestion (Low to Very High) from time, weather and holiday features. Compares Decision Tree, Random Forest and Logistic Regression with a chronological train/test split. | Python, Streamlit |
| [**XGestura**](https://github.com/tusharborate46/XGestura) | Real-time hand-gesture recognition on an ESP32 with a motion sensor, built for gesture-based control of IoT devices. | C++, ESP32, IMU |
| [**CIVIME Home**](https://github.com/tusharborate46/CIVIME) | Frontend for the CIVIME marketplace homepage, built while leading the web team. | TypeScript, Vite |
 
### Architecture snapshots
 
**WFH-WatchFace — verification flow**
 
```mermaid
flowchart LR
    A["Browser<br/>face-api.js<br/>(on-device matching)"] -- "128-d embedding only" --> B["Express API<br/>JWT auth"]
    B -- "AES-256 encrypt" --> C[("Supabase<br/>PostgreSQL")]
```
 
**Offline Mesh — store-and-forward delivery**
 
```mermaid
flowchart LR
    A["Sender<br/>(offline)"] -- BLE --> B["Relay<br/>(offline)"]
    B -- BLE --> C["Gateway<br/>(online)"]
    C -- Internet --> D["Backend"]
```
 
---
 
## More Projects
 
| Project | Description | Stack |
|---|---|---|
| [Hostel Complaint Tracker & Escalation Matrix](https://github.com/tusharborate46/EDI-Hostel_Complaint_Tracker_and_Escalation_Matrix) | Complaint portal with a severity-based SLA matrix and escalation path visualization (EDI project). | HTML, CSS, JavaScript |
| [Secure Notes Portal](https://github.com/tusharborate46/PPL-Mini-Project-Encrypt-Decrypt-store-) | Web app that stores notes with AES-GCM encryption, served by Java's built-in `HttpServer` with no frameworks. | Java |
| [Anki Clone](https://github.com/tusharborate46/Anki_Clone) | Flashcard and spaced-repetition app built for a DBMS lab. | Java, Spring Boot, MySQL |
| [Student Achievement Wall of Fame](https://github.com/tusharborate46/StudentAchivement) | Web portal to record and showcase student achievements. | Node.js, MySQL, JavaScript |
| [ContentStudio](https://github.com/tusharborate46/AI-Bharat) | Content tools for blog drafts, summaries, captions and posting strategy, with a light/dark theme. | HTML, CSS, JavaScript |
| [CrisisSync](https://github.com/tusharborate46/Solution_Challenge) | Emergency response system with mobile SOS and live dashboard. | Node.js, Express, Socket.io, MongoDB, React, React Native |
 
---
 
## Tech Stack
 
<img src="https://skillicons.dev/icons?i=js,ts,react,nodejs,express,mongodb,mysql,supabase,python,java,cpp,c,git,github,postman,vscode&perline=8" alt="Technology icons" />
 
| Area | Technologies |
|---|---|
| Languages | JavaScript, TypeScript, Python, Java, C, C++ |
| Frontend | React, Vite, Tailwind CSS, HTML, CSS |
| Backend | Node.js, Express, REST APIs, JWT authentication |
| Databases | MongoDB, MySQL, PostgreSQL (Supabase) |
| ML & Data | Streamlit, classification models, data analysis |
| Embedded & Mobile | ESP32, BLE, Android |
| Tools | Git, GitHub, Postman, VS Code |
 
---
 
## Get in Touch
 
Open to internships, collaborations and discussions on full-stack and systems projects.
[LinkedIn](https://linkedin.com/in/tushar-borate-ba7a792b6) · [Email](mailto:boratetushar46@gmail.com)
 
