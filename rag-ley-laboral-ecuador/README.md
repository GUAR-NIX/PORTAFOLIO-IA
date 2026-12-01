🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# ⚖️ RAG assistant for Ecuador's labor law (hybrid search + re-ranking + refusal)

Answers questions from workers and small businesses (vacations, the 13th and 14th salaries, overtime, dismissal, severance)
**citing the exact article** of the Labor Code (607 articles, latest amendment 2026-04-09) and of the Constitution (20 labor
articles), and **says it does not know** when the loaded law does not cover the question. It runs 100% locally and for free
(qwen2.5:7b + bge-m3 on Ollama, bge-reranker-v2-m3 on CPU) and was evaluated piece by piece with **145 questions written and
verified by hand** (120 with their correct article and 25 traps).

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-qwen2.5%3A7b%20%C2%B7%20bge--m3-000000)
![RAG](https://img.shields.io/badge/RAG-BM25%20%2B%20bge--m3%20%2B%20RRF%20%2B%20re--ranker-2a78d6)
![Pydantic](https://img.shields.io/badge/output-pydantic-E92063?logo=pydantic&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-clickable%20citations-FF4B4B?logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-30%20passing-success)

> ⚠️ **It does not replace a lawyer.** It gives general information based on the text of the law in force on the stated date; a
> later amendment or a particular case can change the answer. The evaluation itself shows the model makes calculation mistakes
> (see below). The law, the questions and the answers are in Spanish.

![Clickable citation](reports/app/01_cita_clicable_y_error_de_calculo.jpg)

*The citation opens the article's text so it can be checked. In this real screenshot the model cites article 188 correctly but
calculates wrongly ("18 salaries"; it is 6): that is why the citation is always shown next to the answer.*

---

## 🏆 Results (real run on 2026-10-25)

### Retrieval: does the correct article reach the 5 the LLM reads?

Main set (100 answerable questions), synonyms v2, with the 95% CI by question bootstrap in brackets · in parentheses, the value
without synonyms:

| Method | Recall@5 | MRR@20 | Correct article in 1st place |
|---|---:|---:|---:|
| BM25 (**baseline**) | 0.76 [0.67–0.84] (0.69) | 0.60 [0.52–0.67] (0.56) | 46% |
| Vector bge-m3 | 0.97 [0.93–1.00] (0.96) | 0.87 [0.82–0.92] (0.86) | 79% |
| Hybrid (RRF) | 0.92 [0.87–0.97] (0.86) | 0.76 [0.69–0.82] (0.74) | 63% |
| **Hybrid + re-ranking** (what the assistant uses) | **0.97** [0.93–1.00] (0.94) | **0.92** [0.88–0.96] (0.89) | **88%** |

On the 20 **new** questions (not used to tune anything), Recall@5 [95% CI] and MRR@20 [95% CI]: BM25 0.75 [0.55–0.90] · 0.67
[0.49–0.85]; vector 0.90 [0.75–1.00] · 0.83 [0.68–0.95]; hybrid 0.90 [0.75–1.00] · 0.77 [0.61–0.93]; hybrid + re-ranking 0.85
[0.70–1.00] · 0.84 [0.68–0.98]. With 20 questions, each one is worth 5 points and the intervals are wide. The CIs and the paired
differences between methods are in `reports/recuperacion.json` (`python -m rag_laboral.evaluar_recuperacion --ic` recomputes them
from the per-question detail).

| | |
|---|---|
| ![Retrieval](reports/figures/01_recuperacion_por_metodo.png) | ![Recall@k](reports/figures/02_recall_en_k.png) |

### Generation and refusal (qwen2.5:7b, 145 answers, 0 format errors)

| Metric | Main (100 + 20 traps) | New (20 + 5 traps) |
|---|---:|---:|
| **Cites the correct article** | **87%** | **85%** |
| … if the correct article was in the context | 90% | 100% |
| Abstains when it should not (LLM only → + threshold) | 6% → 7% | 5% → 5% |
| **Refuses the traps** (LLM only → + re-ranker threshold) | 95% → **100%** ¹ | 80% → 80% |
| Distant traps (VAT, RUC, traffic, another country) | 100% | 100% |
| Invented citations (removed before showing) | 1 of 145 answers | |
| **Faithfulness judged by hand**: no false statements | 90% faithful · 3% with an error (n = 30 at random) | 65% faithful · **20% with an error** (n = 20) |

¹ The threshold τ = 0.098 was chosen **on the main set**, so that 100% is in-sample (tuned there). On the 25 new questions, where it
was not tuned, the threshold changed nothing and refusal stayed at 80%. Raising the threshold refuses more traps but also more
answerable questions: that is why wrongful abstention goes from 6% to 7% on the main set.

| | |
|---|---|
| ![Generation](reports/figures/03_generacion_y_rechazo.png) | ![Threshold](reports/figures/04_umbral_reranker.png) |

### Time per answer on CPU (Ryzen 5 4600G, no GPU)

| Step | Median |
|---|---:|
| BM25 / vector (with the query embedding) | 1 ms / 0.3 ms |
| Re-ranker over 20 candidates | 8.5 s (p90 10.9 s) |
| qwen2.5:7b (reads 5 articles and answers in JSON) | **38 s** (p90 52 s) |
| **Total per question** | **≈ 47 s** |

![Time](reports/figures/05_tiempo_por_respuesta.png)

### Honest reading

- **The hybrid with RRF came out worse than embeddings alone** (Recall@5 0.86 vs. 0.96 without synonyms): BM25 is so weak here
  that its false positives push down the vector search's hits. The **re-ranker** repairs that damage (vs. the hybrid: MRR +0.16,
  CI 0.10–0.23), but against the vector search it only **ties**: on the main set both have Recall@5 0.97 (paired difference 0.00,
  CI −0.03 to +0.03) and the re-ranker wins on order (MRR +0.05, CI 0.01–0.10; correct article first in 88% vs. 79%). On the 20
  new questions it **did not beat** the vector search (Recall@5 0.85 vs. 0.90, one question of difference; CI of the difference
  −0.15 to 0.00; MRR +0.01, CI −0.13 to +0.15). Cost of the re-ranker: ~8.5 s more per answer on CPU, for a clear gain only in the
  ordering of one set.
- **An exact citation ≠ a correct answer.** The model cites well and calculates badly: "6 years of service → 18 salaries" (it is
  6), "8 years → seven extra days" (it is 3), "twins → 30 days of paternity leave" (it is 20). On the new questions, which ask for
  more calculations, 4 of 20 answers contain a false statement. The next improvement is to calculate in code.
- **Colloquial synonyms:** list v1 (written before seeing results) raised BM25 from 0.69 to 0.72 on the main set and from 0.65 to
  0.75 on the new ones. v2 (corrected with the main set's errors) reached 0.76 there, but **changed nothing on the new ones**: those
  fine corrections are partly overfitting.
- **Refusal threshold:** the re-ranker's best score separates almost every trap (figure 4). With τ = 0.098 (chosen on the main set,
  so the 100% there is in-sample) it catches "how many years of IESS contributions do I need to retire?", which the LLM answered
  with *employer* retirement. On the new questions, where it was not tuned, it changes nothing and refusal is 80%: the trap that
  fails ("employer contribution to the IESS") scores 0.99 because article 34.3 does talk about employer contributions.
- I judged faithfulness myself, comparing each answer with the article (criteria and notes in
  [`reports/fidelidad_muestra.csv`](reports/fidelidad_muestra.csv)); a labor lawyer might be stricter.

Details with examples: [`docs/analisis_errores.md`](docs/analisis_errores.md) (Spanish).

## 🧠 Architecture

```mermaid
flowchart LR
    P["Colloquial question<br/>«me botaron después de 6 años»"] --> S["Synonyms → legal terms<br/>«despido intempestivo indemnización»"]
    S --> B["BM25<br/>(rank-bm25)"] & V["bge-m3<br/>(numpy, cosine)"]
    B & V --> F["Reciprocal Rank Fusion<br/>top 20"]
    F --> R["bge-reranker-v2-m3<br/>cross-encoder → top 5"]
    R --> U{"best score<br/>≥ 0.098?"}
    U -->|no| N["«The loaded law does not cover it»<br/>(without calling the LLM)"]
    U -->|yes| L["qwen2.5:7b · pydantic JSON<br/>citations → covered → answer → confidence"]
    L --> C["Verification in code<br/>citation outside the context → removed<br/>no valid citations → «not covered»"]
    C --> A["Answer + clickable articles<br/>(Streamlit / FastAPI)"]
    I[("627 articles<br/>Labor Code 2026<br/>+ Constitution")] -.-> B & V & R
```

| Decision | Why |
|---|---|
| **One chunk = one article** (not every N characters) | A law's citation unit is the article; a 500-character chunk mixes two articles. For very long ones (article 42 has 35 numerals and 15,000 characters) the re-ranker and the LLM read only the numerals most similar to the question, and the citation is still the article. |
| **Notes, cross-references and case law kept out of the text** | The PDF interleaves "Article replaced by…", case-law lists and even each year's basic wage: they are not law. They are stored in `notas`, not indexed or cited. |
| **Cross-encoder re-ranker over 20 candidates** | It reads the question and the article together (more accurate than comparing two vectors), but costs one pass per pair: 20 pairs per question instead of 627. |
| **Schema with the evidence first** | Ollama generates the fields in schema order: the model picks articles before writing (a lesson from the customs RAG, AI project). `max_length` on `respuesta` stops it from copying the whole article (it happened in the first test). |
| **Two-layer refusal** | Re-ranker threshold (cheap, no LLM) + the model's `cubierto_por_la_ley`. The threshold is chosen on one set and reported on another. |
| **Everything recorded** | Query embeddings, re-ranker scores and LLM answers are saved by fingerprint: pytest, the API and the app run without Ollama, and a run cut by a power outage resumes. |

### How it differs from the customs-regulation RAG (AI project)

| | Customs RAG (AI) | This project |
|---|---|---|
| Retrieval | BM25 + embeddings + RRF | + **cross-encoder re-ranker**, measured separately |
| Evaluation questions | 45 + abstention | **145** (100 + 20 new + 25 near/far traps) with literal evidence verified by a test |
| Colloquial language | — | synonyms v1 vs. v2 measured, with a held-out set against overfitting |
| Refusal | prompt | prompt + the re-ranker's **calibrated threshold** |
| Citations | validated | validated **and removed** if they were not in the context (they are counted) |
| Faithfulness | — | **judged by hand** on 50 answers |

## 📚 Data

| Document | Version | Source |
|---|---|---|
| Labor Code | Codification 2005-017, **latest amendment 2026-04-09** (159 pages → 607 articles in force; 61 repealed ones excluded) | PDF published by SERCOP: [portal.compraspublicas.gob.ec](https://portal.compraspublicas.gob.ec/sercop/wp-content/uploads/2026/08/CODIGO-DEL-TRABAJO.pdf) |
| Constitution of the Republic | R.O. 449 (2008), last modified 2021-01-25; arts. 33, 34, 43, 47, 48, 66, 325–333, 367–371 | PDF from the Ministry of Defense: [defensa.gob.ec](https://www.defensa.gob.ec/wp-content/uploads/downloads/2021/02/Constitucion-de-la-Republica-del-Ecuador_act_ene-2021.pdf) |

Downloaded on **2026-10-25** with `descargar_datos.py` (resumable). URL, SHA-256 and why these copies were chosen (the Ministry of
Labor's is from 2023): [`docs/fuentes.md`](docs/fuentes.md) (Spanish). Legal norms are official texts free to use. The Social
Security Law was **not** loaded: several traps are about the IESS on purpose.

### The evaluation set ([`data/evaluacion/preguntas.csv`](data/evaluacion/preguntas.csv))

- I read the extracted text of ~110 articles on the most frequently asked topics and wrote each question the way a worker would
  ask it ("me botaron" = "they fired me", "décimo tercero" = the 13th salary), with the **correct article, a reference answer and an
  evidence sentence copied literally from the article**. A test checks that each article exists in the index and that the evidence
  is in its text.
- **Main:** 100 answerable + 20 traps (9 near: IESS, LOSEP, child support, this year's basic wage; 11 far: VAT, RUC, traffic,
  another country).
- **New:** 20 answerable + 5 traps written before seeing results and used only at the end to measure overfitting of the synonyms
  and the threshold.

## 🚀 How to reproduce it

```powershell
powershell -ExecutionPolicy Bypass -File .\evaluar_en_mi_pc.ps1      # everything, resumable (~3 h on CPU)
```

Without Ollama (tests and demo with the recordings):

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe ..\scripts\artifacts.py fetch --project rag-ley-laboral-ecuador   # recorded embeddings
.\.venv\Scripts\python.exe -m pytest -q                                   # 30 tests
$env:RAG_PROVEEDOR = "grabado"; .\.venv\Scripts\streamlit run app/streamlit_app.py
```

Step by step, the API and interview questions: [`docs/GUIA_PASO_A_PASO.md`](docs/GUIA_PASO_A_PASO.md) (Spanish).

```
rag-ley-laboral-ecuador/
├── descargar_datos.py           official PDFs → data/raw/ (not in Git)
├── src/rag_laboral/
│   ├── extraer.py               PDF → 627 articles with title/chapter/paragraph, notes apart
│   ├── texto.py                 tokens, synonyms v1/v2, window of a long article
│   ├── indexar.py               bge-m3 embeddings (resumable)
│   ├── recuperar.py             BM25 · vector · RRF · re-ranker
│   ├── generar.py               prompt, pydantic schema, citation check, threshold
│   ├── llm.py                   Ollama client with recording by fingerprint
│   ├── evaluar_recuperacion.py  Recall@k and MRR by method and variant
│   ├── evaluar_generacion.py    exact citation, refusal, threshold, faithfulness
│   └── graficos.py
├── data/articulos.jsonl         chunked corpus (in Git)
├── data/indice/                 float16 embeddings (artifacts-v1 release) + recorded re-ranker scores
├── data/grabacion_llm.jsonl     145 qwen2.5:7b answers
├── data/evaluacion/preguntas.csv
├── api/main.py · app/streamlit_app.py
├── reports/                     *.json/*.csv with every figure, charts and screenshots
└── tests/                       30 tests, no Ollama or internet
```

## Limitations

- A single model (7B) on CPU: ~47 s per answer. With a GPU or a 3B model it drops several times; with 14B faithfulness would
  probably improve (not measured).
- The questions were written by a single person reading the articles: biased toward wordings that resemble the legal text. Real
  users will ask worse (that is why the synonyms exist).
- Faithfulness was judged on 50 answers, without a second reviewer.
- The law changes: after every amendment it has to be re-downloaded, re-indexed and the evaluation re-run.

## License

The **code** is MIT (see [`LICENSE`](LICENSE)). The **data** keep their own condition: the texts of the Labor Code and the
Constitution are official norms free to use, downloaded from the public sources in the table above (the PDFs are not stored in
Git; `descargar_datos.py` downloads them and checks their SHA-256).
