# AI/ML Project Playbook v2: 18 New Projects

Nov 9, 2026 · @clouded

18 fresh projects, each solving a real problem and slotted into the v2 plan's weeks. None of them reuse CashScope, the file organizer, the  work or the PC cleanup, so you can resume those on your own.

## How to use this playbook

These are the first projects you write yourself. The point is to build recall, so how you build matters more than what you ship.

**No-vibe-coding rules**

- **You type every line.** No pasting AI-generated code into these repos. Copying from official docs is fine if you can explain each line.
- **30 min alone first,** then ask Claude for hints and the reasoning, never full code.
- **Explain before you commit:** if you can't explain a function out loud, don't commit it.
- **Stuck 45 min →** `STUCK.md`, next task.

**Every project has 3 levels**

1. **MVP:** works end to end, ugly is fine.
2. **Rebuild:** delete the core file and write it again from memory. This is the step that turns recognition into recall.
3. **Wow (optional):** the extra that makes it resume-worthy.

**Each project lists:** the real problem, the quiz gaps it fixes, build steps, what to learn in order, tools, and a **Done when** check with numbers. **Plus (from 5 Dec):** a concept list (8-12 concepts) written before the project starts, and a gate on only those concepts at the end: see [[Concept Gate System]]. Learning links are written from memory and not individually verified; if one breaks, search the name.

**Shipping checklist (every project):** README (problem, demo GIF, approach, results with numbers, how to run, lessons), no secrets or personal data in Git, one LinkedIn post, one line in `LOG.md`.

## The ladder

Same weeks and skills as the v2 plan, with new projects. Some reuse earlier work: P2's Hinglish word list seeds P10's dataset, and P5's Docker + CI setup is the template for every later deploy.

| #   | Weeks        | Project                               | Real problem it solves                                                                     | Gaps fixed                         | Main skills                                                |
| --- | ------------ | ------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------- | ---------------------------------------------------------- |
| P0  | 1-3          | **LabKeeper**                         | Updates my phone about server stats                                                        | Linux, Git, Docker                 | Permissions, SSH, cron, volumes, Compose                   |
| P1  | 4-5, 7       | **KartLog**                           | Track go-kart lap times and leaderboards across friends and tracks                         | JS, SQL joins, HTTP                | Schema design, REST, JWT, 401 vs 403                       |
| P2  | 8-11         | **Hinglish autocomplete + spell-fix** | Typing Hinglish search terms that no keyboard handles well                                 | DSA, Python                        | Tries, edit distance (DP), heaps, hashing                  |
| P3  | 13-15        | **ScamShield**                        | Spot scam/spam SMS and WhatsApp forwards                                                   | Python, SQL                        | Probability, Naive Bayes from scratch, logistic regression |
| P4  | 16-17, 19    | **Game recommender**                  | "What should our group play next?" from Steam data                                         | DSA (top-k)                        | Cosine similarity, SVD, PCA from scratch                   |
| P5  | 20-23        | **Fair rent checker**                 | Is this flat overpriced for its area and size?                                             | Docker, Git CI                     | Regression, trees, XGBoost, optimizers by hand, MLflow     |
| P6  | 25-27        | **AQI forecaster + alerts**           | Know tomorrow's air quality and get warned before bad days                                 | SQL windows                        | Time series, anomaly detection, clustering                 |
| P7  | 28-29, 31    | **Devanagari + digit reader**         | Read handwritten Hindi digits/letters on forms                                             | C/memory basics                    | Backprop, MLPs, PyTorch                                    |
| P8  | 32-35        | **Match-stats reader**                | Pull agents, scores and K/D from your Valorant/CS end screens                              | Linux (CUDA, GPU in Docker)        | CNNs, transfer learning, OCR                               |
| P9  | 37-40        | **Mini-GPT**                          | A text model trained on your chats or a public-domain book                                 | Pure depth                         | Transformers from scratch, tokenization                    |
| P10 | 41, 43       | **Stream-chat toxicity filter**       | Flag toxic Hinglish chat for small Indian streamers                                        | Git (HF Hub)                       | Fine-tuning multilingual BERT, evaluation                  |
| P11 | 44-45        | **Skin/sprite generator**             | Generate Minecraft skins or pixel sprites                                                  | None                               | VAE, GAN, tiny diffusion                                   |
| P12 | 46-47        | **Kart racing AI**                    | A\* racing line + an RL kart that learns a 2D track                                        | DSA (graphs)                       | A\*, MDPs, Q-learning, simple physics                      |
| P13 | 49-53, 55-57 | **Local business booking bot**        | Appointments and reminders for a clinic, salon or coaching centre, plus no-show prediction | JS, SQL, HTTP at scale             | Real users, requirements, maintenance                      |
| P14 | 58-59, 61    | **Scheme & notice assistant**         | Ask questions about government scheme or exam-notice PDFs, with citations                  | None                               | Embeddings, RAG, evals, LoRA (wow)                         |
| P15 | 62-64        | **Job-hunt agent**                    | Finds roles and drafts tailored applications for your approval                             | HTTP (APIs, auth)                  | Tool calling, own agent loop, LangGraph                    |
| P16 | 65, 67       | **Cricket stats chatbot**             | Ask IPL questions in plain English, answered from real ball-by-ball data                   | SQL (text-to-SQL, read-only roles) | Guardrails, prompt-injection tests, monitoring             |
| P17 | 68-71, 73    | **Capstone**                          | Your own product with real users (3 starter ideas below)                                   | All                                | Product, deploy, users                                     |

## Pre-season + Foundations (Weeks 1-7)

### P0 LabKeeper · Weeks 1-3 · 9-29 Nov 2026

**Problem:**  a small toolkit that looks after the home server: it backs up the Obsidian LiveSync data to the 1 TB HDD, checks the server's health and sends a summary to the iPhone every night.

**Fixes:** Linux 0/3, Git 0/3, Docker 0/3 (chmod, git pull, volumes).

**Build (MVP)**

1. Week 1, Linux: create a `squad` user with no sudo, SSH key login only, disable password login, UFW firewall open only for SSH and the game port. Mount the 1 TB HDD at `/mnt/backup` via fstab (use the UUID).
2. Week 1: a bash script that tars the world folder into `/mnt/backup` with a date in the name, deletes copies older than 7 days, and runs nightly by cron.
3. Week 2, Git: repo `squadserver` with the scripts. Work on branches, open PRs to yourself, and cause one merge conflict on purpose and fix it.
4. Week 3, Docker: `compose.yaml` with the Minecraft server + Uptime Kuma. World data in a named volume. Prove it: `docker compose down`, `up`, world still there.
5. Week 3: Uptime Kuma pings a Discord webhook when the server goes down.

**Rebuild:** delete `compose.yaml` and the backup script, write both again from memory.

**Wow:** a restore script that brings back any day's backup in one command, tested on a real restore.

**Learn in order:** [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) levels 0-12 → [Missing Semester](https://missing.csail.mit.edu/) lectures 1, 2, 5 → [Learn Git Branching](https://learngitbranching.js.org/) (Main + Remote) → [Docker get started](https://docs.docker.com/get-started/) + the Compose and volumes pages.

**Tools:** your server (Ubuntu 24.04 + Docker), Tailscale, GitHub, Discord.

**Done when:** you can explain `chmod 755`, what `git pull` does (fetch + merge), and named volume vs bind mount without notes; a restore from backup has worked once.

### P1 KartLog · Weeks 4-5 and 7 · 30 Nov - 27 Dec 2026

**Problem:** after go-karting, lap times live in screenshots and memories. KartLog stores laps per driver and track and shows leaderboards and personal bests.

**Fixes:** JS 1/3 (types, scope), SQL joins, HTTP 0/1 (status codes, 401 vs 403).

**Build (MVP)**

1. Week 4, SQL: Postgres tables `drivers`, `tracks`, `sessions`, `laps`. Write 10 queries by hand: best lap per driver per track (JOIN + GROUP BY), drivers with no laps (LEFT JOIN), improvement over time.
2. Week 5, HTTP: a REST API (Node/Express or FastAPI). Endpoints for laps and leaderboards. Login with JWT. Two roles: `driver` adds own laps, `admin` edits anyone's. Return 401 when not logged in, 403 when logged in but not allowed.
3. Week 7, JS: plain HTML + JS frontend (no framework): login form, add-lap form, leaderboard table, a chart of your lap times. Use `fetch` with async/await.
4. Docker Compose (API + Postgres), deployed on the server, reachable over Tailscale.

**Rebuild:** the auth middleware and the leaderboard query, from memory.

**Wow:** sector times and a "consistency score" (standard deviation of your laps), or a share link for one session.

**Learn in order:** [SQLBolt](https://sqlbolt.com/) → [PostgreSQL Exercises](https://pgexercises.com/) (joins, aggregates) → [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) (methods, status codes, CORS) → [javascript.info](https://javascript.info/) part 1 (types, closures, async).

**Tools:** Postgres in Docker, VS Code REST Client or Bruno, browser devtools (Network tab).

**Done when:** you can write a 3-table join without notes, explain 401 vs 403 and `typeof null`, and 3 friends have logged laps.

## Term 1: Math + classical ML (Weeks 8-27)

### P2 Hinglish autocomplete + spell-fix · Weeks 8-11 · 28 Dec 2026 - 24 Jan 2027

**Problem:** people type "kaise ho", "kese ho" and "kaisay ho" for the same thing. Search boxes and keyboards handle this badly.

**Fixes:** DSA 0/3, Python recall. This is your DSA project.

**Build (MVP)**

1. Build a word-frequency list from a public Hinglish dataset (Hugging Face or Kaggle) or your own chat export (kept local, never committed).
2. A **trie** from scratch: insert, prefix search. Return the top 5 completions by frequency using a **heap**.
3. Spell-fix: **edit distance** (dynamic programming) from scratch, then speed it up by only checking words within distance 2.
4. Spelling variants: a **hash map** from a normalized key (drop vowels, collapse repeats) to all spellings.
5. FastAPI endpoint `/suggest?q=` + a tiny HTML search box that updates as you type.

**Rebuild:** trie + edit distance from memory, with unit tests (pytest).

**Wow:** benchmark: time per query for 10k vs 100k words, plotted, with Big-O explained in the README.

**Learn in order:** NeetCode videos on tries, heaps and 1-D/2-D DP → Python docs for `heapq` and `collections` → pytest getting-started → 3Blue1Brown *Essence of Linear Algebra* 1-6 alongside (for P4).

**Tools:** Python, pytest, FastAPI.

**Done when:** 20+ unit tests pass, a query returns in under 50 ms, and you can draw a trie and the edit-distance table on paper.

### P3 ScamShield · Weeks 13-15 · 1-21 Feb 2027

**Problem:** fake KYC, lottery, "electricity will be cut" and job-offer SMS hit everyone in India, especially parents.

**Fixes:** Python, SQL. Main skill: probability.

**Build (MVP)**

1. Data: UCI SMS Spam Collection + 200 Indian scam/normal messages you label yourself (from your phone and family's, personal details removed).
2. Text cleaning, bag-of-words and TF-IDF by hand, then with scikit-learn.
3. **Naive Bayes from scratch** (with Laplace smoothing), compared to scikit-learn's.
4. Logistic regression; compare precision and recall. A missed scam costs more than a false alarm, so tune the threshold for recall.
5. Gradio app on Hugging Face Spaces: paste a message → scam score + the words that pushed it.

**Rebuild:** Naive Bayes from memory.

**Wow:** Hindi/Hinglish support, or a share-sheet shortcut on your iPhone that sends a message to the API.

**Learn in order:** Seeing Theory (chapters 1-3) → StatQuest: Bayes' theorem, Naive Bayes, logistic regression, precision/recall → Andrew Ng ML Specialization course 1 → scikit-learn pipelines docs.

**Tools:** pandas, scikit-learn, Gradio, Hugging Face Spaces.

**Done when:** recall ≥ 95% on your Indian test set, and you can derive Bayes' rule on paper.

### P4 Game recommender · Weeks 16-17 and 19 · 22 Feb - 21 Mar 2027

**Problem:** your group wastes the first hour of game night picking a game. Input everyone's favourites, get a shortlist you'll all like.

**Fixes:** DSA (top-k). Main skill: linear algebra.

**Build (MVP)**

1. Steam games + reviews dataset from Kaggle. Build a user × game matrix.
2. Content-based: tags/genres → vectors → **cosine similarity** (NumPy, from scratch).
3. Collaborative: **SVD** of the user-game matrix (NumPy), predict missing ratings.
4. Group mode: combine several players' vectors, return the top 10 with a heap.
5. Streamlit app.

**Rebuild:** cosine similarity and **PCA from scratch** (via eigenvectors); plot games on a 2-D map.

**Wow:** the 2-D game map is interactive (Plotly): hover to see names, see clusters like "co-op survival".

**Learn in order:** MIT 18.06 lectures on projections, eigenvalues and SVD → *Mathematics for ML* ch. 2-4 → StatQuest PCA → Google's free recommendation-systems course.

**Tools:** NumPy, pandas, Streamlit, Plotly.

**Done when:** your SVD matches NumPy's to 1e-6, and your friends agree with 3 of the top 5 picks.

### P5 Fair rent checker · Weeks 20-23 · 22 Mar - 18 Apr 2027

**Problem:** students and new jobbers can't tell if a flat's rent is fair for its area, size and furnishing.

**Fixes:** Docker, Git (CI). Main skills: regression, optimization, MLOps basics.

**Build (MVP)**

1. Data: Kaggle's India house-rent dataset; optionally add 50 listings from your city by hand.
2. Linear regression with **gradient descent written by hand**, then SGD, momentum and Adam. Plot the loss curves side by side.
3. Decision tree, random forest, XGBoost. Cross-validation; compare MAE in rupees.
4. Track every run in MLflow.
5. FastAPI `/predict` in Docker on your server. GitHub Actions runs tests and builds the image on every push.

**Rebuild:** the GD/Adam optimizer from memory.

**Wow:** SHAP explanation per prediction ("₹3,000 more because furnished"), and a verdict: fair / high / steal.

**Learn in order:** 3Blue1Brown calculus 1-4 → *Mathematics for ML* ch. 5 and 7 → ISLP ch. 3, 6, 8 → StatQuest XGBoost → MLflow quickstart → GitHub Actions quickstart.

**Tools:** scikit-learn, XGBoost, MLflow, FastAPI, Docker, GitHub Actions.

**Done when:** your best model beats a "median rent of the area" baseline by 20%+ MAE, and CI is green.

### P6 AQI forecaster + alerts · Weeks 25-27 · 26 Apr - 16 May 2027

**Problem:** bad air days hit Indian cities hard. Know tomorrow's AQI and get a warning the evening before.

**Fixes:** SQL (window functions). Main skills: time series, anomaly detection, clustering.

**Build (MVP)**

1. Data: Kaggle's "Air Quality Data in India" (CPCB) into Postgres. Rolling averages with SQL window functions.
2. Baselines first: "same as yesterday" and "same day last week".
3. Forecast next-day AQI: lag features + XGBoost, then compare with a simple ARIMA. Time-based train/test split, no shuffling.
4. Anomalies: flag unusual spikes (z-score, then Isolation Forest).
5. Cluster days (k-means) into types like "winter smog" and "post-rain clean".
6. Daily cron on the server pulls live data (CPCB or OpenAQ) and sends a Discord/Telegram alert when tomorrow looks bad.

**Rebuild:** k-means from scratch.

**Wow:** do one live Kaggle competition alongside; write up what you learned.

**Learn in order:** ISLP ch. 10 and 12 → Kaggle Learn *Time Series* → StatQuest k-means → Postgres docs on window functions.

**Tools:** Postgres, pandas, statsmodels, XGBoost, Telegram/Discord bot.

**Done when (Term 1 gate):** the forecast beats both baselines on unseen months, and the alert has run for 7 days straight.

## Term 2: Deep learning (Weeks 28-47)

### P7 Devanagari + digit reader · Weeks 28-29 and 31 · 17 May - 13 Jun 2027

**Problem:** many Indian forms and registers are handwritten in Hindi. Reading characters is step one of digitizing them.

**Fixes:** C/memory basics (how tensors sit in memory: shape, strides). Main skill: backprop.

**Build (MVP)**

1. Follow Karpathy and write **micrograd** yourself: a scalar autograd engine + a tiny MLP.
2. Train your MLP on MNIST digits with your own engine (slow is fine).
3. Rebuild in PyTorch: MLP, then a small CNN, on the Devanagari Handwritten Character dataset (UCI, 46 classes).
4. Drawing canvas app (Gradio): draw a letter, see the prediction and top-3.

**Rebuild:** micrograd's `backward()` from memory.

**Wow:** read a whole handwritten Hindi number (multiple digits), or a confusion matrix showing which letters it mixes up and why.

**Learn in order:** Karpathy *Zero to Hero* 1-3 → PyTorch "Learn the basics" tutorial → d2l.ai ch. 5 and 7 → CS231n notes on backprop.

**Tools:** Python, PyTorch, Gradio, your RTX 5060 Ti.

**Done when:** ≥ 95% test accuracy on Devanagari, and you can derive the gradient of a 2-layer MLP on paper.

### P8 Match-stats reader · Weeks 32-35 · 14 Jun - 11 Jul 2027

**Problem:** you can't easily track your own performance across Valorant/CS matches. Screenshot the end screen, get a stats row in a database.

**Fixes:** Linux (NVIDIA drivers, CUDA inside Docker). Main skills: CNNs, transfer learning, OCR.

**Build (MVP)**

1. Collect 300+ of **your own** end-of-match screenshots. Works offline on images only; never read game memory or run alongside the game (anti-cheat).
2. Crop regions (agent icons, scoreboard rows) with fixed coordinates per resolution.
3. Agent/weapon icon classifier: a small CNN from scratch, then **transfer learning** (ResNet/EfficientNet) on the 5060 Ti.
4. OCR the numbers (EasyOCR or Tesseract), validate them (kills can't be negative, rows must add up).
5. Save to Postgres; a Streamlit page with your trends per agent and map.
6. Run training inside a CUDA Docker container on the server's GTX 1650 too.

**Rebuild:** the training loop (dataloader, loss, optimizer, eval) from memory.

**Wow:** works on different screen resolutions, or detects the map from the loading screen.

**Learn in order:** fast.ai lessons 1-5 → CS231n notes on CNNs and transfer learning → PyTorch transfer-learning tutorial → NVIDIA Container Toolkit docs.

**Tools:** PyTorch, torchvision, EasyOCR, Docker + NVIDIA Container Toolkit, Label Studio for labelling.

**Done when:** ≥ 95% icon accuracy and ≥ 98% of numbers read correctly on 50 unseen screenshots.

### P9 Mini-GPT · Weeks 37-40 · 19 Jul - 15 Aug 2027

**Problem:** understand LLMs by building one. Train a small character/word-level GPT on your WhatsApp group exports (local only) or a public-domain book.

**Fixes:** pure depth.

**Build (MVP)**

1. Bigram model → MLP language model (Karpathy).
2. Self-attention, multi-head attention, feed-forward, residuals, layer norm.
3. Full mini-GPT; train on the 5060 Ti; sample text.
4. Your own BPE tokenizer, compared with character-level.

**Rebuild (Term 2 gate):** write a Transformer block from memory, run it, compare shapes with PyTorch's.

**Wow:** a write-up on how loss changes with model size, data size and context length (with plots).

**Learn in order:** Karpathy *Zero to Hero* 4-6 → "Let's build GPT" → "Let's build the GPT tokenizer" → *The Illustrated Transformer* (Jay Alammar).

**Tools:** PyTorch, W&B for tracking runs.

**Done when:** the Transformer block works from memory, and samples clearly beat the bigram model.

### P10 Stream-chat toxicity filter · Weeks 41 and 43 · 16 Aug - 5 Sep 2027

**Problem:** small Indian gaming streamers get toxic Hinglish chat that English-only filters miss.

**Fixes:** Git (Hugging Face Hub: model cards, versions). Main skill: fine-tuning.

**Build (MVP)**

1. Data: a public Hinglish offensive-language dataset (e.g. HASOC) + 300 chat lines you label. Reuse P2's spelling normalizer.
2. Baseline: TF-IDF + logistic regression.
3. Fine-tune a multilingual model (MuRIL, mBERT or XLM-R) with Hugging Face `Trainer`.
4. Evaluate per class (toxic, abusive, normal) with F1; read 30 mistakes and write down patterns.
5. Push to the HF Hub with a model card; demo on HF Spaces.

**Rebuild:** the fine-tuning script from memory.

**Wow:** a Twitch/YouTube chat bot that flags messages live for a friend's stream.

**Learn in order:** Hugging Face LLM course ch. 1-3 → CS224n lectures on pretraining and fine-tuning → HF model-card guide.

**Tools:** Hugging Face Transformers, Datasets, Spaces.

**Done when:** macro-F1 beats the TF-IDF baseline by 10+ points.

### P11 Skin/sprite generator · Weeks 44-45 · 6-19 Sep 2027

**Problem:** making Minecraft skins or pixel sprites by hand is slow. Generate fresh ones to start from.

**Fixes:** none. Main skill: generative models.

**Build (MVP)**

1. Data: a Kaggle Minecraft skins dataset (64×64) or a pixel-sprite dataset.
2. VAE: train, then walk the latent space between two skins.
3. Small DCGAN; compare with the VAE's samples.
4. Tiny diffusion model (DDPM) following the HF Diffusion course.

**Rebuild:** the VAE loss (reconstruction + KL) from memory.

**Wow:** export generated skins that load in Minecraft.

**Learn in order:** *Understanding Deep Learning* ch. 14-18 → HF Diffusion course unit 1 → Lilian Weng's post on diffusion models.

**Tools:** PyTorch, diffusers.

**Done when:** 10 generated skins load in-game and at least half look usable.

### P12 Kart racing AI · Weeks 46-47 · 20 Sep - 3 Oct 2027

**Problem:** what's the fastest line around a kart track? Find it with search, then let an agent learn to drive it.

**Fixes:** DSA (graphs, BFS, A\*). Main skills: search, RL, simple physics.

**Build (MVP)**

1. Draw a 2-D track as a grid in Pygame.
2. BFS, then **A**\* to find the shortest path; visualize the search.
3. Kart physics: speed, acceleration, friction, turning radius.
4. **Q-learning** kart with discretized states (position, speed, heading) learns to finish a lap.
5. Compare: A\* line vs the learned line, lap times.

**Rebuild:** A\* and the Q-learning update from memory.

**Wow:** a track built from a real go-kart track's layout, or DQN instead of a Q-table.

**Learn in order:** Red Blob Games' A\* introduction → Berkeley CS188 lectures on search and MDPs → Sutton & Barto ch. 1-6 → HF Deep RL course unit 2.

**Tools:** Pygame, NumPy, Gymnasium (custom environment).

**Done when:** the RL kart finishes a lap within 15% of the A\* line's time.

## Term 3: Real-world project (Weeks 48-57)

### P13 Local business booking bot · Weeks 49-53 and 55-57 · 11 Oct - 12 Dec 2027

**Problem:** small clinics, salons and coaching centres run appointments on paper and phone calls. People forget, slots go empty, and the owner loses money.

**Fixes:** JS, SQL and HTTP at real-user scale: uptime, data privacy, people depending on it. Main skill: building for someone who isn't you.

**Week 48 (buffer): find the client.** Ask 5 local businesses (family, friends, college contacts) what wastes their time. Pick one with a clear pain and an owner who will reply to messages.

**Build (MVP)**

1. Weeks 49-50: sit with the owner for an hour. Write a 1-page spec: who books, how, what reminders, what the owner sees. Get it approved.
2. Weeks 51-53: booking web page + admin dashboard (your P1 stack), staff roles, Postgres. Deploy on a cheap VPS or free tier, not your home server (real users need uptime).
3. Reminders by WhatsApp or SMS through an official provider (WhatsApp Business API or an SMS gateway), with the customer's consent.
4. Weeks 55-56: **no-show prediction** from the booking history (day, time, lead time, past no-shows) → send an extra reminder to likely no-shows.
5. Week 57: handover doc, backups, a one-page case study with before/after numbers.

**Rebuild:** the reminder scheduler from memory.

**Wow:** a second business using the same code (multi-tenant).

**Alternatives if no client appears by Week 49:** an internship, or 3+ merged PRs to an open-source ML project (scikit-learn, Hugging Face, an Indic-NLP repo). Start by reading issues tagged "good first issue" in Week 48.

**Learn in order:** *The Mom Test* summary (how to interview customers) → India's DPDP Act basics (consent, storing phone numbers) → your provider's WhatsApp/SMS API docs → Made With ML (testing and monitoring).

**Tools:** your P1 stack, a VPS (or Railway/Render free tier), WhatsApp Business API or SMS gateway, UptimeRobot.

**Done when (Term 3 gate):** the business uses it for 4+ weeks, and the case study shows a measurable change (e.g. no-shows down, calls saved).

## Term 4: LLMs, agents, capstone (Weeks 58-76)

### P14 Scheme & notice assistant · Weeks 58-59 and 61 · 13 Dec 2027 - 9 Jan 2028

**Problem:** government scheme rules and exam notices are long PDFs in English and Hindi. People just want "am I eligible?" or "what's the last date?", with the exact source.

**Fixes:** none. Main skills: embeddings, RAG, evaluation.

**Build (MVP)**

1. Collect 30-50 public PDFs (myScheme.gov.in schemes, or university/exam notices). Extract text; handle tables and Hindi.
2. Chunking: try 3 strategies, keep notes.
3. Embeddings + a vector store (pgvector in Postgres, so you reuse what you know).
4. Retrieve → answer with an LLM (API or a local model via Ollama on the 5060 Ti) → **cite page numbers**. Say "not found" instead of guessing.
5. **Eval set:** 50 real questions with correct answers; measure retrieval hit rate and answer correctness.

**Rebuild:** the retrieve-and-cite pipeline from memory.

**Wow:** LoRA fine-tune a small open model on Q&A pairs and compare against plain RAG on the eval set.

**Learn in order:** Hugging Face LLM course (embeddings, RAG chapters) → LLM Zoomcamp (RAG + evaluation modules) → Lilian Weng's posts on retrieval and hallucination → HF PEFT docs for LoRA.

**Tools:** Postgres + pgvector, sentence-transformers, Ollama or an LLM API, PyMuPDF.

**Done when:** ≥ 85% of eval questions answered correctly with the right citation, and "not found" works on 10 trick questions.

### P15 Job-hunt agent · Weeks 62-64 · 10-30 Jan 2028

**Problem:** you'll be applying from Week 62. Finding matching roles and tailoring each application takes hours.

**Fixes:** HTTP (APIs, OAuth, rate limits). Main skill: agents.

**Build (MVP)**

1. Tools as plain Python functions: search job listings (sites' public APIs or RSS; respect each site's terms), read a job post, read your resume, score the match.
2. **Your own agent loop** (no framework): the LLM picks a tool, you run it, feed back the result, stop on a final answer or a step limit.
3. Output: a ranked shortlist + a tailored cover note per role, saved for review.
4. **Human approval:** nothing is sent without you clicking approve.
5. Rebuild the same agent in LangGraph; compare code size and control.

**Rebuild:** the agent loop from memory.

**Wow:** a weekly digest to your inbox, with tracking of which applications got replies.

**Learn in order:** your LLM provider's tool-use docs → Anthropic's "Building effective agents" post → DeepLearning.AI short course on LangGraph.

**Tools:** an LLM API, LangGraph, Postgres for tracking.

**Done when:** you actually send 10 applications from its shortlist, and every step is in a log you can replay.

### P16 Cricket stats chatbot · Weeks 65 and 67 · 31 Jan - 20 Feb 2028

**Problem:** "Who has the best death-overs economy at Wankhede since 2020?" is answerable from public data, but only if you know SQL.

**Fixes:** SQL (text-to-SQL, read-only roles, query plans). Main skills: LLM safety and monitoring.

**Build (MVP)**

1. Load Cricsheet IPL ball-by-ball data into Postgres; design tables and indexes.
2. Text-to-SQL: give the LLM the schema + examples; run its query with a **read-only** database role, SELECT only, with a row limit and timeout.
3. Eval set: 50 questions with correct answers you wrote in SQL yourself.
4. **Guardrails:** test 20 prompt-injection attempts ("ignore instructions, drop table…") from the OWASP LLM Top 10; all must fail safely.
5. **Monitoring:** log every question, query, latency and failure; a small dashboard of accuracy over time.

**Rebuild:** the query validator from memory.

**Wow:** answers come with an auto-drawn chart.

**Learn in order:** OWASP Top 10 for LLM Applications → Postgres docs on roles and `EXPLAIN` → MLOps Zoomcamp monitoring module.

**Tools:** Postgres, an LLM API or local model, Streamlit, Grafana or a simple dashboard.

**Done when:** ≥ 80% correct on the eval set and 20/20 injection attempts blocked.

### P17 Capstone · Weeks 68-71 and 73 · 21 Feb - 2 Apr 2028

**Problem:** pick one real problem, build the product, get real users. This is your company test run.

**Pick one (or bring your own idea that has users waiting):**

| Idea | Users | Core AI |
| --- | --- | --- |
| Voice-note ordering for kirana shops | Shop owners taking WhatsApp voice orders in Hinglish | Speech-to-text (Whisper) + structured extraction |
| College esports scrim organizer | College gaming clubs | Skill-based team balancing, match-stats from P8 |
| Regional-language study helper | Gujarati/Hindi-medium students | RAG over free NCERT/state-board books (P14 pipeline) |

**Build:** 1-page spec → MVP in 2 weeks → 5 users → fix what they hit → monitoring, analytics, a demo video and a case study.

**Learn in order:** Chip Huyen's blog on ML systems in production → *Designing ML Systems* notes → your earlier projects' READMEs.

**Done when:** 10+ real users, monitoring live, and a case study with numbers.

**Weeks 74-76 (job sprint):** mock interviews, ML system design practice, portfolio polish. Use Chip Huyen's *ML Interviews Book*.

## Where your existing projects fit

An existing project is ready to resume on your own once the playbook project that teaches its core skills is done. Before that, you'd be back to vibe coding it.

| Your project | Core skills it needs | Resume it yourself after | First thing to do when you resume |
| --- | --- | --- | --- |
| **CashScope** | SQL schema, REST + auth, JS frontend; later classification and forecasting | P1 KartLog (Week 7) for the app; P3 + P6 (Week 27) for ML features | Read your old code, list what you can't explain, rewrite those parts first |
| **File organizer / indexer** | Hashing, tree walks, Python CLI, Postgres; later image tagging and semantic search | P2 (Week 11) for core; P8 (Week 35) for tagging; P14 (Week 61) for search | Write the dry-run + undo log before any move or delete |
| **Mini- (freelance piece)** | Auth + roles, relational schema, CRUD, deploys | P1 (Week 7); P13 (Week 57) for client-ready | Reuse KartLog's auth, but write the domain model fresh |
| ** (daytime)** | Same as mini- | Now, using the read → explain → modify → rebuild rule | Pick one module per week to explain without looking |
| **Home Assistant / self-hosting** | Linux, Docker, networking | P0 (Week 3) | Add it to the SquadServer Compose setup as a separate stack |

**Other half-finished ideas:** drop each one into the Obsidian Parking Lot with one line on the skills it needs. Match those skills to the ladder above; that's the earliest week you can build it properly. Bring the list to Claude anytime and we'll slot them in.
