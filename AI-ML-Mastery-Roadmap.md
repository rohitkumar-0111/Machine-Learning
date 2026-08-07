# AI/ML Mastery Roadmap — Zero to Job-Ready
### With Gen AI, Agentic AI, and Daily Interview Prep (DSA + SQL)

**Base reference:** CampusX "100 Days of Machine Learning" (Nitish Sir) — the playlist you shared. It's genuinely one of the best free ML foundations available, so it forms the backbone of Phase 2. I've added Python, Math, Deep Learning, NLP, Gen AI, Agentic AI, and a parallel interview-prep track around it.

**How this works:** I'm your teacher for this. Each day, come to me and say something like *"Day 14 — teach me Bias-Variance Tradeoff"* or *"give me today's DSA problem"* and I will:
- Explain the concept in depth (intuition → math → code)
- Give you the exact CampusX video to watch (by day number, if applicable)
- Give you a hands-on task/mini-project for that day
- Quiz you or review your work if you bring it back

You don't need to do this in exactly 1 day = 1 calendar day. Go at your pace. The structure is what matters, not the clock.

---

## Table of Contents
1. Daily Rhythm (the template you'll repeat every single day)
2. Phase 0 — Python for Data Science & Setup (Week 1)
3. Phase 1 — Math for ML (Week 2–3)
4. Phase 2 — Core Machine Learning, based on CampusX 100 Days (Week 4–13)
5. Phase 3 — Deep Learning (Week 14–19)
6. Phase 4 — NLP (Week 20–22)
7. Phase 5 — Generative AI (Week 23–27)
8. Phase 6 — Agentic AI (Week 28–31)
9. Phase 7 — Capstone Projects + Interview Sprint (Week 32–35)
10. The Parallel Track — Daily DSA + SQL + CS Fundamentals (runs the ENTIRE time)
11. Tracking Template

---

## 1. Daily Rhythm

Every study day (assume ~2–3 hrs/day, adjust to your schedule) is split like this:

| Time block | Activity |
|---|---|
| 60–90 min | Main topic of the day (ML/DL/GenAI/Agentic — from the phase you're in) |
| 20–30 min | DSA problem (1 problem, done properly, not rushed) |
| 15–20 min | SQL query practice or SQL concept |
| 10 min | Flashcard/revision of yesterday's concept (spaced repetition — this is what makes it stick) |

**Weekly rhythm:**
- **Mon–Fri:** New concept + DSA + SQL as above
- **Saturday:** No new ML/DL topic. Only revision + 1 mini project/mock interview question + catch-up if you fell behind
- **Sunday:** Rest, or light reading (blogs/papers), your choice

Tell me each day what "Day N" you're on and I'll pick up exactly where we left off — I'll remember the thread within our conversation.

---

## 2. Phase 0 — Python for Data Science & Setup (Week 1, Days 1–7)

| Day | Goal |
|---|---|
| 1 | Environment setup: Anaconda/Miniconda, Jupyter, VS Code, Git basics. Python refresher: data types, loops, functions |
| 2 | Python OOP essentials (classes, objects) — just enough for ML code readability |
| 3 | NumPy: arrays, broadcasting, vectorized ops, indexing/slicing |
| 4 | Pandas I: Series, DataFrame, reading CSV/Excel, indexing, filtering |
| 5 | Pandas II: groupby, merge/join, pivot tables, handling missing data |
| 6 | Matplotlib + Seaborn: line/bar/scatter/histogram, subplots, styling for EDA |
| 7 | Mini project: Load a real dataset (e.g., Titanic or a Kaggle CSV) and do a full EDA — this becomes your first portfolio notebook |

---

## 3. Phase 1 — Math for ML (Week 2–3, Days 8–21)

CampusX also has a "Mathematics for Data Science" playlist — I'll fold key pieces of it in here alongside my own explanations.

| Day | Topic |
|---|---|
| 8 | Linear Algebra: vectors, dot product, matrix operations |
| 9 | Linear Algebra: matrix multiplication, transpose, identity/inverse, determinant |
| 10 | Linear Algebra: eigenvalues & eigenvectors (intuition — this matters hugely for PCA later) |
| 11 | Calculus: derivatives, partial derivatives, chain rule (why — because of backprop/gradient descent) |
| 12 | Calculus: gradients, what "optimization" means geometrically |
| 13 | Probability: basic probability, conditional probability, Bayes' theorem |
| 14 | Probability: random variables, distributions (Normal, Binomial, Poisson) |
| 15 | Statistics: mean/median/mode, variance/std dev, covariance & correlation |
| 16 | Statistics: population vs sample, Central Limit Theorem |
| 17 | Statistics: hypothesis testing basics, p-values, confidence intervals |
| 18 | Descriptive vs inferential stats — practice problems |
| 19 | Combine: derive linear regression's cost function by hand (pen & paper) |
| 20 | Practice day: 10 math problems mixing all of the above |
| 21 | Review + mini quiz (I'll test you) |

---

## 4. Phase 2 — Core Machine Learning (Week 4–13, Days 22–91)
### Mapped to CampusX "100 Days of Machine Learning"

This is your main reference playlist. I've grouped its ~100 videos into weekly themes so you get daily goals instead of just "watch video X."

### Week 4 — ML Foundations & the ML Lifecycle (Days 22–28)
- What is ML, AI vs ML vs DL, types of ML (supervised/unsupervised/reinforcement)
- Batch vs online learning, instance vs model-based learning
- Challenges in ML (overfitting, underfitting, data quality)
- End-to-end ML project framing (like the playlist's "ML pipeline" intro)
- **Daily task:** Frame a real-world problem (e.g., predicting house prices) as an ML problem end-to-end on paper

### Week 5 — Data Gathering & Feature Engineering I (Days 29–35)
- Working with CSV/JSON/SQL/APIs as data sources
- Feature scaling: standardization vs normalization
- Encoding categorical data: one-hot, label, ordinal
- Handling missing values (simple imputer, KNN imputer)
- **Daily task:** Clean and preprocess one messy real dataset fully

### Week 6 — Feature Engineering II & EDA (Days 36–42)
- Outlier detection & treatment (IQR, Z-score)
- Feature construction & feature splitting
- Univariate, bivariate, multivariate analysis
- Pandas Profiling / automated EDA tools
- **Daily task:** Full EDA report on a Kaggle dataset with visual storytelling

### Week 7 — Linear Regression Deep Dive (Days 43–49)
- Simple linear regression (math + code from scratch using OLS)
- Multiple linear regression, assumptions of linear regression
- Gradient Descent (batch, stochastic, mini-batch) — coded from scratch
- Polynomial regression
- Regularization: Ridge, Lasso, ElasticNet
- **Daily task:** Implement linear regression from scratch (no sklearn) then compare with sklearn's version

### Week 8 — Classification Foundations (Days 50–56)
- Logistic Regression (math + sigmoid + decision boundary)
- Classification metrics: accuracy, precision, recall, F1, confusion matrix
- ROC-AUC curve
- Softmax regression / multiclass classification
- **Daily task:** Build a logistic regression classifier and evaluate with all metrics above

### Week 9 — Decision Trees & Ensemble Intro (Days 57–63)
- Decision Trees (Gini, Entropy, Information Gain)
- Overfitting in trees, pruning
- Bagging, Random Forest
- **Daily task:** Compare a single decision tree vs random forest on the same dataset, explain why RF wins

### Week 10 — Boosting & Advanced Ensembles (Days 64–70)
- AdaBoost
- Gradient Boosting Machines
- XGBoost (widely asked in interviews — spend extra care here)
- Stacking & Voting classifiers
- **Daily task:** Kaggle-style mini competition using XGBoost

### Week 11 — Unsupervised Learning (Days 71–77)
- K-Means Clustering
- Hierarchical Clustering, DBSCAN
- PCA (Principal Component Analysis) — ties back to eigenvectors from Week 2
- t-SNE for visualization
- **Daily task:** Cluster customer segmentation data and visualize with PCA

### Week 12 — SVM, Naive Bayes & KNN (Days 78–84)
- K-Nearest Neighbors
- Naive Bayes (and why it's still used for text classification)
- Support Vector Machines (kernels, margin intuition)
- **Daily task:** Build a spam classifier using Naive Bayes

### Week 13 — ML Ops Basics & Wrap-up (Days 85–91)
- Cross-validation, hyperparameter tuning (GridSearchCV, RandomizedSearchCV, Optuna)
- Handling imbalanced datasets (SMOTE)
- Model deployment basics (Flask/FastAPI + pickle/joblib)
- Full end-to-end capstone: pick a dataset, do EDA → feature engineering → model → tuning → deploy as a simple API
- **This is Portfolio Project #1** — a real end-to-end ML project you can show in interviews

---

## 5. Phase 3 — Deep Learning (Week 14–19, Days 92–133)
### Mapped to CampusX "100 Days of Deep Learning"

### Week 14 — Neural Network Foundations (Days 92–98)
- Perceptron, MLP, why we need non-linearity (activation functions)
- Forward propagation, backpropagation (derive it by hand)
- Loss functions for DL

### Week 15 — Training Deep Networks (Days 99–105)
- Gradient descent variants: Adam, RMSprop, Momentum
- Vanishing/exploding gradients
- Weight initialization, Batch Normalization
- Dropout, regularization in DL

### Week 16 — CNNs (Days 106–112)
- Convolution, pooling, padding, stride — intuition + math
- Classic architectures: LeNet, AlexNet, VGG, ResNet (concepts, not memorizing every layer)
- **Daily task:** Build a CNN image classifier (e.g., CIFAR-10 or a custom dataset)

### Week 17 — RNNs & Sequence Models (Days 113–119)
- RNN basics, problems with vanilla RNNs
- LSTM, GRU — intuition on gates
- Seq2Seq models, encoder-decoder

### Week 18 — Attention & Transformers (Days 120–126)
- Attention mechanism (why it beat RNNs)
- Self-attention, multi-head attention
- Transformer architecture (this is the single most important concept for your Gen AI phase — take your time here)

### Week 19 — Deep Learning Wrap-up (Days 127–133)
- Transfer learning, fine-tuning pretrained models
- TensorFlow vs PyTorch basics (pick one — I'd suggest PyTorch for interviews/research relevance today)
- **Portfolio Project #2:** an image or sequence project using transfer learning

---

## 6. Phase 4 — NLP (Week 20–22, Days 134–154)

| Week | Topics |
|---|---|
| 20 | Text preprocessing (tokenization, stemming, lemmatization, stopwords), Bag of Words, TF-IDF |
| 21 | Word embeddings: Word2Vec, GloVe, intuition on embedding spaces |
| 22 | Using pretrained transformer models (BERT family) for classification/NER via HuggingFace |

**Daily task each week:** sentiment analysis project, then a NER/text-classification project using HuggingFace `transformers`.

---

## 7. Phase 5 — Generative AI (Week 23–27, Days 155–189)

This is where things shift from "predicting" to "generating," and where interviews get very current — expect these topics in 2026 interviews.

### Week 23 — LLM Foundations
- How LLMs are trained (pretraining, fine-tuning, RLHF) at a conceptual level
- Tokenization (BPE), context windows, temperature/top-p sampling
- Prompt engineering fundamentals: zero-shot, few-shot, chain-of-thought

### Week 24 — Working with LLM APIs
- Using the OpenAI/Anthropic/Claude APIs programmatically
- System prompts vs user prompts, function calling / tool use
- Structured output generation (JSON mode)

### Week 25 — Embeddings & Vector Databases
- What embeddings are (revisit Word2Vec, now with sentence/document embeddings)
- Vector databases: Pinecone, Chroma, FAISS, Weaviate
- Similarity search (cosine similarity, ANN search)

### Week 26 — RAG (Retrieval-Augmented Generation)
- Why RAG exists (hallucination + knowledge cutoff problems)
- Building a RAG pipeline: chunking strategy, retrieval, re-ranking, generation
- **Daily task:** Build a RAG chatbot over your own documents (PDF Q&A bot)

### Week 27 — Fine-tuning & Evaluation
- LoRA / QLoRA (parameter-efficient fine-tuning) — concept level
- Evaluating LLM outputs (BLEU/ROUGE limits, LLM-as-judge, human eval)
- **Portfolio Project #3:** a RAG-based application (this is a very strong interview project in 2026)

---

## 8. Phase 6 — Agentic AI (Week 28–31, Days 190–217)

### Week 28 — Agent Fundamentals
- What makes something an "agent" vs a chatbot (planning, memory, tool use, autonomy)
- ReAct pattern (Reasoning + Acting)
- Tool calling / function calling in depth

### Week 29 — Agent Frameworks
- LangChain / LangGraph basics
- Building a simple single-agent workflow (e.g., an agent that can search the web and summarize)

### Week 30 — Multi-Agent Systems
- Multi-agent orchestration patterns (supervisor/worker, debate, pipeline)
- Memory systems for agents (short-term vs long-term memory, vector store as memory)
- Guardrails and safety considerations for autonomous agents

### Week 31 — Capstone Agent Project
- **Portfolio Project #4:** Build an end-to-end agentic system — e.g., a research assistant agent that can search, read, summarize, and write a report, or a coding agent that can read a repo and fix bugs.

---

## 9. Phase 7 — Capstone + Interview Sprint (Week 32–35, Days 218–245)

| Week | Focus |
|---|---|
| 32 | Polish all 4 portfolio projects, write clean READMEs, deploy at least 2 (Streamlit/HuggingFace Spaces/Render) |
| 33 | Resume + GitHub profile review, LinkedIn optimization, tailored project write-ups per target role |
| 34 | Full mock interviews: ML theory, coding, and behavioral — I'll run these with you |
| 35 | Company-specific prep, system design for ML (ML System Design basics), final gaps review |

---

## 10. The Parallel Track — Daily DSA + SQL (Runs the ENTIRE Time, Day 1 Onward)

This never stops, from Day 1 to Day 245+. Rotate through it daily alongside whatever phase you're in.

### DSA Rotation (20–40 min/day, one problem, Leetcode/GfG style)
Cycle through these topics in order, repeating the cycle as you improve (roughly ~12 weeks per full pass):

1. Arrays & Strings (2 weeks)
2. Hashing (1 week)
3. Two Pointers & Sliding Window (1 week)
4. Recursion & Backtracking (1 week)
5. Linked Lists (1 week)
6. Stacks & Queues (1 week)
7. Trees (Binary Trees, BST) (2 weeks)
8. Graphs (BFS/DFS, shortest paths) (2 weeks)
9. Dynamic Programming (2 weeks — this is the big one, don't rush)
10. Greedy Algorithms (1 week)
11. Heaps / Priority Queues (1 week)
12. Tries & Advanced Strings (1 week)

**Rule:** Every day, solve 1 problem properly (understand it, don't just look at the solution) rather than rushing 3 problems shallowly. Ask me for a problem and its topic each day and I'll walk you through the approach if you're stuck, then review your solution.

### SQL Rotation (15–20 min/day)
1. SELECT, WHERE, ORDER BY, LIMIT basics (Week 1)
2. Aggregations: GROUP BY, HAVING, COUNT/SUM/AVG (Week 2)
3. Joins: INNER, LEFT, RIGHT, FULL, SELF JOIN (Week 3)
4. Subqueries & CTEs (Week 4)
5. Window Functions: RANK, DENSE_RANK, ROW_NUMBER, LAG/LEAD (Week 5) — **very commonly asked in data interviews**
6. Set operations (UNION, INTERSECT), string/date functions (Week 6)
7. Query optimization basics, indexes, EXPLAIN plans (Week 7)
8. Practice: solve real interview SQL questions (StrataScratch/LeetCode SQL style) — repeat this cycle continuously after Week 7

### Other Interview Topics (rotate in 1x/week, e.g., every Saturday)
- ML theory rapid-fire (bias-variance, regularization, overfitting, etc.)
- System design for ML/data pipelines
- Python interview questions (mutability, decorators, generators, GIL)
- Behavioral/HR round prep (STAR method)
- Case studies: "How would you design a recommendation system / fraud detection system?"

---

## 11. Tracking Template

Copy this and fill it daily — or just tell me your day number and I'll keep you on track conversationally:

```
Day: ___
Phase: ___
Main topic covered: ___
DSA problem solved: ___ (topic + difficulty)
SQL concept practiced: ___
Confidence (1-5) on today's topic: ___
Questions for tomorrow: ___
```

---

## How to Actually Use This With Me Daily

Just start your message with something like:
- "Day 22 — teach me the ML lifecycle"
- "Give me today's DSA problem, I'm on Trees"
- "I'm stuck on gradient descent from Day 43, explain again with an example"
- "Quiz me on everything from Week 7"

I'll go deep on whatever you bring, adjust pace if something needs more time, and keep you accountable to the structure above. Ready when you are — tell me what Day 1 looks like for you and let's start.
