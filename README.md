# Vishnu Menon

Third-year B.Tech Computer Science student at VIT Vellore (Blockchain Technology specialisation). I mostly build two kinds of things: ML systems that I measure against a plain baseline, and full-stack apps with the security done properly. Looking for SDE and ML internships for summer 2027.

## Projects

**[Legal GraphRAG](https://github.com/vishnumenon0807-ux/Legal-GraphRAG)** · Python, BM25, LSA
Retrieval over India's Companies Act, 2013 that follows the Act's own cross-references. A section like 38(1) names an offence and then only says "liable for action under section 447", so a text-similarity retriever finds 38 and misses the punishment. Here the citations are graph edges. On a held-out test set of 51 questions, adding the citation graph to tuned BM25 raised recall@10 from 0.895 to 0.951 and the share of fully answerable questions from 0.784 to 0.922. The README lists what isn't established yet, including the missing transformer baseline.

**[Intelligent Process Resource Monitor](https://github.com/vishnumenon0807-ux/Intelligent-Process-Resource-Monitor)** · Python, PyTorch, scikit-learn, PostgreSQL, FastAPI, React
Tracks CPU, GPU, RAM, disk and processes, flags anomalies with an Isolation Forest, and explains the cause, e.g. which Chrome tabs are eating CPU. An LSTM forecasts usage; trained on 19,146 snapshots it gets a validation RMSE of 5.16 against 6.17 for a naive persistence baseline. The pipeline runs end to end, from the collector through the scorer, root cause engine, per-process analysers and recommender, to a FastAPI backend and a React dashboard. Built with a teammate.

**[Automated Optimisation Strategy Selection](https://github.com/vishnumenon0807-ux/Automated-Optimization-Strategy-Selection-System)** · Python, scikit-learn
A compiler optimiser that picks the next pass by looking at the program. It extracts features from three-address code, scores six strategies (constant folding, constant propagation, CSE, dead code elimination, algebraic simplification, loop-invariant code motion), applies the best one and repeats until nothing improves. Compares a rule-based selector with ML classifiers. It has a browser demo where you can step through each decision and see which instructions changed.

**[PassVault](https://github.com/vishnumenon0807-ux/Password-Manager)** · Next.js, React, PostgreSQL, NextAuth.js
A password manager. Saved passwords and notes are encrypted with AES-256-GCM, with a fresh IV per value and the user id bound in as associated data. Login passwords use bcrypt, and a password is only decrypted when you click Show or Copy. Also has a generator, a strength meter and a report on weak, reused and stale passwords.

**[Network Traffic Analyzer](https://github.com/vishnumenon0807-ux/Network-Traffic-Analyzer)** · Python, Scapy, Flask, SQLite, Chart.js
Captures packets live and shows bandwidth, protocols, top talkers and DNS lookups on a web dashboard. Every packet is checked against 12 detection rules (port scans, floods, spoofing, brute force and others). Has a demo mode that runs without admin rights.

**[Claude skills](https://github.com/vishnumenon0807-ux/Claude-skills)**
Two skills for Claude. `paper-to-code-notes` turns a research paper into implementation notes with shape-annotated code for each equation. `dsa-interview-coach` gives company-style DSA problems and judges your solution against a hidden test suite in C++, C, Python, Java or JavaScript.

## Working on now

- An encoder-decoder transformer from scratch (the 2017 architecture) for English to Hindi and Tamil translation
- A model serving platform

## Tools I use

Python, JavaScript, SQL · PyTorch, scikit-learn, pandas · FastAPI, Flask, Node.js, React, Next.js · PostgreSQL, SQLite · Git, Docker

## Contact

[LinkedIn](https://linkedin.com/in/vishnu-menon)
