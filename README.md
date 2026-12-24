# Tushar Borate

**Full-Stack Developer · Computer Engineering Student · Pune, India**

I build systems that keep working when the usual assumptions fail: no cloud, no internet, no keyboard. Day to day I work in the MERN stack with Supabase and MySQL, and I spend the rest of my time on privacy, offline networking, embedded IoT and applied ML.

[LinkedIn](https://linkedin.com/in/tushar-borate-ba7a792b6) · [Email](mailto:boratetushar46@gmail.com) · [All repositories](https://github.com/tusharborate46?tab=repositories)

---

## At a Glance

| | |
|---|---|
| **Role** | Full-Stack Developer (MERN) |
| **Education** | B.Tech Computer Engineering, MMCOE Pune · CGPA 8.39 · 2028 |
| **Experience** | Team Lead & Frontend Developer Intern, CIVIME (remote), Dec 2026 – Present |
| | Data Analyst & Digital Marketing Intern, Brilliant Info Systems Pvt. Ltd. (onsite), Dec 2026 – Present |
| **Building** | CIVIME marketplace frontend · WFH-WatchFace |
| **Learning** | Computer Networks |
| **Open to** | Collaborations · Hackathons · Internships |

---

## Project Registry

Every project starts from a constraint. The table lists what each one runs without, and how.

| # | Project | Runs without | How it works | Stack | Updated |
|:-:|---|---|---|---|---|
| 01 | [**WFH-WatchFace**](https://github.com/tusharborate46/wfh-watchface) | the cloud seeing your face | Face matching runs in the browser with face-api.js. Only an AES-256 encrypted 128-d embedding is stored. Separate employee and manager portals. | React, Vite, Tailwind, Express, Supabase | Dec 2026 |
| 02 | [**Offline Mesh Protocol**](https://github.com/tusharborate46/Resilient-Offline-Mesh-Communication-Protocol) | internet | Phones relay Ed25519-signed messages over BLE by gossip. Any node that gets signal uplinks them to the backend. Delivery is eventually consistent. | Java, Android, BLE | Apr 2026 |
| 03 | [**XGestura**](https://github.com/tusharborate46/XGestura) | a keyboard | An ESP32 with a motion sensor classifies hand gestures in real time to control IoT devices. | C++, ESP32, IMU | Apr 2026 |
| 04 | [**F.R.I.D.A.Y.**](https://github.com/tusharborate46/BOB-AI-agent) | typing | A LiveKit voice pipeline (speech-to-text, Gemini 2.5 Flash, text-to-speech) that calls tools from a FastMCP server over SSE. | Python, LiveKit, FastMCP | Jun 2026 |
| 05 | [**TrafficSense**](https://github.com/tusharborate46/DSML_mini_project) | guesswork | Classifies hourly congestion from Low to Very High. Compares Decision Tree, Random Forest and Logistic Regression on a chronological split. | Python, Streamlit | Oct 2026 |
| 06 | [**CrisisSync**](https://github.com/tusharborate46/Solution_Challenge) | delay | Mobile SOS with GPS feeds a live responder dashboard over Socket.io. | Node.js, Express, Socket.io, MongoDB, React, React Native | Mar 2026 |
| 07 | [**Secure Notes Portal**](https://github.com/tusharborate46/PPL-Mini-Project-Encrypt-Decrypt-store-) | plaintext | AES-GCM encrypted notes served by Java's built-in `HttpServer`, with zero frameworks. | Java | Apr 2026 |
| 08 | [**Hostel Complaint Tracker**](https://github.com/tusharborate46/EDI-Hostel_Complaint_Tracker_and_Escalation_Matrix) | ignored complaints | A severity-based SLA matrix with a visible escalation path (EDI project). | HTML, CSS, JavaScript | Sep 2026 |
| 09 | [**CIVIME Home**](https://github.com/tusharborate46/CIVIME) | a weak first impression | Frontend for the CIVIME marketplace homepage, built while leading the web team. | TypeScript, Vite | Dec 2026 |
| 10 | [**Anki Clone**](https://github.com/tusharborate46/Anki_Clone) | forgetting | Flashcards with spaced repetition, built for a DBMS lab. | Java, Spring Boot, MySQL | Apr 2026 |
| 11 | [**Wall of Fame**](https://github.com/tusharborate46/StudentAchivement) | unsung wins | A web portal to record and showcase student achievements. | Node.js, MySQL, JavaScript | Mar 2026 |
| 12 | [**ContentStudio**](https://github.com/tusharborate46/AI-Bharat) | a blank page | Blog drafts, summaries, captions and a posting-strategy planner. | HTML, CSS, JavaScript | Jan 2026 |

<details>
<summary><b>How the offline mesh delivers a message</b></summary>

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
<summary><b>How WFH-WatchFace keeps biometrics private</b></summary>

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

---

## Tech Stack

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

## Contact

Open to collaborations and projects that need a full-stack developer who also likes hardware and networks.

[LinkedIn](https://linkedin.com/in/tushar-borate-ba7a792b6) · [Email](mailto:boratetushar46@gmail.com)
