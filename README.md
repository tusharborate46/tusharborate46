<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D0221,45:7C3AED,100:00F7FF&height=200&section=header&text=TUSHAR%20BORATE&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Player%20One%20%7C%20Full-Stack%20Developer&descSize=18&descAlignY=58" alt="Tushar Borate - Player One, Full-Stack Developer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2800&pause=1000&color=7C3AED&center=true&vCenter=true&width=640&height=40&lines=Press+START+to+explore+my+quests;12+quests+logged+%7C+4+boss+battles;Player+One+is+looking+for+a+team" alt="Press START to explore my quests" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-7C3AED?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/tushar-borate-ba7a792b6)
[![Email](https://img.shields.io/badge/EMAIL_ME-FF00C8?style=for-the-badge&logo=gmail&logoColor=white)](mailto:boratetushar46@gmail.com)
[![Repositories](https://img.shields.io/badge/ALL_REPOS-00B8D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tusharborate46?tab=repositories)

</div>

---

## Character Sheet

| | |
|---|---|
| **Player** | Tushar Borate · Pune, India |
| **Class** | Full-Stack Developer (MERN) |
| **Guild** | MMCOE Pune · B.Tech Computer Engineering · CGPA 8.39 · Class of 2028 |
| **Active roles** | Team Lead & Frontend Developer Intern @ CIVIME (remote) · Data Analyst & Digital Marketing Intern @ Brilliant Info Systems (onsite) · both since Dec 2026 |
| **In progress** | CIVIME marketplace frontend · WFH-WatchFace |
| **Training** | Computer Networks |
| **Looking for group** | Collaborations · Hackathons · Internships |

---

## Quest Log

> **How to read it.** Tier is my pick: flagship projects are **boss battles**, the rest are **main** or **side quests**.
> **Stack depth** counts how many of 7 layers a quest touches: Web, API, DB, Mobile, Embedded, ML/AI, Security.

### Boss Battles

<table>
<tr>
<td width="50%" valign="top">

### [WFH-WatchFace](https://github.com/tusharborate46/wfh-watchface)
![BOSS BATTLE](https://img.shields.io/badge/BOSS_BATTLE-FF8000?style=flat-square) ![Stack depth](https://img.shields.io/badge/STACK_DEPTH-5%2F7-7C3AED?style=flat-square)

`▰▰▰▰▰▱▱`

**Objective:** Verify remote employees without ever collecting their faces.
**Mechanic:** Matching runs in the browser with face-api.js. Only an AES-256 encrypted 128-d embedding is stored. Separate employee and manager portals.
**Skills unlocked:** `on-device ML` `AES-256` `JWT auth`
**Loot:** React · Vite · Tailwind · Express · Supabase
**Last played:** Dec 2026

</td>
<td width="50%" valign="top">

### [Offline Mesh Protocol](https://github.com/tusharborate46/Resilient-Offline-Mesh-Communication-Protocol)
![BOSS BATTLE](https://img.shields.io/badge/BOSS_BATTLE-FF8000?style=flat-square) ![Stack depth](https://img.shields.io/badge/STACK_DEPTH-3%2F7-7C3AED?style=flat-square)

`▰▰▰▱▱▱▱`

**Objective:** Deliver messages with zero connectivity.
**Mechanic:** Phones gossip Ed25519-signed messages over BLE. The first node to catch signal uplinks them to the backend. Eventually consistent delivery.
**Skills unlocked:** `delay-tolerant networking` `Ed25519` `gossip routing`
**Loot:** Java · Android · BLE
**Last played:** Apr 2026

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [F.R.I.D.A.Y.](https://github.com/tusharborate46/BOB-AI-agent)
![BOSS BATTLE](https://img.shields.io/badge/BOSS_BATTLE-FF8000?style=flat-square) ![Stack depth](https://img.shields.io/badge/STACK_DEPTH-2%2F7-7C3AED?style=flat-square)

`▰▰▱▱▱▱▱`

**Objective:** Talk to an assistant that actually does things.
**Mechanic:** A LiveKit voice pipeline (speech-to-text, Gemini 2.5 Flash, text-to-speech) calls tools served by a FastMCP server over SSE.
**Skills unlocked:** `MCP` `LLM tool calling` `voice pipelines`
**Loot:** Python · LiveKit · FastMCP · Gemini
**Last played:** Jun 2026

</td>
<td width="50%" valign="top">

### [XGestura](https://github.com/tusharborate46/XGestura)
![BOSS BATTLE](https://img.shields.io/badge/BOSS_BATTLE-FF8000?style=flat-square) ![Stack depth](https://img.shields.io/badge/STACK_DEPTH-2%2F7-7C3AED?style=flat-square)

`▰▰▱▱▱▱▱`

**Objective:** Control devices with a wave of the hand.
**Mechanic:** An ESP32 with a motion sensor classifies hand gestures in real time to drive IoT devices.
**Skills unlocked:** `embedded C++` `sensor data` `real-time classification`
**Loot:** C++ · ESP32 · IMU
**Last played:** Apr 2026

</td>
</tr>
</table>

<details>
<summary><b>Boss mechanics: how the offline mesh delivers a message</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#7C3AED','actorTextColor':'#ffffff','actorBorder':'#FF00C8','signalColor':'#00B8D9','signalTextColor':'#8B949E','noteBkgColor':'#0D0221','noteTextColor':'#ffffff','noteBorderColor':'#7C3AED'}}}%%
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
<summary><b>Boss mechanics: how WFH-WatchFace keeps biometrics private</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#7C3AED','actorTextColor':'#ffffff','actorBorder':'#FF00C8','signalColor':'#00B8D9','signalTextColor':'#8B949E','noteBkgColor':'#0D0221','noteTextColor':'#ffffff','noteBorderColor':'#7C3AED'}}}%%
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

### Main Quests

![MAIN QUEST](https://img.shields.io/badge/MAIN_QUEST-A335EE?style=flat-square)

| Quest | Objective | Loot | Stack depth | Last played |
|---|---|---|---|:-:|
| [**CrisisSync**](https://github.com/tusharborate46/Solution_Challenge) | Get an SOS to responders fast. Mobile SOS with GPS feeds a live dashboard over Socket.io. | Node.js · Express · Socket.io · MongoDB · React · React Native | `▰▰▰▰▱▱▱` 4/7 | Mar 2026 |
| [**TrafficSense**](https://github.com/tusharborate46/DSML_mini_project) | Predict how bad the traffic will be. Three models compared on a chronological split so the future never leaks into training. | Python · Streamlit | `▰▰▱▱▱▱▱` 2/7 | Oct 2026 |
| [**CIVIME Home**](https://github.com/tusharborate46/CIVIME) | Build the front door of a marketplace, while leading the web team. | TypeScript · Vite | `▰▱▱▱▱▱▱` 1/7 | Dec 2026 |
| [**Secure Notes Portal**](https://github.com/tusharborate46/PPL-Mini-Project-Encrypt-Decrypt-store-) | Keep secrets actually secret. AES-GCM on a server built with Java's own `HttpServer`, zero frameworks. | Java | `▰▰▰▱▱▱▱` 3/7 | Apr 2026 |
| [**Hostel Complaint Tracker**](https://github.com/tusharborate46/EDI-Hostel_Complaint_Tracker_and_Escalation_Matrix) | Make complaints impossible to ignore. Severity-based SLA matrix with a visible escalation path. | HTML · CSS · JavaScript | `▰▱▱▱▱▱▱` 1/7 | Sep 2026 |

### Side Quests

![SIDE QUEST](https://img.shields.io/badge/SIDE_QUEST-0070DD?style=flat-square)

| Quest | Objective | Loot | Stack depth | Last played |
|---|---|---|---|:-:|
| [**Anki Clone**](https://github.com/tusharborate46/Anki_Clone) | Make cards stick. Spaced repetition built for a DBMS lab. | Java · Spring Boot · MySQL | `▰▰▰▱▱▱▱` 3/7 | Apr 2026 |
| [**Wall of Fame**](https://github.com/tusharborate46/StudentAchivement) | Give students their moment. A portal to record and showcase achievements. | Node.js · MySQL · JavaScript | `▰▰▰▱▱▱▱` 3/7 | Mar 2026 |
| [**ContentStudio**](https://github.com/tusharborate46/AI-Bharat) | Kill the blank page. Drafts, summaries, captions and a strategy planner in one UI. | HTML · CSS · JavaScript | `▰▱▱▱▱▱▱` 1/7 | Jan 2026 |

---

## Inventory

**Languages** ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

**Frontend** ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Backend & Data** ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

**Gear & Tools** ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---

## Player Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=tusharborate46&show_icons=true&hide_border=true&bg_color=0D0221&title_color=00F7FF&text_color=C9D1D9&icon_color=FF00C8" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tusharborate46&layout=compact&langs_count=8&hide_border=true&bg_color=0D0221&title_color=00F7FF&text_color=C9D1D9" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=tusharborate46&hide_border=true&background=0D0221&stroke=7C3AED&ring=FF00C8&fire=FF6B35&currStreakNum=ffffff&currStreakLabel=FF00C8&sideNums=00F7FF&sideLabels=00F7FF&dates=AAAAAA" alt="Contribution streak" />

<img width="100%" src="https://raw.githubusercontent.com/tusharborate46/tusharborate46/output/github-contribution-grid-snake-dark.svg" alt="Snake eating my contributions" />

<br/>

**[Press START to team up → boratetushar46@gmail.com](mailto:boratetushar46@gmail.com)**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00F7FF,45:7C3AED,100:0D0221&height=120&section=footer" alt="" />

</div>
