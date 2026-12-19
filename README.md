![Saad Abbasi — Session-Based Recommender Systems, Compact LLMs & Systems Engineering](assets/profile-banner.png)

# Saad Abbasi

**CS Researcher (Session-Based Recommender Systems & Compact LLMs) · Tech Team Lead (6+ Years) · Computer Science Educator**

[![Email](https://img.shields.io/badge/Email-sabbasi782%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:sabbasi782@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-saadabbasi--dev-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saadabbasi-dev/)
[![Research Code](https://img.shields.io/badge/Featured%20Research-ETW--Item2Vec--SBRS-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Saad-Abbasi/ETW-Item2Vec-SBRS)
[![Studio](https://img.shields.io/badge/Web%20Engineering-SoulWP-2563EB?style=flat-square&logo=googlechrome&logoColor=white)](https://soulwp.com/)

---

## Research Focus & 2027 PhD Interests

I am an **M.Phil. Computer Science** researcher and software engineering team lead investigating **lightweight, privacy-preserving session-based recommender systems** and **compact LLM-enhanced cold-start recommendation**. I am actively seeking a **fully funded 2027 PhD position** in Recommender Systems, Information Retrieval, or Efficient ML Systems.

- **User-ID-Free Session-Based Recommendation:** Designing anonymous, privacy-preserving next-item recommendation models that operate strictly on intra-session behavior without persistent user tracking.
- **Micro-Behavior & Temporal Representation Learning:** Incorporating event-intent signals (`view`, `cart`, `purchase`) and exponential temporal decay directly into Skip-gram item embedding training and session aggregation.
- **Compact LLM-Enhanced Cold-Start Recommendation:** Bridging lightweight collaborative session embeddings with compact semantic representations to address zero-click cold-start items under low-latency production constraints.
- **Rigorous, Leak-Free Evaluation & Efficiency Trade-Offs:** Benchmarking accuracy, ranking quality, training compute, and parameter footprint under strict chronological splits against neural sequential (`GRU4Rec`, `SASRec`) and neighborhood baselines (`Session-Item-KNN`, `S-POP`).

---

## Featured Research: `ETW-Item2Vec`

> **[Saad-Abbasi/ETW-Item2Vec-SBRS](https://github.com/Saad-Abbasi/ETW-Item2Vec-SBRS)** — *Event- and Time-Weighted Item Embeddings for Lightweight Session-Based E-Commerce Recommendation*

Evaluated on a strict, leak-free chronological split of the **REES46 Multi-Category E-Commerce** dataset (`85,003` train / `17,773` validation / `17,464` test sessions; `19,719` train-only item vocabulary; `user_id` strictly excluded):

| Model | HW | HR@20 / Rec@20 | MRR@20 | NDCG@20 | Train Time (s) | Model Size (MB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `Session-Item-KNN` | CPU | 0.3639 | 0.1237 | 0.1769 | 3.7 | 19.52 |
| `Item2Vec (Plain)` | CUDA | 0.5085 | 0.2803 | 0.3315 | 10.5 | 5.05 |
| **`ETW-Item2Vec (Full)`** | **CUDA** | **0.5313** | **0.2747** | **0.3323** | **10.2** | **5.05** |
| `GRU4Rec` | CUDA | 0.5223 | 0.2427 | 0.3051 | 43.9 | 10.28 |
| `SASRec` | CUDA | 0.5389 | 0.2526 | 0.3165 | 111.2 | 10.45 |

- Outperforms **`GRU4Rec`** across every top-K ranking metric at **`4.3×` faster training** and **half the parameter footprint** (`5.05 MB` vs. `10.28 MB`).
- Surpasses **`SASRec`** on **`MRR@20`** (`0.2747` vs. `0.2526`) and **`NDCG@20`** (`0.3323` vs. `0.3165`) at **`10.9×` lower training cost**.
- Delivers a **`+40.2%` relative `MRR@20` gain** over plain `Item2Vec` on long e-commerce sessions (validated across 3 random seeds with paired *t*-tests and full ablations).

---

## Education & Credentials

- **M.Phil. in Computer Science** — *University of Azad Jammu & Kashmir (UAJK)* *(HEC Pakistan Attested)*
  - Thesis on anonymous, time-sensitive session-based recommendation for large-scale e-commerce (REES46).
- **M.Sc. in Computer Science** — *University of Azad Jammu & Kashmir (UAJK)* *(HEC Pakistan Attested)*
- **Bachelor of Education (B.Ed., 1.5-Year Program)** — *In Progress (Expected 2027)*
- **Beginner Teachers Preparatory Programme (BTTP)** — *Beaconhouse School System* *(Passed with Distinction, May 2026)*

---

## Software Engineering & Leadership (`6+ Years`)

- **Tech Team Lead / Software Engineer** — *Techception, Islamabad* (`2022 – 2025`)
  - Led engineering delivery across cloud-hosted web platforms (**AWS, GCP, GitHub, Agile**); recipient of the **2023 Annual Award**.
- **Founder & Principal Architect** — *[SoulWP](https://soulwp.com/)*
  - International WordPress, WooCommerce, and custom web engineering studio serving businesses and agencies across the UK, US, Australia, and Gulf.
- **Team Lead** — *Web-Fixer, National Incubation Center (NIC), UAJK* (`2021 – 2022`)
  - Guided **30+ businesses** and trained **40+ students**; awarded a **Certificate of Appreciation by MoITT (Government of Pakistan)**.
- **Full Stack Web Developer** — *Juwa Web Design, Belgium (Remote)* (`2020 – 2021`)
  - Engineered and deployed **70+ production websites** across WordPress and the MEAN stack.
- **Networking Intern** — *University of Azad Jammu & Kashmir* (`2018 – 2019`)

---

## Teaching & Academic Experience

- **Computer Science Teacher (Cambridge IGCSE & O Level)** — *Beaconhouse, Muzaffarabad* (`Aug 2025 – Present`)
- **Instructor (Programming & Web Development)** — *IT Excellence Centre* (`Nov 2025 – Present`)
- **Visiting Lecturer (CS & IT)** — *University of Azad Jammu & Kashmir, City Campus* (`2018 – 2020`) — Taught BS & MS C++, Web Technologies, and Database Management.
- **Computer Teacher** — *Pentium Institute, Muzaffarabad* (`2016 – 2025`)

---

## Technical Stack

| Domain | Technologies & Tools |
| :--- | :--- |
| **Research & Machine Learning** | Python, PyTorch, NumPy, SciPy, Pandas, Scikit-learn, Jupyter / Google Colab (CUDA), Skip-gram / Item2Vec, RecSys Evaluation (`HR@K`, `MRR@K`, `NDCG@K`) |
| **Full-Stack & Web Engineering** | Node.js, Express, PHP, WordPress / WooCommerce, Angular, TypeScript, JavaScript, HTML5, CSS3 / Sass, C++ |
| **Cloud, Data & Tooling** | AWS, GCP, Git & GitHub, Linux, MySQL, MongoDB, SQL Server, REST APIs |

---

## Connect & Collaborate

- **Research / PhD & Academic Inquiries:** [sabbasi782@gmail.com](mailto:sabbasi782@gmail.com)
- **LinkedIn:** [linkedin.com/in/saadabbasi-dev](https://www.linkedin.com/in/saadabbasi-dev/)
- **Reproducible Code:** [github.com/Saad-Abbasi/ETW-Item2Vec-SBRS](https://github.com/Saad-Abbasi/ETW-Item2Vec-SBRS)
- **Engineering Studio:** [soulwp.com](https://soulwp.com/)
