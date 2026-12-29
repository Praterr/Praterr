<a href="https://praterr.github.io"><img src="banner.svg" alt="Prateek Singh Chadha. I build search, retrieval and matching systems end to end." width="100%"></a>

I'm a Computer Science undergraduate at Thapar University. I build **search, retrieval and matching systems** end to end, mostly in Python, SQL and TypeScript. My live search engine ranks nearly 4 million crossword clues on an edge database, and I measure results instead of eyeballing them.

**[Portfolio](https://praterr.github.io)** · **[Email](mailto:prateeksingh02005@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/prateek-singh-chadha)** · **[Try Pratclue ↗](https://pratclue.npc7036.workers.dev)**

---

## What I've built

### 1 · [Pratclue](https://github.com/Praterr/pratclue) `LIVE`
A crossword clue search engine over **3.9 million** clue and answer pairs, live on Cloudflare Workers. It has keyword search (SQLite FTS5 with BM25), semantic search (Workers AI embeddings in Vectorize), and a hybrid mode that merges the two with Reciprocal Rank Fusion. You can filter answers by length or by a letter pattern like `P?R?S`.

| Mode | Recall@10 | MRR@10 | Median latency |
|---|---|---|---|
| keyword (BM25) | 0.627 | 0.563 | 164 ms |
| semantic | 0.804 | 0.778 | 546 ms |
| **hybrid (RRF)** | **0.843** | 0.764 | 533 ms |

<sub>51 queries written before any search ran, nothing tuned on them. On paraphrased clues, hybrid went from 0.00 to 0.53.</sub>

`Astro` `TypeScript` `Cloudflare D1` `FTS5` `Workers AI` `Vectorize` `Python ETL`

### 2 · [SpecSpot](https://github.com/Praterr/SpecSpot)
A laptop comparison platform. You filter by budget, compare models side by side, and see a score breakdown for each one. The wishlist runs on a Node and Express API with MongoDB and JWT auth.

`React` `Node.js` `Express` `MongoDB` `JWT`

### 3 · [Embed](https://github.com/Praterr/embed)
A small Flask service that turns text into sentence embeddings and scores the cosine similarity between them, so other apps can match and rank over HTTP.

`Python` `Flask` `sentence-transformers` `scikit-learn`

### 4 · [Simplex solver](https://github.com/Praterr/simplex)
The simplex method for linear programming, written from scratch in MATLAB. It prints the tableau at every iteration and detects unbounded problems.

`MATLAB` `Optimization`

---

## Stack

| | |
|---|---|
| **Languages** | Python, SQL, TypeScript, JavaScript, MATLAB, HTML/CSS |
| **Frameworks and tools** | React, Astro, Node.js, Express, Flask, Git and GitHub |
| **Databases and cloud** | SQLite, Cloudflare D1, MongoDB, Cloudflare Workers, Workers AI, Vectorize, Vercel |
| **Search and data** | FTS5 and BM25, semantic and hybrid search, RRF, retrieval evaluation (Recall@k, MRR), ETL, data modeling, query optimization |
| **AI and ML** | TensorFlow, PyTorch, sentence embeddings, LLM fundamentals, prompt design |

---

<sub>B.Tech CSE, Thapar University · CGPA 8.1 · graduating June 2027 · Chandigarh, India · Outside of code: football, basketball, swimming, trekking.</sub>
