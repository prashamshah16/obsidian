# Week-by-Week Study Guide (Playbook v2)

Nov 9, 2026 · @clouded

For each of the 76 weeks: what to build, which course to follow, which videos to watch and where to practise. It follows the AI/ML Project Playbook v2.

## How to use it

Each week: watch the videos first for context, then do the course part, then build, and practise DSA every night. Week N starts on the Monday shown.

Daily schedule: see [[Plan - Full-Time Study Routine]] (from 7 Dec).

Gates: each project ends with a gate on its own concept list; the 18-question skill check is a progress tracker with no pass mark. See [[Concept Gate System]] (from 5 Dec).

| Activity | Weeks 1-7 (12-15 h) | Weeks 8-27 (15-18 h) | Weeks 28+ (18-22 h) |
| --- | --- | --- | --- |
| Build (project steps) | 6 h | 8 h | 11 h |
| Course / reading | 3 h | 4 h | 4 h |
| Videos | 2 h | 2 h | 2 h |
| Practice + nightly DSA | 2.5 h | 3 h | 3 h |

**DSA track (nightly, Python, 30 min alone before hints):** follow the [NeetCode 150 roadmap](https://neetcode.io/roadmap) in order. Weeks 1-27: easies, then mediums from Week 16. Weeks 28-57: 3 mediums a week. Weeks 58-76: 5 a week, interview style.

**Links:** "YT:" links open a YouTube search, so you pick the most-watched recent video. Links are written from memory and not individually checked; if one breaks, search the name. Buffer weeks have no new material: catch up, clear `STUCK.md`, rest.

## Weeks 1-7: Pre-season + Foundations

Goal: Linux, Git and Docker by Week 3, then SQL, HTTP and JS by Week 7. Retake the quiz in Weeks 3 and 7.

| Week           | Build                                                                             | Course                                                                                                                                                                  | Videos                                                                                                                                                                                                                          | Practice                                                                                                                       |
| -------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1 · 9 Nov 2026 | P0: user + SSH keys, UFW, mount HDD via fstab                                     | [Missing Semester](https://missing.csail.mit.edu/) lectures 1-2 (shell, scripting)                                                                                      | YT: [Linux file permissions](https://www.youtube.com/results?search_query=linux+file+permissions+chmod+explained), [SSH keys](https://www.youtube.com/results?search_query=ssh+keys+explained)                                  | [Bandit](https://overthewire.org/wargames/bandit/) levels 0-6 · DSA: arrays, hashing                                           |
| 2 · 16 Nov     | P0: Git repo, branches, PRs, forced conflict; backup script + cron                | Missing Semester lecture 6 (version control); [Pro Git](https://git-scm.com/book/en/v2) ch. 2-3                                                                         | YT: [Git branching and merge conflicts](https://www.youtube.com/results?search_query=git+branching+merge+conflict+tutorial), [cron jobs](https://www.youtube.com/results?search_query=linux+cron+jobs+tutorial)                 | [Learn Git Branching](https://learngitbranching.js.org/) Main + Remote · Bandit 7-12                                           |
| 3 · 23 Nov     | P0: Compose stack, named volumes, Uptime Kuma → Discord. **Skill check (tracker, no pass mark) + P0 concept gate** | [Docker get started](https://docs.docker.com/get-started/) + Compose and volumes pages                                                                                  | YT: [TechWorld with Nana Docker](https://www.youtube.com/results?search_query=techworld+with+nana+docker+tutorial), [Docker volumes](https://www.youtube.com/results?search_query=docker+volumes+vs+bind+mounts)                | [Play with Docker](https://labs.play-with-docker.com/) · Bandit 13-15 · DSA: two pointers                                      |
| 4 · 30 Nov     | P1: KartLog schema + 10 hand-written queries                                      | [SQLBolt](https://sqlbolt.com/) lessons 1-12; [Postgres tutorial](https://www.postgresql.org/docs/current/tutorial.html)                                                | YT: [SQL joins explained](https://www.youtube.com/results?search_query=sql+joins+explained+visually), [database normalization](https://www.youtube.com/results?search_query=database+normalization+explained)                   | [PostgreSQL Exercises](https://pgexercises.com/) basic + joins · [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/) |
| 5 · 7 Dec      | P1: REST API, JWT login, driver/admin roles                                       | [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) overview, status codes, CORS; [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) or Express guide | YT: [JWT explained](https://www.youtube.com/results?search_query=jwt+authentication+explained), [401 vs 403](https://www.youtube.com/results?search_query=401+vs+403+status+code)                                               | pgexercises aggregates · LeetCode SQL 50 · DSA: stack                                                                          |
| 6 · 14 Dec     | Buffer                                                                            | Catch up                                                                                                                                                                | None                                                                                                                                                                                                                            | Finish unfinished practice sets                                                                                                |
| 7 · 21 Dec     | P1: plain-JS frontend, Docker deploy. **Skill check (tracker, no pass mark) + P1 concept gate**               | [javascript.info](https://javascript.info/) part 1: types, functions, closures, promises, async/await                                                                   | YT: [JS closures](https://www.youtube.com/results?search_query=javascript+closures+explained), [event loop talk by Philip Roberts](https://www.youtube.com/results?search_query=philip+roberts+what+the+heck+is+the+event+loop) | [Exercism JavaScript](https://exercism.org/tracks/javascript) · javascript.info tasks · DSA: binary search                     |

## Weeks 8-27: Term 1 (math + classical ML)

Goal: linear algebra, probability, calculus and classical ML, learned through P2-P6. Gate in Week 27: beat a baseline on unseen data.

| Week | Build | Course | Videos | Practice |
| --- | --- | --- | --- | --- |
| 8 · 28 Dec 2026 | P2: word list + trie + top-5 with a heap | Python docs: [heapq](https://docs.python.org/3/library/heapq.html), collections | YT: [NeetCode tries](https://www.youtube.com/results?search_query=neetcode+implement+trie), [3Blue1Brown linear algebra](https://www.youtube.com/results?search_query=3blue1brown+essence+of+linear+algebra) ep. 1-3 | LeetCode 208 (Trie), 347 (Top K) · DSA: sliding window |
| 9 · 4 Jan 2027 | P2: edit distance (DP) | NeetCode 1-D and 2-D DP intro | YT: [edit distance DP](https://www.youtube.com/results?search_query=edit+distance+dynamic+programming), 3B1B linear algebra ep. 4-6 | LeetCode 70, 72 (Edit Distance) |
| 10 · 11 Jan | P2: spelling-variant hash map + FastAPI `/suggest` | [MIT 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) lectures 1-3; [pytest getting started](https://docs.pytest.org/en/stable/getting-started.html) | YT: [Gilbert Strang 18.06](https://www.youtube.com/results?search_query=gilbert+strang+18.06+lecture+1) | DSA: linked lists |
| 11 · 18 Jan | P2: rebuild trie + DP from memory, 20 tests, benchmark | 18.06 lectures 4-5 | YT: [Big-O notation](https://www.youtube.com/results?search_query=big+o+notation+explained) | DSA: linked lists |
| 12 · 25 Jan | Buffer | Catch up | None | Redo 3 old DSA problems from memory |
| 13 · 1 Feb | P3: collect + clean messages, bag-of-words | [Seeing Theory](https://seeing-theory.brown.edu/) ch. 1-3; [Andrew Ng ML Specialization](https://www.coursera.org/specializations/machine-learning-introduction) (audit) course 1 week 1 | YT: [StatQuest Bayes' theorem](https://www.youtube.com/results?search_query=statquest+bayes+theorem), [StatQuest Naive Bayes](https://www.youtube.com/results?search_query=statquest+naive+bayes) | [Kaggle Learn Pandas](https://www.kaggle.com/learn/pandas) · DSA: trees |
| 14 · 8 Feb | P3: Naive Bayes from scratch | Ng course 1 weeks 2-3 | YT: [StatQuest logistic regression](https://www.youtube.com/results?search_query=statquest+logistic+regression) | [Kaggle Learn Intro to ML](https://www.kaggle.com/learn/intro-to-machine-learning) · DSA: trees |
| 15 · 15 Feb | P3: logistic regression, recall-tuned threshold, Gradio, rebuild NB | [scikit-learn pipelines guide](https://scikit-learn.org/stable/modules/compose.html) | YT: [StatQuest precision/recall, ROC](https://www.youtube.com/results?search_query=statquest+roc+and+auc) | [Kaggle Titanic](https://www.kaggle.com/competitions/titanic) · DSA: trees |
| 16 · 22 Feb | P4: user × game matrix, cosine similarity | [Mathematics for ML](https://mml-book.github.io/) ch. 2-3 | YT: 3B1B linear algebra ep. 7-11 (dot products, change of basis) | DSA: heaps (mediums start) |
| 17 · 1 Mar | P4: SVD + group mode top-10 | 18.06 lectures on eigenvalues and SVD; MML ch. 4 | YT: [Steve Brunton SVD](https://www.youtube.com/results?search_query=steve+brunton+singular+value+decomposition), [3B1B eigenvectors](https://www.youtube.com/results?search_query=3blue1brown+eigenvectors) | LeetCode 215 (Kth largest) |
| 18 · 8 Mar | Buffer | Catch up | None | Catch up |
| 19 · 15 Mar | P4: PCA from scratch, 2-D game map, Streamlit | [Google recommendation systems course](https://developers.google.com/machine-learning/recommendation) | YT: [StatQuest PCA](https://www.youtube.com/results?search_query=statquest+pca+step+by+step) | [Kaggle Learn Data Visualization](https://www.kaggle.com/learn/data-visualization) |
| 20 · 22 Mar | P5: rent data, EDA, linear regression with GD by hand | MML ch. 5 (vector calculus) | YT: [3B1B Essence of Calculus](https://www.youtube.com/results?search_query=3blue1brown+essence+of+calculus) ep. 1-4, [StatQuest gradient descent](https://www.youtube.com/results?search_query=statquest+gradient+descent) | DSA: backtracking |
| 21 · 29 Mar | P5: SGD, momentum, Adam; plot loss curves | MML ch. 7 (optimization) | YT: [momentum and Adam explained](https://www.youtube.com/results?search_query=adam+optimizer+momentum+explained) | [Kaggle Learn Intermediate ML](https://www.kaggle.com/learn/intermediate-machine-learning) |
| 22 · 5 Apr | P5: trees, random forest, XGBoost, MLflow | [ISLP](https://www.statlearning.com/) ch. 3 and 8 | YT: [StatQuest decision trees](https://www.youtube.com/results?search_query=statquest+decision+trees), [StatQuest XGBoost](https://www.youtube.com/results?search_query=statquest+xgboost) | [Kaggle House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) · DSA: graphs (BFS) |
| 23 · 12 Apr | P5: FastAPI in Docker, GitHub Actions CI, SHAP (wow) | [MLflow quickstart](https://mlflow.org/docs/latest/getting-started/index.html); [GitHub Actions quickstart](https://docs.github.com/en/actions/quickstart) | YT: [GitHub Actions tutorial](https://www.youtube.com/results?search_query=github+actions+tutorial+python), [SHAP explained](https://www.youtube.com/results?search_query=shap+values+explained) | Improve your House Prices score |
| 24 · 19 Apr | Buffer | Catch up | None | Catch up |
| 25 · 26 Apr | P6: AQI data in Postgres, rolling averages, baselines | [Forecasting: Principles and Practice](https://otexts.com/fpp3/) ch. 1-5; Postgres window functions docs | YT: [SQL window functions](https://www.youtube.com/results?search_query=sql+window+functions+explained) | [Kaggle Learn Time Series](https://www.kaggle.com/learn/time-series) · LeetCode SQL window problems |
| 26 · 3 May | P6: XGBoost + ARIMA forecast, anomaly flags | FPP3 ch. 9 (ARIMA) | YT: [Isolation Forest explained](https://www.youtube.com/results?search_query=isolation+forest+explained) | Join a [Kaggle Playground](https://www.kaggle.com/competitions?hostSegmentIdFilter=8) competition |
| 27 · 10 May | P6: k-means from scratch, daily alert cron. **Term 1 gate** | ISLP ch. 12 (unsupervised) | YT: [StatQuest k-means](https://www.youtube.com/results?search_query=statquest+k-means+clustering) | Submit to the Kaggle comp, write up what worked |

## Weeks 28-47: Term 2 (deep learning)

Goal: backprop, CNNs, Transformers, fine-tuning, generative models and RL, learned through P7-P12. Gate in Week 40: write a Transformer block from memory. DSA: 3 mediums a week.

| Week | Build | Course | Videos | Practice |
| --- | --- | --- | --- | --- |
| 28 · 17 May 2027 | P7: micrograd from scratch | [Karpathy Zero to Hero](https://karpathy.ai/zero-to-hero.html) lecture 1 (code along) | YT: [3B1B neural networks](https://www.youtube.com/results?search_query=3blue1brown+neural+networks) ch. 1-4 | NeetCode 150 mediums |
| 29 · 24 May | P7: MLP on MNIST with your own engine | Zero to Hero lectures 2-3 (makemore) | YT: [backpropagation intuition](https://www.youtube.com/results?search_query=backpropagation+explained+intuitively) | [Kaggle Learn Intro to Deep Learning](https://www.kaggle.com/learn/intro-to-deep-learning) |
| 30 · 31 May | Buffer | Catch up | None | Catch up |
| 31 · 7 Jun | P7: PyTorch CNN on Devanagari, Gradio canvas | [PyTorch Learn the Basics](https://pytorch.org/tutorials/beginner/basics/intro.html); [d2l.ai](https://d2l.ai/) ch. 5 and 7 | YT: [CNNs explained](https://www.youtube.com/results?search_query=convolutional+neural+network+explained) | [Kaggle Digit Recognizer](https://www.kaggle.com/competitions/digit-recognizer) |
| 32 · 14 Jun | P8: collect + label 300 screenshots | [fast.ai](https://course.fast.ai/) lessons 1-2; [CS231n notes](https://cs231n.github.io/) on CNNs | YT: [CS231n CNN lecture](https://www.youtube.com/results?search_query=cs231n+convolutional+neural+networks+lecture) | Label in [Label Studio](https://labelstud.io/) |
| 33 · 21 Jun | P8: crops + small CNN from scratch | fast.ai lesson 3; CS231n notes on training | YT: [batch norm, dropout](https://www.youtube.com/results?search_query=batch+normalization+dropout+explained) | [Kaggle Learn Computer Vision](https://www.kaggle.com/learn/computer-vision) |
| 34 · 28 Jun | P8: transfer learning on the RTX 5060 Ti | [PyTorch transfer learning tutorial](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html) | YT: [transfer learning explained](https://www.youtube.com/results?search_query=transfer+learning+explained+pytorch) | NeetCode mediums |
| 35 · 5 Jul | P8: OCR, Postgres, Streamlit, CUDA in Docker | [NVIDIA Container Toolkit docs](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html); EasyOCR README | YT: [OCR with Python](https://www.youtube.com/results?search_query=easyocr+python+tutorial) | NeetCode mediums |
| 36 · 12 Jul | Buffer | Catch up | None | Catch up |
| 37 · 19 Jul | P9: bigram → MLP language model | Zero to Hero lectures 4-5 | YT: Karpathy's lectures (same playlist) | NeetCode mediums |
| 38 · 26 Jul | P9: self-attention, multi-head attention | Zero to Hero lecture 6; [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | YT: [3B1B attention in transformers](https://www.youtube.com/results?search_query=3blue1brown+attention+in+transformers) | NeetCode mediums |
| 39 · 2 Aug | P9: full mini-GPT, train and sample | Karpathy "Let's build GPT" | YT: [Let's build GPT](https://www.youtube.com/results?search_query=karpathy+let%27s+build+gpt+from+scratch) | NeetCode mediums |
| 40 · 9 Aug | P9: BPE tokenizer. **Gate: Transformer block from memory** | Karpathy tokenizer lecture | YT: [Let's build the GPT tokenizer](https://www.youtube.com/results?search_query=karpathy+gpt+tokenizer) | Write the block on paper first, then code |
| 41 · 16 Aug | P10: dataset + TF-IDF baseline | [Hugging Face LLM course](https://huggingface.co/learn) ch. 1-3 | YT: [CS224n lectures](https://www.youtube.com/results?search_query=stanford+cs224n+2024) (pretraining) | [HF Datasets hub](https://huggingface.co/datasets): find HASOC/Hinglish sets |
| 42 · 23 Aug | Buffer | Catch up | None | Catch up |
| 43 · 30 Aug | P10: fine-tune MuRIL/XLM-R, model card, HF Space | HF course: fine-tuning + sharing models | YT: [fine-tuning BERT](https://www.youtube.com/results?search_query=fine+tune+bert+hugging+face+trainer) | NeetCode mediums |
| 44 · 6 Sep | P11: VAE, latent walk, DCGAN | [Understanding Deep Learning](https://udlbook.github.io/udlbook/) ch. 15 and 17 | YT: [VAEs explained](https://www.youtube.com/results?search_query=variational+autoencoder+explained), [GANs explained](https://www.youtube.com/results?search_query=gan+explained+simply) | NeetCode mediums |
| 45 · 13 Sep | P11: tiny diffusion (DDPM), export skins | [HF Diffusion course](https://huggingface.co/learn/diffusion-course/unit0/1) unit 1; Lilian Weng on diffusion | YT: [diffusion models explained](https://www.youtube.com/results?search_query=diffusion+models+explained) | NeetCode mediums |
| 46 · 20 Sep | P12: Pygame track, BFS, A\* | [Red Blob Games A\*](https://www.redblobgames.com/pathfinding/a-star/introduction.html); [CS188](https://inst.eecs.berkeley.edu/~cs188/) search lectures | YT: [A\* pathfinding](https://www.youtube.com/results?search_query=a+star+pathfinding+explained) | LeetCode 200, 1091 (graphs) |
| 47 · 27 Sep | P12: kart physics + Q-learning | [Sutton & Barto](http://incompleteideas.net/book/the-book-2nd.html) ch. 3-6; [HF Deep RL course](https://huggingface.co/learn/deep-rl-course/unit0/introduction) unit 2 | YT: [David Silver RL lectures](https://www.youtube.com/results?search_query=david+silver+reinforcement+learning+lecture+1) 1-2 | NeetCode mediums |

## Weeks 48-57: Term 3 (real-world project)

Goal: a booking bot used by a real business for 4+ weeks. Courses here are just-in-time; the client's needs come first.

| Week | Build | Course | Videos | Practice |
| --- | --- | --- | --- | --- |
| 48 · 4 Oct 2027 | Buffer: ask 5 local businesses what wastes their time; resume v1 | *The Mom Test* summary | YT: [The Mom Test summary](https://www.youtube.com/results?search_query=the+mom+test+summary) | [goodfirstissue.dev](https://goodfirstissue.dev/) (backup plan: OSS) |
| 49 · 11 Oct | P13: 1-hour sit-down with the owner, draft spec | Notes from the interview | YT: [writing a simple product spec](https://www.youtube.com/results?search_query=how+to+write+a+product+requirements+document) | NeetCode mediums |
| 50 · 18 Oct | P13: spec approved, schema + API skeleton | Reuse your P1 notes | None | NeetCode mediums |
| 51 · 25 Oct | P13: booking page | [Made With ML](https://madewithml.com/) testing lessons | YT: [pytest fixtures](https://www.youtube.com/results?search_query=pytest+fixtures+tutorial) | NeetCode mediums |
| 52 · 1 Nov | P13: admin dashboard + staff roles; privacy and consent | India's DPDP Act basics (official summary) | YT: [DPDP Act explained](https://www.youtube.com/results?search_query=dpdp+act+2023+explained) | NeetCode mediums |
| 53 · 8 Nov | P13: WhatsApp/SMS reminders, deploy on a VPS | Your provider's API docs; [ML Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) deployment module | YT: [deploy FastAPI on a VPS](https://www.youtube.com/results?search_query=deploy+fastapi+docker+vps) | NeetCode mediums |
| 54 · 15 Nov | Buffer | Catch up | None | Catch up |
| 55 · 22 Nov | P13: no-show model from booking history | Revise logistic regression + XGBoost (P3, P5 notes) | YT: [class imbalance](https://www.youtube.com/results?search_query=imbalanced+classification+explained) | [Kaggle no-show appointments dataset](https://www.kaggle.com/datasets/joniarroba/noshowappointments) (practice before real data) |
| 56 · 29 Nov | P13: extra reminders for likely no-shows, monitoring | Made With ML monitoring lesson | YT: [ML model monitoring](https://www.youtube.com/results?search_query=ml+model+monitoring+in+production) | NeetCode mediums |
| 57 · 6 Dec | P13: handover doc, backups, case study. **Term 3 gate** | None | None | Write the case study + LinkedIn post |

## Weeks 58-76: Term 4 (LLMs, agents, capstone, jobs)

Goal: RAG, agents and LLM safety through P14-P16, a capstone with real users, then the job sprint. Start applying in Week 62. DSA: 5 a week, interview style.

| Week | Build | Course | Videos | Practice |
| --- | --- | --- | --- | --- |
| 58 · 13 Dec 2027 | P14: collect PDFs, extract text, try 3 chunking methods | HF LLM course (embeddings, semantic search); [LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) module 1 | YT: [RAG explained](https://www.youtube.com/results?search_query=retrieval+augmented+generation+explained) | [pgvector README](https://github.com/pgvector/pgvector) examples |
| 59 · 20 Dec | P14: pgvector retrieval, answers with page citations | LLM Zoomcamp search + evaluation modules | YT: [embeddings explained](https://www.youtube.com/results?search_query=text+embeddings+explained) | Interview-style DSA |
| 60 · 27 Dec | Buffer | Catch up | None | Catch up |
| 61 · 3 Jan 2028 | P14: 50-question eval set; LoRA (wow) | [HF PEFT docs](https://huggingface.co/docs/peft); Lilian Weng on hallucination | YT: [LoRA explained](https://www.youtube.com/results?search_query=lora+fine+tuning+explained) | Interview-style DSA |
| 62 · 10 Jan | P15: tools as Python functions. **Start applying** | Your LLM provider's tool-use docs; Anthropic's "Building effective agents" post | YT: [AI agents from scratch](https://www.youtube.com/results?search_query=build+ai+agent+from+scratch+python+tool+calling) | 10 applications this week |
| 63 · 17 Jan | P15: your own agent loop + approval step | Same docs | YT: [ReAct agents](https://www.youtube.com/results?search_query=react+agent+reasoning+acting+explained) | 10 applications |
| 64 · 24 Jan | P15: rebuild in LangGraph, weekly digest (wow) | [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) (LangGraph) | YT: [LangGraph tutorial](https://www.youtube.com/results?search_query=langgraph+tutorial) | 10 applications |
| 65 · 31 Jan | P16: Cricsheet into Postgres, text-to-SQL with a read-only role | [OWASP Top 10 for LLM Apps](https://genai.owasp.org/); Postgres docs on roles and EXPLAIN | YT: [prompt injection explained](https://www.youtube.com/results?search_query=prompt+injection+explained) | [Cricsheet](https://cricsheet.org/) data · 10 applications |
| 66 · 7 Feb | Buffer | Catch up | None | Applications + mocks with friends |
| 67 · 14 Feb | P16: 20 injection tests, eval set, monitoring dashboard | [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) monitoring module | YT: [Evidently AI monitoring](https://www.youtube.com/results?search_query=evidently+ai+monitoring+tutorial) | 10 applications |
| 68 · 21 Feb | P17: pick the idea, 1-page spec, start MVP | [Chip Huyen's blog](https://huyenchip.com/blog/) (LLM apps in production) | YT: [Full Stack Deep Learning](https://www.youtube.com/results?search_query=full+stack+deep+learning+lecture) | Talk to 5 possible users |
| 69 · 28 Feb | P17: MVP | *Designing ML Systems* notes | None | 10 applications |
| 70 · 6 Mar | P17: first 5 users | None | None | 10 applications |
| 71 · 13 Mar | P17: fix what users hit | None | None | 10 applications |
| 72 · 20 Mar | Buffer | Catch up | None | Catch up |
| 73 · 27 Mar | P17: monitoring, demo video, case study | None | YT: [how to record a demo video](https://www.youtube.com/results?search_query=how+to+record+product+demo+video) | Post the case study |
| 74 · 3 Apr | Job sprint: ML fundamentals review | [Chip Huyen ML Interviews Book](https://huyenchip.com/ml-interviews-book/) | YT: [ML interview questions](https://www.youtube.com/results?search_query=machine+learning+engineer+interview+questions) | [LeetCode](https://leetcode.com/) daily · peer mock interview |
| 75 · 10 Apr | Job sprint: ML system design | ML Interviews Book, system design chapters | YT: [ML system design interview](https://www.youtube.com/results?search_query=ml+system+design+interview) | 2 mock interviews |
| 76 · 17 Apr | Job sprint: portfolio polish, final mocks | Your own READMEs and case studies | None | 1 mock interview, final quiz retake |

## Link library

Everything above, grouped by type. All free (Coursera in audit mode).

| Type | Name | Used in weeks |
| --- | --- | --- |
| Course | [MIT Missing Semester](https://missing.csail.mit.edu/) | 1-2 |
| Course | [Docker get started](https://docs.docker.com/get-started/) | 3 |
| Course | [SQLBolt](https://sqlbolt.com/), [Postgres tutorial](https://www.postgresql.org/docs/current/tutorial.html) | 4 |
| Course | [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP), [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) | 5 |
| Course | [javascript.info](https://javascript.info/) | 7 |
| Course | [MIT 18.06 Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) | 10-17 |
| Book | [Mathematics for ML](https://mml-book.github.io/) | 16-21 |
| Course | [Andrew Ng ML Specialization](https://www.coursera.org/specializations/machine-learning-introduction) | 13-14 |
| Book | [ISLP](https://www.statlearning.com/) | 22, 27 |
| Book | [Forecasting: Principles and Practice](https://otexts.com/fpp3/) | 25-26 |
| Course | [Karpathy Zero to Hero](https://karpathy.ai/zero-to-hero.html) | 28-40 |
| Course | [fast.ai](https://course.fast.ai/), [CS231n notes](https://cs231n.github.io/) | 32-33 |
| Book | [d2l.ai](https://d2l.ai/), [Understanding Deep Learning](https://udlbook.github.io/udlbook/) | 31, 44 |
| Course | [Hugging Face courses](https://huggingface.co/learn) (LLM, Diffusion, Deep RL) | 41-47, 58 |
| Book | [Sutton & Barto](http://incompleteideas.net/book/the-book-2nd.html) | 47 |
| Course | [Made With ML](https://madewithml.com/) | 51, 56 |
| Course | DataTalks.Club [ML](https://github.com/DataTalksClub/machine-learning-zoomcamp), [LLM](https://github.com/DataTalksClub/llm-zoomcamp), [MLOps](https://github.com/DataTalksClub/mlops-zoomcamp) Zoomcamps | 53, 58-59, 67 |
| Book | [Chip Huyen ML Interviews Book](https://huyenchip.com/ml-interviews-book/) | 74-76 |
| Channel | 3Blue1Brown, StatQuest, Steve Brunton, Andrej Karpathy, Umar Jamil, TechWorld with Nana | Throughout |
| Practice | [OverTheWire Bandit](https://overthewire.org/wargames/bandit/), [Learn Git Branching](https://learngitbranching.js.org/), [Play with Docker](https://labs.play-with-docker.com/) | 1-3 |
| Practice | [PostgreSQL Exercises](https://pgexercises.com/), [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/), [Exercism](https://exercism.org/) | 4-7 |
| Practice | [NeetCode roadmap](https://neetcode.io/roadmap) + [LeetCode](https://leetcode.com/) | Every night |
| Practice | [Kaggle Learn](https://www.kaggle.com/learn) + competitions | 13-31 |
| Practice | [goodfirstissue.dev](https://goodfirstissue.dev/) | 48 (backup plan) |
