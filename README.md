```text
 _____ _   _ ____  _   _    _    ____
|_   _| | | / ___|| | | |  / \  |  _ \
  | | | | | \___ \| |_| | / _ \ | |_) |
  | | | |_| |___) |  _  |/ ___ \|  _ <
  |_|  \___/|____/|_| |_/_/   \_\_| \_\
```

**Tushar Borate · Full-Stack Developer · Computer Engineering Student · Pune, India**

I build systems that keep working when the usual assumptions fail: no cloud, no internet, no keyboard. MERN stack by day, with Supabase and MySQL for data. Privacy, offline networking, embedded IoT and applied ML the rest of the time.

[LinkedIn](https://linkedin.com/in/tushar-borate-ba7a792b6) · [Email](mailto:boratetushar46@gmail.com) · [All repositories](https://github.com/tusharborate46?tab=repositories)

---

## Status

```text
$ whoami
tushar_borate

$ cat status.txt
role        Full-Stack Developer (MERN)
education   B.Tech Computer Engineering, MMCOE Pune, CGPA 8.39, class of 2028
working     Team Lead & Frontend Developer Intern @ CIVIME (remote), since Dec 2026
working     Data Analyst & Digital Marketing Intern @ Brilliant Info Systems, since Dec 2026
building    CIVIME marketplace frontend, WFH-WatchFace
learning    Computer Networks
open_to     collaborations, hackathons, internships
```

---

## Projects

### The map

```text
projects/
├── privacy-and-security/
│   ├── wfh-watchface            face matching never leaves the browser
│   └── secure-notes-portal      AES-GCM on a zero-framework Java server
├── offline-and-realtime/
│   ├── offline-mesh-protocol    BLE gossip, signed messages, gateway uplink
│   └── crisissync               SOS with GPS to a live responder dashboard
├── embedded-and-iot/
│   └── xgestura                 ESP32 gesture control
├── ai-and-ml/
│   ├── friday                   voice agent that calls real tools over MCP
│   └── trafficsense             congestion classifier, 3 models compared
└── web-apps/
    ├── civime-home              marketplace homepage frontend
    ├── hostel-complaint-tracker severity-based SLA and escalation matrix
    ├── anki-clone               spaced-repetition flashcards
    ├── wall-of-fame             student achievement portal
    └── contentstudio            drafts, summaries, captions, strategy
```

### Mission board

| # | Codename | Mission | The twist | Loadout | Last ping |
|:-:|---|---|---|---|:-:|
| 01 | [**WFH-WatchFace**](https://github.com/tusharborate46/wfh-watchface) | Verify remote employees without collecting their faces | Matching runs in the browser with face-api.js. Only an AES-256 encrypted 128-d vector is stored | React · Vite · Tailwind · Express · Supabase | Dec 2026 |
| 02 | [**Offline Mesh Protocol**](https://github.com/tusharborate46/Resilient-Offline-Mesh-Communication-Protocol) | Deliver messages with zero connectivity | Phones gossip Ed25519-signed messages over BLE. The first node to catch signal uplinks them | Java · Android · BLE | Apr 2026 |
| 03 | [**XGestura**](https://github.com/tusharborate46/XGestura) | Control devices with a wave of the hand | An ESP32 and a motion sensor classify gestures in real time | C++ · ESP32 · IMU | Apr 2026 |
| 04 | [**F.R.I.D.A.Y.**](https://github.com/tusharborate46/BOB-AI-agent) | Talk to an assistant that actually does things | Speech-to-text, Gemini 2.5 Flash and text-to-speech, with tools served by a FastMCP server over SSE | Python · LiveKit · FastMCP | Jun 2026 |
| 05 | [**TrafficSense**](https://github.com/tusharborate46/DSML_mini_project) | Predict how bad the traffic will be | Low to Very High classifier. Three models compared on a chronological split so the future never leaks into training | Python · Streamlit | Oct 2026 |
| 06 | [**CrisisSync**](https://github.com/tusharborate46/Solution_Challenge) | Get an SOS to responders fast | Mobile SOS with GPS feeds a live dashboard over Socket.io | Node.js · Express · Socket.io · MongoDB · React · React Native | Mar 2026 |
| 07 | [**Secure Notes Portal**](https://github.com/tusharborate46/PPL-Mini-Project-Encrypt-Decrypt-store-) | Keep secrets actually secret | AES-GCM encryption on a server built with Java's own `HttpServer` and zero frameworks | Java | Apr 2026 |
| 08 | [**Hostel Complaint Tracker**](https://github.com/tusharborate46/EDI-Hostel_Complaint_Tracker_and_Escalation_Matrix) | Make complaints impossible to ignore | A severity-based SLA matrix with a visible escalation path | HTML · CSS · JavaScript | Sep 2026 |
| 09 | [**CIVIME Home**](https://github.com/tusharborate46/CIVIME) | Build the front door of a marketplace | Shipped while leading the web team | TypeScript · Vite | Dec 2026 |
| 10 | [**Anki Clone**](https://github.com/tusharborate46/Anki_Clone) | Make cards stick | Spaced repetition on Spring Boot and MySQL, built for a DBMS lab | Java · Spring Boot · MySQL | Apr 2026 |
| 11 | [**Wall of Fame**](https://github.com/tusharborate46/StudentAchivement) | Give students their moment | A portal to record and showcase achievements | Node.js · MySQL · JavaScript | Mar 2026 |
| 12 | [**ContentStudio**](https://github.com/tusharborate46/AI-Bharat) | Kill the blank page | Blog drafts, summaries, captions and a strategy planner in one UI | HTML · CSS · JavaScript | Jan 2026 |

### Layer coverage

Which layers of the stack each project touches. `●` means it does, `·` means it doesn't.

| Project | Web | API | DB | Mobile | Embedded | ML / AI | Security | Layers |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| WFH-WatchFace | ● | ● | ● | · | · | ● | ● | ▰▰▰▰▰▱▱ |
| CrisisSync | ● | ● | ● | ● | · | · | · | ▰▰▰▰▱▱▱ |
| Offline Mesh | · | ● | · | ● | · | · | ● | ▰▰▰▱▱▱▱ |
| Secure Notes | ● | ● | · | · | · | · | ● | ▰▰▰▱▱▱▱ |
| Anki Clone | ● | ● | ● | · | · | · | · | ▰▰▰▱▱▱▱ |
| Wall of Fame | ● | ● | ● | · | · | · | · | ▰▰▰▱▱▱▱ |
| XGestura | · | · | · | · | ● | ● | · | ▰▰▱▱▱▱▱ |
| F.R.I.D.A.Y. | · | ● | · | · | · | ● | · | ▰▰▱▱▱▱▱ |
| TrafficSense | ● | · | · | · | · | ● | · | ▰▰▱▱▱▱▱ |
| Hostel Tracker | ● | · | · | · | · | · | · | ▰▱▱▱▱▱▱ |
| CIVIME Home | ● | · | · | · | · | · | · | ▰▱▱▱▱▱▱ |
| ContentStudio | ● | · | · | · | · | · | · | ▰▱▱▱▱▱▱ |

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

## Stack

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

```text
$ ./contact --collab
status: OPEN
send me your craziest idea -> boratetushar46@gmail.com
```
