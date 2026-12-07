# Hey, I'm Mariah

**Data science · Machine learning · Backend & AI engineering.** B.S. Computer Science and Data Science, University of Wisconsin–River Falls (August 2026).

I build ML and AI systems end to end: the data, the model, the API or app around it, and an honest test against baselines. Three of my models are in production at Royal Credit Union.

Available now. Open to data science, ML/AI engineering, software engineering and forward-deployed roles, anywhere in the US or remote.

## Start here

- **Portfolio:** [mariahwaslie.github.io](https://mariahwaslie.github.io/), case studies with live demos, grouped by role
- **Production ML:** [Three models in production at a credit union](https://mariahwaslie.github.io/royal-credit-union.html)
- **Try a model:** [The 1.27M-loan default model, with sliders](https://mariahwaslie.github.io/loan-default.html)
- **Honest experiments:** [When my ML lost to the operating system](https://mariahwaslie.github.io/ml-vs-os.html)

## Experience

**Advanced Analytics Intern, Royal Credit Union** (May–Sep 2025). One of four interns in Royal's first AI Innovation Lab. Built organizational churn, credit card adoption and next-best-product models on 500K+ member records, compared 10+ model types in Python and R, and deployed 3 models to production Oracle through a Python pipeline. Covered by [UW-Stout](https://www.uwstout.edu/about-us/news-center/students-three-universities-wisconsin-campuses-use-machine-learning-solve-problems-royal-credit), [UW–Eau Claire](https://www.uwec.edu/stories/royal-credit-union-teams-three-campuses-ai-solutions), [UW–River Falls](https://www.uwrf.edu/newsroom/2026/01/working-across-campuses-for-innovative-business-solutions), the [Universities of Wisconsin](https://www.wisconsin.edu/news/archive/uw-students-use-ai-to-solve-real-world-business-challenges-in-multi-university-partnership/) and [Royal Credit Union](https://www.rcu.org/about-royal/news-events/news-stories/royal-uw-system-innovating-together-through-ai). [Case study →](https://mariahwaslie.github.io/royal-credit-union.html)

**Founder, [Remmebr](https://remmebr.com)** (Jun 2026–present). A live AI study web app with source-grounded study tools, spaced repetition, mastery tracking and Stripe subscriptions; iOS and Android versions are in progress. I set the roadmap and system design and direct AI-assisted development against written engineering standards. [Case study →](https://mariahwaslie.github.io/remmebr.html)

## Selected projects

### [Loan Default Prediction System](https://github.com/mariahwaslie/loan-default-prediction)

An end-to-end default-risk system on about 1.27 million LendingClub loans.

- Audited 93 features for leakage and used chronological train, validation and test splits (2012–16, 2017, 2018).
- Compared logistic regression, random forest, XGBoost, LightGBM and CatBoost; tuned CatBoost with Optuna, cut features to 75 with SHAP, calibrated with isotonic regression and chose the threshold on validation data.
- Held-out 2018 results: ROC-AUC 0.7531 (95% CI 0.748–0.759), PR-AUC 0.3506, F1 0.402, Brier score 0.1151.
- FastAPI service and React app with Docker Compose; Pytest suite run in GitHub Actions.

[Try the model →](https://mariahwaslie.github.io/loan-default.html)

### ML vs. the operating system: [LSTM paging](https://github.com/mariahwaslie/VM-Page-Replacement-Policy-RNN) and [ML-guided SSD garbage collection](https://github.com/mariahwaslie/ML-SSD-Garbage-Collection)

Two experiments (UWRF CIDS 429) that put a model inside the OSTEP simulators and race it against classic algorithms on identical workloads. The LSTM beat LRU on a looping workload (63.5% vs. 50.7% hit rate), though random eviction recovered too. The ML garbage collector won in the smallest drive and ran up to about 28% slower elsewhere because it triggered more erases. [Run the race →](https://mariahwaslie.github.io/ml-vs-os.html)

### [AI Reading Companion](https://github.com/mariahwaslie/ai-reading-companion)

A RAG app for PDFs and EPUBs that answers with citations or says "I don't know," evaluated on a hand-built 35-question golden set: 0.83 hit@15, 0.86 faithfulness, about 81% end-to-end pass rate. [Case study →](https://mariahwaslie.github.io/reading-companion.html)

### Clinical Deterioration Early Warning Platform (in progress)

A Spring Boot and PostgreSQL platform over a synthetic hospital of 1,113 Synthea patients and 1.08M records, with 77 REST endpoints across 13 controllers, read-only FHIR output for 7 resource types (LOINC and SNOMED CT codes), JWT login and token validation, and 102 Mockito unit tests. The risk models are next. [Code](https://github.com/mariahwaslie/clinical-risk-platform) · [Case study →](https://mariahwaslie.github.io/clinical-risk.html)

### [Deep Q-Network CPU Scheduler](https://github.com/mariahwaslie/mlfq)

A DQN that learns which priority queue each job drops to in a multi-level feedback queue. Over 20 seeded workloads it finished jobs faster in 13 (2.4% lower average turnaround) with higher CPU use (80.8% vs. 78.7%), at some cost to fairness. [Case study →](https://mariahwaslie.github.io/dqn-scheduler.html)

### [Social Media Platform](https://github.com/mariahwaslie/socialmedia-app)

Eight Django apps: boards, playlists, groups and events, real-time chat and notifications on Django Channels and Redis, search, and a TF-IDF recommender. [Case study →](https://mariahwaslie.github.io/social-platform.html)

### [Weekly AI News Digest](https://github.com/mariahwaslie/focuskpi-news-digest)

An n8n workflow built for a FocusKPI take-home: code cleans three news feeds, an LLM picks the stories that matter, and the digest posts to Slack. [Case study →](https://mariahwaslie.github.io/ai-news-digest.html)

### Serverless Video-to-Quiz Pipeline

An event-driven AWS pipeline defined in Java with CDK: an S3 upload triggers Lambda, Transcribe and Bedrock, and a quiz is written back to S3. [Case study →](https://mariahwaslie.github.io/video-to-quiz.html)

### [Machine learning from scratch](https://github.com/mariahwaslie/ml-from-scratch) and [ML coursework](https://github.com/mariahwaslie/ML-Assignments)

K-Medoids and gradient descent written in NumPy, plus six machine learning assignments from hand-written gradient descent to a deep network at 97.5% validation accuracy on handwritten digits. [From scratch →](https://mariahwaslie.github.io/ml-from-scratch.html) · [Coursework →](https://mariahwaslie.github.io/ml-coursework.html)

## Technical background

**Machine learning:** Python, PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, LightGBM, CatBoost, SHAP, Optuna, Hugging Face Sentence Transformers, LangChain, RAG, NumPy, pandas

**Backend:** Java (Spring Boot), Django, Flask, FastAPI, Redis, WebSockets, REST APIs, Pydantic

**Cloud and infrastructure:** AWS (Lambda, S3, CDK, Transcribe, Bedrock), Vercel, Docker, GitHub Actions, Git

**Systems and testing:** Linux, bash, C (operating-systems programming), Pytest, JUnit, Mockito

**Data:** PostgreSQL, Oracle SQL, SQLite, Supabase, ChromaDB

**Languages:** Python, Java, SQL, R, C, JavaScript

## Contact

[LinkedIn](https://www.linkedin.com/in/mariahwaslie) · [Portfolio](https://mariahwaslie.github.io/)
