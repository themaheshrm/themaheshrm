<h1 align="center">Mahesh R Madiwalar</h1>

<p align="center">
  Backend &amp; Full Stack Engineer &nbsp;&middot;&nbsp; AI/ML &amp; Generative AI Builder
  <br/>
  Organizer @ GDG on Campus Dr. AIT
  <br/>
  Proudly Indian 🇮🇳 &nbsp;&middot;&nbsp; Bengaluru
</p>

<p align="center">
  <i>I write backends, train models, and occasionally argue with a state machine.. The state machine is usually right.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mahesh-r-madiwalar-9a468b345"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/themaheshrm"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="mailto:maheshrmadiwalar@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<br/>

## About

I'm an engineering student at Dr. Ambedkar Institute of Technology, Bengaluru (B.E., Electronics &amp; Communication), and I spend most of my time building backend systems and the products around them.

My work sits where backend engineering meets applied AI: REST APIs with explicit state machines and layered services, data pipelines with leakage-safe feature engineering, and LLM-powered tools that run locally through Ollama or in the cloud through Gemini. I care about systems that are correct first, explainable second and fast third, and I like documenting the design decisions behind them.

Outside my own projects, I'm the Organizer of Google Developer Group on Campus at Dr. AIT, where I previously co-led the DSA track.

```ts
const mahesh = {
  location:   "Bengaluru, India",
  proudly:    "Indian 🇮🇳",
  role:       "Organizer, GDG on Campus Dr. AIT",
  buildsWith: ["Node.js", "FastAPI", "React", "PyTorch", "Ollama"],
  thinksIn:   ["APIs", "state machines", "feature vectors"],
  currently:  "making LLMs faster on hardware that would rather they didn't",
  funFact:    "has written more README files than some people have read",
};
```

<br/>

## Focus Areas

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Backend Engineering</b><br/>
      API design, service layering, state machines, authentication, rate limiting and background job processing with Node.js, Express and FastAPI.
    </td>
    <td width="50%" valign="top">
      <b>Full Stack Development</b><br/>
      End-to-end products with React and Next.js on the front, typed APIs in the middle, and MongoDB, PostgreSQL or Supabase underneath.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>AI / Machine Learning</b><br/>
      Gradient-boosted ensembles, stylometric feature engineering, reinforcement learning for control, and computer vision with YOLOv8.
    </td>
    <td width="50%" valign="top">
      <b>Generative AI</b><br/>
      Local-first LLM applications, RAG assistants, LLM inference benchmarking, and security tooling for AI coding agents.
    </td>
  </tr>
</table>

<br/>

## Leadership

<table>
  <tr>
    <td valign="top">
      <b>Organizer</b> &nbsp;<sub>Current</sub><br/>
      <sub>Google Developer Group on Campus, Dr. AIT</sub><br/><br/>
      Organize the campus developer community. Previously DSA Co-Lead, running the Data Structures &amp; Algorithms track.
    </td>
  </tr>
</table>

<br/>

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/themaheshrm/code_guard_miniproject">CodeGuard</a></h3>
      <sub>Python &middot; FastAPI &middot; XGBoost &middot; tree-sitter &middot; React</sub>
      <p>A code integrity analyzer that answers three questions in one pass: was this code AI-generated, was it copied, and is it insecure.</p>
      <ul>
        <li>AI detection via a heuristic + XGBoost (45 stylometric features) + optional CodeBERT ensemble, with block-level attribution</li>
        <li>Plagiarism detection using k-gram winnowing and AST-subtree matching that survives renaming and reordering</li>
        <li>50 CWE / OWASP-tagged static rules across Python, Java, C, C++ and JavaScript; 67 backend tests</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/themaheshrm/slopeCheck">Slopcheck Agent</a></h3>
      <sub>TypeScript &middot; Node.js &middot; pnpm monorepo &middot; GitHub Actions</sub>
      <p>Supply-chain security for AI-assisted development: flags hallucinated, typosquatted and suspicious npm packages before they are installed.</p>
      <ul>
        <li>Layered detectors for package age, download activity, repository metadata, name similarity and known hallucination datasets</li>
        <li>Explainable risk scoring with a per-detector breakdown and deterministic JSON output for CI</li>
        <li>Packages for a CLI, GitHub Action, MCP server and agent integrations</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/themaheshrm/carryMate">CarryMate</a></h3>
      <sub>TypeScript &middot; Express &middot; MongoDB &middot; Next.js &middot; Razorpay</sub>
      <p>A peer-to-peer delivery marketplace that matches small parcels with travelers already making the same trip.</p>
      <ul>
        <li>Geospatial matching engine weighting route, date, capacity, pickup proximity and reputation</li>
        <li>Server-enforced 14-state delivery state machine with a full audit trail</li>
        <li>Two-stage hashed, expiring OTP handoffs, signature-verified payments and an admin review queue</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/themaheshrm/cloudeForge">CloudForge DevOps</a></h3>
      <sub>FastAPI &middot; Next.js &middot; PostgreSQL &middot; Redis &middot; Terraform &middot; AWS</sub>
      <p>Scans a GitHub repository, detects its stack and generates the infrastructure needed to ship it.</p>
      <ul>
        <li>Generates Dockerfiles, docker-compose, GitHub Actions pipelines and Terraform for AWS</li>
        <li>Monaco-based dashboard for reviewing generated configuration</li>
        <li>Documented architecture, DevSecOps risk analysis and cloud cost optimization</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/themaheshrm/gridMind-">GridMind AI</a></h3>
      <sub>Python &middot; FastAPI &middot; Flask &middot; YOLOv8 &middot; SUMO &middot; MongoDB</sub>
      <p>A smart-city traffic command center modelled on five real Bengaluru junctions.</p>
      <ul>
        <li>Deep Q-Learning signal controller trained on SUMO traffic simulations</li>
        <li>YOLOv8 emergency-vehicle detection that triggers green corridors; LSTM congestion forecasts</li>
        <li>Microservice architecture with WebSocket telemetry and a RAG traffic assistant</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/themaheshrm/quantLens">QuantLens</a></h3>
      <sub>Python &middot; PyTorch &middot; Transformers &middot; bitsandbytes</sub>
      <p>A reproducible benchmarking lab for LLM inference: how quantization, batching and KV caching trade off speed, memory and quality.</p>
      <ul>
        <li>Config-driven experiment matrix measuring throughput, latency, VRAM and GPU utilization</li>
        <li>Synchronized CUDA timing and graceful handling of out-of-memory runs</li>
        <li>Quality measured as perplexity on Wikitext-2</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| [Scraper](https://github.com/themaheshrm/Scrapper) | Curated educational search engine for engineering students that filters out SEO spam | Next.js, FastAPI, PostgreSQL, Redis, Meilisearch, Celery, Playwright |
| [VoltForge-AI](https://github.com/themaheshrm/VoltForge-AI) | Test-bench anomaly detection and parameter regression for the CPRI PowerNext-AI screening round | XGBoost, LightGBM, CatBoost, scikit-learn |
| [SETU](https://github.com/themaheshrm/setu_bfb) | Multilingual conversational portal for discovering government schemes and checking eligibility | TypeScript, SSE, Web Speech API |
| [ExamSphere](https://github.com/themaheshrm/ExamSphere) | Online examination system with per-student shuffled papers and role-based admin management | React, Supabase, Edge Functions |
| [AgriGuru](https://github.com/themaheshrm/krishiX1) | Farming assistant with vision-based crop disease diagnosis and weather-aware advice | React, Express, Ollama (LLaVA, Mistral), Gemini, Firebase |
| [RakhtSetu](https://github.com/themaheshrm/raktha_setu) | Blood donation platform with donor matching and an emergency request dashboard | React, TypeScript, Express, MongoDB, JWT |
| [SentriX](https://github.com/themaheshrm/SentriX) | Chrome extension that classifies WhatsApp Web messages for cyberbullying using a local LLM | JavaScript, Node.js, Ollama |
| [Vijnana Lab](https://github.com/themaheshrm/vijnanalab_by_supra) | Virtual science laboratory with interactive simulators and an AI tutor (team project) | React, TypeScript, Vite, Gemini API |

</details>

<br/>

## Technical Skills

<table>
  <tr>
    <td width="22%"><b>Languages</b></td>
    <td>Java, Python, TypeScript, JavaScript, C, C++, SQL</td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td>Node.js, Express, FastAPI, Flask, REST APIs, WebSockets, JWT, Celery</td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td>React, Next.js, Vite, Tailwind CSS</td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td>MongoDB, PostgreSQL, MySQL, Redis, SQLite, Supabase, Firebase</td>
  </tr>
  <tr>
    <td><b>AI / ML</b></td>
    <td>PyTorch, scikit-learn, XGBoost, LightGBM, CatBoost, Hugging Face Transformers, YOLOv8, pandas, NumPy</td>
  </tr>
  <tr>
    <td><b>Generative AI</b></td>
    <td>Gemini API, Ollama, Mistral, LLaVA, RAG, LLM quantization (bitsandbytes)</td>
  </tr>
  <tr>
    <td><b>DevOps &amp; Tools</b></td>
    <td>Docker, Docker Compose, GitHub Actions, Terraform, AWS, Git, Postman</td>
  </tr>
</table>

<br/>

## GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=themaheshrm&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=github_dark&bg_color=0d1117&hide_title=false" />
    <img height="170" src="https://github-readme-stats.vercel.app/api?username=themaheshrm&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=default" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=themaheshrm&layout=compact&langs_count=8&hide_border=true&theme=github_dark&bg_color=0d1117" />
    <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=themaheshrm&layout=compact&langs_count=8&hide_border=true&theme=default" alt="Top languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=themaheshrm&hide_border=true&theme=github-dark-blue&background=0d1117" />
    <img src="https://streak-stats.demolab.com/?user=themaheshrm&hide_border=true&theme=default" alt="Contribution streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=themaheshrm&hide_border=true&bg_color=0d1117&color=c9d1d9&line=58a6ff&point=c9d1d9&area=true&area_color=58a6ff" />
    <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=themaheshrm&hide_border=true&bg_color=ffffff&color=24292f&line=0969da&point=24292f&area=true&area_color=0969da" alt="Contribution activity graph" />
  </picture>
</p>

<br/>

## Currently Learning

- **System design**: scalable backend architecture, caching, queues and service boundaries
- **Data structures &amp; algorithms**: daily practice in Java, tracked in [java_dsa_by-mahi](https://github.com/themaheshrm/java_dsa_by-mahi) and [LeetcodeByMahesh](https://github.com/themaheshrm/LeetcodeByMahesh)
- **LLM systems**: inference optimization, retrieval pipelines and running models efficiently on limited hardware
- **Cloud &amp; DevOps**: infrastructure as code on AWS and production-grade CI/CD

## Goals

- Ship backend services that hold up under real users, not just demos
- Contribute to open-source developer tooling, especially around AI safety in the software supply chain
- Grow the developer community on campus and help more students prepare for engineering roles

<br/>

## Connect

<p>
  <a href="https://www.linkedin.com/in/mahesh-r-madiwalar-9a468b345">LinkedIn</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/themaheshrm">GitHub</a> &nbsp;&middot;&nbsp;
  <a href="mailto:maheshrmadiwalar@gmail.com">maheshrmadiwalar@gmail.com</a>
</p>

<p>Happy to talk about backend systems, full stack products and applied AI.</p>

<br/>

<p align="center">
  <sub>Thanks for scrolling this far. The commit history is where the real story is.</sub>
</p>
