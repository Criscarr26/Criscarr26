# Hi, I'm Cristian Carrera

**Artificial Intelligence** student at [ITLA](https://itla.edu.do)
(Instituto Tecnológico de Las Américas, Dominican Republic). I build things
people can actually use: a rental-appraisal SaaS running in production, agents
that learn to play, robots simulated before they are built, and automation that
quietly runs in my own life.

## Experience

- **AI Consultant Intern, IT Help Desk** — Banco Popular Dominicano, Technology area
  (Sep–Dec 2026). 400-hour professional internship: IT support requests handled
  through BMC Helix, and finding where AI and automation can speed up case resolution.
- **Bilingual customer support** — Concentrix (Nespresso account) and
  Teleperformance: chat and voice, KPI-driven queues, escalations.

## Main product

| Project | What it is | Tech |
|---|---|---|
| [tasador-sd](https://github.com/Criscarr26/tasador-sd) | **Rental-appraisal SaaS for Santo Domingo** — one ML model, one domain contract and synchronized clients, with shared auth, plan limits enforced in the database and CI — [live product](https://tasadorsd.vercel.app) | FastAPI, Next.js, Supabase, scikit-learn |

Around it: [real-estate-ai-platform](https://github.com/Criscarr26/real-estate-ai-platform)
(architecture, roadmap and go-to-market),
[rental-estimator-mobile](https://github.com/Criscarr26/rental-estimator-mobile)
(on-device prediction verified against the real pipeline),
[rental-listings-agent](https://github.com/Criscarr26/rental-listings-agent)
(autonomous data collection) and
[rental-price-estimator-sd](https://github.com/Criscarr26/rental-price-estimator-sd)
(the original demo it grew from).

## AI & machine learning

| Project | What it is | Tech |
|---|---|---|
| [asistente-estudio](https://github.com/Criscarr26/asistente-estudio) | **Final degree project (TIA-800):** turns class recordings and course documents into something you can search and ask — every answer cites the exact minute or page, and nothing leaves your computer | Python, faster-whisper, RAG, Streamlit |
| [docs-rag-agent](https://github.com/Criscarr26/docs-rag-agent) | Question answering over company documents on your own computer: hybrid search, an agent with tools, and answers whose citations and numbers are checked by code | Python, FastAPI, Ollama, SQLite |
| [smart-top-down](https://github.com/Criscarr26/smart-top-down) | Top-down game whose enemy is a neural network trained with genetic algorithms — plus a lab where the fitness function is editable while a real episode draws itself, sensors and all | Godot 4, GDScript |
| [transcriptor-local](https://github.com/Criscarr26/transcriptor-local) | Transcribes a two-hour recording to text **without the file ever leaving the browser** — Whisper running locally, no per-minute fees | transformers.js, Whisper |
| [federated-fraud-detection](https://github.com/Criscarr26/federated-fraud-detection) | Fraud detection trained across several simulated banks without sharing their data, with robust aggregation and experiments with clipping and noise | PyTorch, Flower |
| [wastewater-clustering-santiago](https://github.com/Criscarr26/wastewater-clustering-santiago) | K-Means vs. DBSCAN on 2018-2026 public data from Santiago's treatment plants: operating profiles and months to review | scikit-learn, pandas |
| [computer-vision-lab](https://github.com/Criscarr26/computer-vision-lab) | Filters, edge detection, contours and scene recognition | OpenCV |

## Game AI

| Project | What it is | Tech |
|---|---|---|
| [laser-chess](https://github.com/Criscarr26/laser-chess) | Lasers and mirrors strategy game with a minimax AI — [play it live](https://criscarr26.github.io/laser-chess/) | JavaScript |
| [genetic-dash](https://github.com/Criscarr26/genetic-dash) | Rhythm platformer whose bots learn the levels through genetic algorithms | Godot 4, GDScript |
| [uno-python](https://github.com/Criscarr26/uno-python) | UNO agent: minimax with alpha-beta pruning, iterative deepening and a heuristics benchmark | Python |

## Automation I actually use

These run on my own accounts and stay private, since they read personal
mail and banking notifications. Happy to walk through the code.

| Project | What it is | Tech |
|---|---|---|
| expense-summary *(private)* | Reads my banks' email notifications, classifies them and sends Telegram alerts plus weekly, monthly and yearly reports in PDF and CSV — no banking credentials required | Python, SQLite, Telegram |
| email-organizer-n8n *(private)* | Checks unread mail every 5 minutes, classifies it with Claude and acts on each category | n8n, Claude API |
| github-uploader *(private)* | Scans Documents for code projects, screens each one for sensitive data and publishes it only after explicit confirmation | Python |

## Robotics & IoT

| Project | What it is | Tech |
|---|---|---|
| [smartpower-rd](https://github.com/Criscarr26/smartpower-rd) | Electrical monitoring with automatic transfer to an inverter and remote notification, on a multitasking architecture | ESP32, FreeRTOS, C++ |
| [soccerbot-rd](https://github.com/Criscarr26/soccerbot-rd) | Low-cost RoboCupJunior soccer robot designed and validated as a digital twin — [read the deliverable](https://criscarr26.github.io/soccerbot-rd/) | Webots |
| [practicas-arduino-itla](https://github.com/Criscarr26/practicas-arduino-itla) | Eight Arduino projects, up to serial telemetry analyzed by a separate program in another language — each sketch documents what was tried and what failed | Arduino, C++ |

The rest of my repositories cover backend and data work (REST APIs, MySQL
design and query optimization), search agents (BFS, DFS, A*), ETL, recommender
systems, applied statistics and C# desktop development.

## Stack

- **Languages:** Python, JavaScript/TypeScript, C++, C#, SQL, GDScript
- **AI / ML:** PyTorch, scikit-learn, OpenCV, transformers.js, genetic algorithms, search and game algorithms (minimax, A*)
- **Backend:** FastAPI, Next.js, Supabase, MySQL, SQL Server, MongoDB
- **Embedded / IoT:** ESP32, FreeRTOS, Arduino, Webots
- **Automation:** n8n, GitHub Actions
- **Tools:** Git, Jupyter, Godot, Streamlit

## Contact

- LinkedIn: [cristian-carrera](https://www.linkedin.com/in/cristian-carrera-b3065729b)
- Email: cristiancarrera1226@gmail.com
