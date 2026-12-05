<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:000000,55:1E0B3A,100:6D28D9&text=SYED%20JUNAID%20K&fontSize=50&fontColor=FFFFFF&fontAlignY=36&desc=ARACHNO-SAPIEN&descAlignY=57&descSize=16&animation=fadeIn" />

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=800&color=A78BFA&center=true&vCenter=true&width=720&lines=Information+Science+%26+Engineering+%40+DSATM;Desktop+apps+%7C+AI+tooling+%7C+Full-stack;Building+A.I.D.P+and+Job+Copilot;Business+ops+%40+Vulcan+Racing" alt="Typing intro" />

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Site-6D28D9?style=for-the-badge&logo=githubpages&logoColor=white)](https://arachno-sapien.github.io/Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-syed--junaid--k-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/syed-junaid-k/)
[![Email](https://img.shields.io/badge/Email-Contact_Me-18181B?style=for-the-badge&logo=gmail&logoColor=A78BFA)](mailto:syed.junaid0604@gmail.com)
[![A.I.D.P](https://img.shields.io/badge/A.I.D.P-Download-18181B?style=for-the-badge&logo=tauri&logoColor=FFC131)](https://simfoni-1vl.pages.dev/)

</div>

---

## `01 // WHOAMI`

```text
NAME        Syed Junaid Khalander
STUDYING    B.E. Information Science & Engineering, DSATM, Bengaluru
BUILDING    A.I.D.P (desktop AI workspace)  ·  Job Copilot (Chrome extension)
TEAM        Vulcan Racing, Formula Student  ·  head of business operations
NEXT        Formula Bharat 2027
```

Most of what I build sits where AI models meet tools people already use: a desktop app for coding with cloud and local models, a browser extension that checks job applications against your resume, a ledger that reads receipts for you. I do a lot of hackathons too, which is where the satellite terrain, ocean data and skill-verification projects below came from.

---

## `02 // FEATURED BUILDS`

<table>
<tr>
<td width="50%" valign="top">

### [A.I.D.P](https://github.com/Arachno-Sapien/A.I.D.P)
**AI Integrated Development Platform**

A desktop app for chatting and coding with AI models from one window. Bring your own API keys for cloud providers or run local models through Ollama. No server, no account.

- Coding workspace where AI edits show up as diffs and every command needs your approval
- Keys stored in the system keychain, MCP tools, built-in terminal, signed updates
- v0.1 release candidates out for Windows, macOS and Linux

`Rust` `Tauri 2` `React 19` `TypeScript`

[Website](https://simfoni-1vl.pages.dev/) · [Site source](https://github.com/Arachno-Sapien/simfoni)

</td>
<td width="50%" valign="top">

### [Job Copilot](https://github.com/Arachno-Sapien/JoIn-Copilot)
**Chrome extension for internship and job hunting**

Turns your resume into a structured profile, ranks postings from Greenhouse, Lever and Adzuna against it, and drafts answers to application questions.

- Splits every drafted answer into claims and flags anything your resume doesn't back up
- Fills forms, tracks applications, warns about scam postings and prompt-injection text
- Runs on the AI provider you pick, including local Ollama. MIT licensed, in development

`TypeScript` `Python` `Chrome MV3` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [FundVault](https://github.com/Arachno-Sapien/FundVault)
**Multi-tenant fund and ledger management**

Each organisation connects its own Postgres database, so there is no shared tenant table and no server-wide API keys.

- Owner / Admin / Member / Viewer roles, expiring join codes, approval flow for large transactions
- Receipts go to the org's own S3 bucket and AI pulls the details out of them
- Grew out of my earlier [single-tenant version](https://github.com/Arachno-Sapien/Fund-Management-System)

`Django REST` `Next.js` `PostgreSQL` `S3` `Docker`

</td>
<td width="50%" valign="top">

### [SkilledIN](https://github.com/Arachno-Sapien/SkilledIN)
**Voice-first skill passports for blue-collar workers**

Built with Team Adversity at wHACKiest 2026. Electricians and plumbers prove a skill with a short live video task that AI checks step by step, and contractors hire verified workers nearby by speaking.

- Every screen speaks, in English, Hindi and Kannada
- Each finished job can add a customer stamp with stars and a voice note

`TypeScript` `ElevenLabs` `AWS Lambda` `DynamoDB` `Bedrock`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Bloc-Chat](https://github.com/Arachno-Sapien/Bloc-Chat)
**Peer-to-peer LAN messenger**

Two machines on the same network find each other, swap keys and talk directly. No server, no internet.

- RSA-2048 key exchange, AES-256-GCM for text, voice and video
- Message history chained by SHA-256, so any edit to it is detectable
- Live call diagnostics: bitrate, latency, packet loss

`Python` `PyQt6` `SQLite`

</td>
<td width="50%" valign="top">

### [Depth Wizard](https://depth-wizard-weld.vercel.app)
**Satellite image to 3D terrain (SIH 2026, ISRO problem statement)**

Takes one optical satellite image and produces a metric 3D terrain model. Depth Anything V2 estimates elevation, calibrated against reference DEMs.

- Three.js viewer with flood and landslide analysis on top of the terrain

`PyTorch` `FastAPI` `Three.js`

[Live demo](https://depth-wizard-weld.vercel.app) · source is private

</td>
</tr>
</table>

---

## `03 // MORE PROJECTS`

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [Samudhra Drishti](https://samudhra-drishti.vercel.app) | 3D scene of the northern Indian Ocean for INCOIS, with temperature, salinity and current fields plus real Argo float, glider and mooring profiles. Source is private | `Three.js` `JavaScript` |
| [Waste Vision System](https://github.com/Arachno-Sapien/Waste-bin-Detection-Capacity-Measurement) | Finds bins in an image, video or RTSP feed and reports how full they are, from EMPTY to FULL | `YOLO11` `YOLOE` `OpenCV` `Streamlit` |
| [RetailOps AI](https://github.com/Arachno-Sapien/RetailOps-AI) | Weekly per-store operations digest from POS, staffing and returns data, with every AI claim checked against the computed numbers | `Python` `Gemini` `Pydantic` `pytest` |
| [URL Auditor](https://github.com/Arachno-Sapien/URL-Auditor) | Paste a URL, get status, response time, SEO and accessibility checks. [Live demo](https://url-auditor-kli9.onrender.com) | `Python` `Flask` |
| [PG Life](https://github.com/Arachno-Sapien/PGLife) | Student PG accommodation finder with city search, filters and a shortlist dashboard | `PHP` `MySQL` `React` |
| [DS Simulation Visualizer](https://github.com/Arachno-Sapien/Data-Structure-Simulation-Visualizer) | Step-by-step animations of stacks, queues, linked lists and binary trees for beginners | `PHP` `JavaScript` `CSS` |
| [AdaptiControl](https://github.com/Arachno-Sapien/AdaptiControl) | Computer control for users with disabilities through hand gestures and voice commands | `Python` `MediaPipe` `OpenCV` |
| [Real-time Video Transmission](https://github.com/Arachno-Sapien/Python-Project) | Streams webcam or phone video between devices on the same Wi-Fi | `Python` `OpenCV` |
| [ELYSIUM](https://github.com/Arachno-Sapien/ELYSIUM) | Algae-based air purifier prototype using *Chlorella vulgaris*, built for ₹2,040 | `Hardware` `Research` |
| [REACTive Portfolio](https://github.com/Arachno-Sapien/REACTive-Portfolio) | Animated portfolio with a 3D certificate stack. [Live](https://syedjunaid-portfolio.pages.dev/) | `React 19` `TypeScript` `GSAP` |
| [Portfolio](https://github.com/Arachno-Sapien/Portfolio) | My main portfolio site, plain HTML/CSS/JS on GitHub Pages. [Live](https://arachno-sapien.github.io/Portfolio/) | `HTML` `CSS` `JavaScript` |
| [BigbClone](https://github.com/Arachno-Sapien/BigbClone) | Small FastAPI backend and HTML page from a college workshop | `FastAPI` `HTML` |
| [CyberTrace](https://github.com/sagr12004/cybertrace) | Collaborator | |

<div align="center">

[![All repositories](https://img.shields.io/badge/VIEW_ALL_REPOSITORIES-6D28D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Arachno-Sapien?tab=repositories)

</div>

---

## `04 // STACK`

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=rust,ts,js,python,php&theme=dark" />

**Frontend**

<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite,threejs&theme=dark" />

**Backend & data**

<img src="https://skillicons.dev/icons?i=nodejs,django,fastapi,flask,postgres,mysql&theme=dark" />

**AI & vision**

<img src="https://skillicons.dev/icons?i=pytorch,opencv&theme=dark" />

**Infra & tools**

<img src="https://skillicons.dev/icons?i=tauri,docker,aws,cloudflare,vercel,githubactions,git&theme=dark" />

</div>

---

## `05 // ACTIVITY`

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Arachno-Sapien&bg_color=0D1117&color=A78BFA&line=6D28D9&point=FFFFFF&area=true&hide_border=true&custom_title=CONTRIBUTIONS" alt="Contribution graph" />

</div>

---

<div align="center">

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-6D28D9?style=for-the-badge&logo=githubpages&logoColor=white)](https://arachno-sapien.github.io/Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-18181B?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/syed-junaid-k/)
[![Email](https://img.shields.io/badge/EMAIL-6D28D9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:syed.junaid0604@gmail.com)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:6D28D9,45:1E0B3A,100:000000" />

</div>
