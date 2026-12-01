🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🔎 Aspect-based sentiment in Amazon reviews: rules vs. embeddings vs. a local LLM

**What** do customers of phones and accessories complain about, and **how much does it cost** the brands in stars? For each review
the system extracts the aspects it mentions (battery, charging, screen, sound, quality, fit, design, protection, price, shipping,
customer service, ease of use) with their polarity and the **verbatim quote** that justifies it. **Three approaches** were compared
against **700 hand-labeled reviews** (including 80 in Spanish) and the most cost-effective one was applied to **55,082 reviews** of
320 products from Amazon Reviews 2023. Everything runs **locally and for free** on a PC with no GPU.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF%20%2B%20LR-F7931E?logo=scikitlearn&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-qwen2.5%3A7b%20%C2%B7%20bge--m3-000000)
![pydantic](https://img.shields.io/badge/pydantic-structured%20output-E92063)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-46%20passing-success)

![App: the three approaches against the hand-made label](reports/app/01_comparar_enfoques.jpg)

---

## 🏆 Results (test: 320 hand-labeled reviews, 546 aspect mentions)

| Approach | Aspect detection F1 | Aspect + polarity F1 | Polarity accuracy ¹ | Overall sentiment accuracy | Cost per review (CPU) | 55 thousand reviews |
|---|---:|---:|---:|---:|---:|---:|
| **1 · Classic**: pattern dictionary + TF-IDF + logistic regression | 0.722 (0.70–0.75) | 0.550 (0.51–0.59) | 0.762 | 0.797 | **1.4 ms** | **~2 min** |
| **2 · Embeddings** `bge-m3` + logistic regressions | **0.739** (0.71–0.77) | 0.621 (0.58–0.65) | 0.841 | **0.816** | 0.97 s | ~15 h |
| **3 · LLM** `qwen2.5:7b`, pydantic structured output | 0.688 (0.65–0.72) | **0.629** (0.59–0.66) | **0.914** | 0.694 | 19.5 s | ~12 days |

In parentheses, the 95% CI by review bootstrap. ¹ On the aspects the approach detected correctly: it isolates polarity from
detection.

| Spanish part (80 reviews; **no approach was tuned with Spanish**) | Aspect F1 | Polarity | Overall |
|---|---:|---:|---:|
| Classic (English patterns + TF-IDF) | 0.50 (0.40–0.59) | 0.84 | 0.93 |
| Embeddings (bge-m3 is multilingual; trained on English dev) | **0.70** (0.63–0.77) | 0.91 | 0.91 |
| LLM | 0.69 (0.61–0.77) | **0.96** | 0.58 |

| Label quality (2nd pass over 160 test reviews, another order, without looking at the 1st) | |
|---|---:|
| Aspect F1 between passes | 0.96 |
| Mean kappa per aspect (present / absent) | 0.96 (0.92–1.00) |
| Kappa of the polarity of the common aspects | 0.96 |
| Kappa of the overall sentiment | 0.97 |

| | | |
|---|---|---|
| ![Comparison](reports/figures/01_comparacion_enfoques.png) | ![By aspect](reports/figures/02_f1_por_aspecto.png) | ![Cost](reports/figures/03_costo_vs_calidad.png) |

### Which approach and why

- **None dominates.** In aspect detection the three confidence intervals overlap (embeddings 0.71–0.77, classic 0.70–0.75, LLM
  0.65–0.72): with 320 reviews it cannot be claimed that one detects better than another; the highest point estimate is the
  embeddings'. The LLM gets polarity right (0.91) but **detects fewer aspects** (recall 0.68 vs. 0.78) and is the worst at overall
  sentiment.
- **The classic approach is 0.02 F1 behind in detection (within the CI)** at a cost **690 times lower** than the embeddings and
  ~14,000 times lower than the LLM. Its weak point is polarity (0.76): in the findings it is corrected with the precision and recall
  measured per aspect on the test.
- **That is why the classic approach is the one chosen** for the 55,082 reviews (2.2 min). Running the LLM would take ~12 days of
  CPU and it would not be better at detecting what is being talked about.
- **In Spanish** the classic approach drops to 0.50 (its patterns are in English) and the embeddings stay at 0.70 without a single
  Spanish example: for a Spanish-speaking market, approach 2 is the option.

### 🔍 What I learned from the errors

- **The LLM confuses "generic praise" with an aspect and vice versa.** It omits `precio` (price) when the review says "great price"
  (F1 0.55 on price, vs. 0.89 for the embeddings) and sometimes invents `calidad` (quality) in "works great". The guide defines it;
  a 7B model does not always follow it.
- **The LLM says "neutral" on positive reviews.** On 63 of 137 positive test reviews it answered `neutro` (overall accuracy 0.39 on
  4★ reviews). It applies the rule "neutral = mixed with no clear side" to any review with a "but". It already showed in dev (10 of
  17) and I did not iterate on the prompt so as not to pay another 2 h of CPU: it is the first pending improvement.
- **A prompt in English made the LLM translate.** I asked for a "verbatim quote, in English, not translated"; with Spanish reviews
  the model translated the quote: 21 of 96 quotes are not verbatim (vs. 16 of 529 = 3% in English). It does not affect the aspect
  metrics, but it breaks the per-quote audit.
- **The classic approach is as good as its patterns.** In dev, tuning the rules by looking at the errors raised its F1 from 0.65 to
  0.76; on test it ended at 0.72 (expected when going from seen to unseen data). "Charge" appears in almost every charger review
  even when charging is not being judged: the classic approach over-detects `carga` (charging) (precision 0.59 on test, recall
  1.0).
- **300 examples are enough for a classifier on embeddings.** With the dev quotes as clause labels (1,203 clauses, 557 with an
  aspect) plus 3,000 reviews with stars as weak supervision, approach 2 matches the LLM on almost everything except polarity (with
  overlapping CIs on detection and better on overall sentiment), at 1/20 of the cost.

## 📈 Business findings (55,082 reviews, 2010–2023)

![Complaints and praise by aspect](reports/figures/04_aspectos_quejas_elogios.png)

| Finding | Figure |
|---|---|
| Reviews that give an opinion on at least one aspect / that have at least one complaint | **79%** / **23%** |
| Most frequent complaint: **quality and durability** ("it broke", "it stopped working", "it turned yellow") | **9.6%** of reviews (corrected) |
| Second: **fit and compatibility** (does not fit, falls off the mount, does not work with my model) | 5.8% corrected · the model **underestimates** it (recall 0.63) |
| Type with the most / fewest reviews with a complaint | **Phones 28.6%** · Cases 17.2% |
| Each type has "its" complaint | chargers → **charging 14.8%** · headphones → **sound 10.0%** · car mounts → **fit 10.0%** · screen protectors → **quality 12.9% and protection 10.0%** · phones → **customer service 5.1%** (≥ 3× any other type) |
| Product with the most complaints (≥ 150 reviews) | *zoyuzan*'s USB-C → Lightning adapter: **56%** of reviews with a complaint, 2.3★ |
| Brand with the best and worst quality balance (praise − complaints, ≥ 600 reviews) | **Spigen +18.6** points · **yootech −3.7** · Samsung −1.2 · Ailun −1.0 |
| Quality complaints **within the same product**, 2016 → 2022–2023 | **7.6% → 10.5%** (the trend is not just a change in the product mix) |
| Stars associated with each complaint, using the 620 **hand-labeled** reviews | protection **−2.1★** · shipping −1.8 · quality −1.7 · customer service −1.6 · price −1.5 · fit −1.4; praise adds ≤ 0.5★ |

| | |
|---|---|
| ![Type × aspect](reports/figures/05_quejas_tipo_aspecto.png) | ![Brands](reports/figures/08_marcas_calidad.png) |
| ![Stars](reports/figures/06_quejas_vs_estrellas.png) | ![By year](reports/figures/07_quejas_por_anio.png) |

**Business reading.** Each complaint (except design) is associated with 1–2 fewer stars; praise adds half a star at most: with
cheap accessories the customer takes for granted that "it works" and punishes when it does not. What sinks the rating most is not
what is most frequent: **protection** problems (the protector did not save the screen) and **shipping** problems (it arrived used,
broken or incomplete) are rare but cost almost 2 stars; **quality** is frequent *and* expensive. For a seller of protectors and
chargers, durability and compatibility are the two levers.

### Honest reading

- **The business figures are detections from a model with F1 0.72**, not exact counts. That is why the "corrected" column uses the
  test's per-aspect precision/recall (only with ≥ 10 support mentions); the correction is per aspect, not specific to complaints.
- **The model's complaint–stars relationship is partly circular**: its polarity classifier learned from the stars. The version I
  cite is the one from the **620 reviews labeled without seeing the stars** (weighted regression to undo the stratified sampling);
  it gives the same order and larger effects (the model's noise dampens them). It is association, not causation.
- **Intra-annotator, not inter-annotator, agreement.** I labeled both passes: 0.96 measures consistency with the guide, not
  whether another person would assign the same (in ABSA, agreement between people is usually 0.7–0.8).
- **The test is stratified by stars** (20% 1★ instead of 12%) and limited to reviews of 5–150 words (90% of the total), to have
  enough complaints. The per-star metrics are in `reports/evaluacion.json`.
- **A sample, not a census.** The 40 most-rated products of 8 types and up to 200 reviews per product (reservoir sampling): a
  brand's balance reflects *those* products, not its whole catalog.
- **LLM cost on a shared CPU.** 19.5 s per review (median 18 s, p90 33 s, 108 output tokens) on a Ryzen 5 4600G; with a GPU it
  would be ~10× faster and the cost conclusion would change in scale, not in order.

## 🧠 Architecture

```mermaid
flowchart LR
    HF["Amazon Reviews 2023<br/>Hugging Face · 13 GB"] -->|HTTP Range streaming<br/>reservoir per product| R["55,082 reviews<br/>320 products · 8 types"]
    R --> M["Stratified sample<br/>dev 300 · test 320 · Spanish 80"]
    M -->|hand labeling<br/>12-aspect guide| V["Truth<br/>aspect · polarity · quote"]
    M --> C1["1 · Regex patterns per aspect<br/>+ TF-IDF (words and characters) + LR<br/>trained with stars"]
    M --> C2["2 · bge-m3 per clause<br/>+ 12 aspect LRs + polarity LR<br/>trained with dev"]
    M --> C3["3 · qwen2.5:7b<br/>pydantic JSON Schema<br/>quote → aspect → polarity"]
    C1 & C2 & C3 --> E["Test evaluation<br/>F1 · polarity · cost · bootstrap CI"]
    V --> E
    E -->|the most cost-effective| A["Classic over the 55 thousand<br/>2.2 min"]
    A --> H["Findings: aspect × type, brand,<br/>product, year, stars"]
    H --> S["Streamlit app"]
```

| Decision | Why |
|---|---|
| **Hand-label 700 reviews without seeing the stars** | Stars do not say which aspect is mentioned or its polarity (a 5★ review complains about shipping). Without an independent truth, approaches cannot be compared. |
| **dev to tune, test only once** | Patterns, thresholds and hyperparameters were chosen on dev (5-fold cross-validation for the embeddings). The test was not looked at until the end. |
| **Clauses, not sentences** | "Love the color **but** it broke in a week" has two aspects with opposite polarity: it is cut at "but/however/pero". |
| **A verbatim quote in the LLM's output** | It allows auditing every label and counting hallucinations (3% non-verbatim quotes in English). The quote comes **before** the aspect in the schema: Ollama generates in that order and the model "reads" before deciding. |
| **Weak supervision with stars** | 54 thousand reviews with stars train the classic approach's TF-IDF and 3,000 reinforce the embeddings' polarity, without labeling more. |
| **Streaming with a reservoir** | 13 GB are read and 7 MB are kept; the file is sorted by user, so taking the first reviews would bias the sample. Resumable with `Range` (it was cut once at 1.04 GB and continued). |
| **Everything recorded** | 440 LLM responses in Git and 6,364 embeddings in the `artifacts-v1` release: the tests, the evaluation and the app run without Ollama. |
| **No raw text in the repo** | Amazon Reviews 2023 is for research use: ids, SHA-1 fingerprints and labels are stored in Git, and `python -m resenas.muestra` rebuilds the text from the download, checking each fingerprint. |
| **Regression with all complaints at once** | A review with a quality complaint usually has others; the coefficient isolates each one. Robust errors (HC1). |
| **Within-product trend** | Each product's rate is subtracted before averaging by year: it separates "the products got worse" from "different products were being sold". |

## 🚀 How to run it

Full guide for Windows and interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** · annotation guide:
**[docs/GUIA_ANOTACION.md](docs/GUIA_ANOTACION.md)** (both in Spanish)

```bash
pip install -r requirements.txt && pip install -e .
python ../scripts/artifacts.py fetch --project resenas-sentimiento-aspectos   # trained models and embeddings from the release
pytest                                           # 42 tests + 4 that activate with the download; no Ollama or network
python descargar_datos.py                        # 13 GB streamed → 7 MB (~10 min, resumable)
python -m resenas.muestra                        # rebuilds the text of the 700 labeled reviews (checks fingerprints)
python -m resenas.evaluar                        # 3 approaches on test and Spanish (uses the recordings; needs the download)
python -m resenas.aplicar                        # classic over the 55 thousand reviews (~2 min)
python -m resenas.hallazgos                      # business tables and figures
streamlit run app/streamlit_app.py               # compare approaches, evaluation, findings
RESENAS_GRABAR=1 python -m resenas.correr_llm    # run the LLM again (~2.5 h on CPU, resumable)
```

**Without Ollama:** `RESENAS_PROVEEDOR=grabado streamlit run app/streamlit_app.py`. Without the download the app works, but it does
not show the text of the test reviews (only their labeled quotes and the predictions). On Windows, everything in one command:
`powershell -ExecutionPolicy Bypass -File .\evaluar_en_mi_pc.ps1`.

## 📁 Structure

```
├── src/resenas/
│   ├── descarga.py           HTTP streaming with Range, reservoir per product, checkpoint
│   ├── preparar.py           joins reviews and products; draws dev/test and the Spanish set
│   ├── muestra.py            index of the 700 reviews (ids + fingerprints) and verified rebuild of their text
│   ├── texto.py              clauses, verbatim quotes, Spanish detector
│   ├── esquema.py            pydantic: truth = LLM output; JSON Schema for Ollama
│   ├── etiquetas.py          compact labeling format → validated JSONL
│   ├── enfoque_clasico.py    patterns per aspect + TF-IDF + logistic regression
│   ├── enfoque_embeddings.py bge-m3 cache, clause ↔ quote, classifiers
│   ├── enfoque_llm.py · llm.py   prompt, structured output, recorded mode
│   ├── correr_llm.py         resumable LLM run
│   ├── metricas.py           F1, polarity, bootstrap, kappa
│   ├── evaluar.py            dev → test → Spanish, costs, figures 01-03
│   ├── aplicar.py · hallazgos.py   55 thousand reviews → tables and figures 04-08
│   └── graficos.py
├── app/streamlit_app.py
├── data/etiquetas/           labels: dev 300 · test 320 · 2nd pass 160 · Spanish 80 (.txt and .jsonl) + indice_muestra.jsonl
├── data/grabacion_llm.jsonl  440 LLM responses · data/embeddings_etiquetadas.npz (6,364 vectors, from the release)
├── data/modelo_*.joblib      trained models (classic 8 MB, embeddings 80 KB, from the release)
├── notebooks/                01 exploration · 02 evaluation · 03 findings (executed)
├── reports/                  evaluacion.json, predictions, hallazgos/*.csv, figures, screenshots
├── tests/                    46 tests (simulated or recorded LLM); datos/ = 8 test reviews (see LEEME.md)
└── descargar_datos.py · evaluar_en_mi_pc.ps1
```

## 📚 Sources and license

- **Data:** [Amazon Reviews 2023](https://amazon-reviews-2023.github.io/) (McAuley Lab, UC San Diego) on
  [Hugging Face](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023), category *Cell Phones and Accessories*. Hou et
  al., *Bridging Language and Items for Retrieval and Recommendation*, arXiv:2403.03952 (2024). **Data license: academic and
  research use** (it is not MIT). That is why the repository **does not store the review text**: `descargar_datos.py` downloads it
  from the source and `python -m resenas.muestra` rebuilds the text of the 700 labeled ones, checking each against its SHA-1
  fingerprint. What is stored is derived from that work: ids, product metadata (type, brand, stars), the labels with their
  **quotes** (short fragments), the LLM responses, the embedding vectors, the trained models and aggregated tables. In addition,
  `tests/datos/` includes **8** full reviews only as a test fixture and with attribution (see `tests/datos/LEEME.md`).
- **Spanish:** the public `amazon_reviews_multi` dataset (which had Spanish reviews) was withdrawn from Hugging Face by Amazon in
  2023 (now in `defunct-datasets`). Instead, the ~1,360 reviews that Spanish-speaking customers wrote in Spanish on Amazon US within
  the same subset were used (2.5%; 13% in phones).
- **Models:** [Qwen2.5-7B-Instruct](https://ollama.com/library/qwen2.5) (Apache 2.0) and [BGE-M3](https://ollama.com/library/bge-m3)
  (MIT), via Ollama.
- **Code:** MIT (see `LICENSE`). The data keep their source's license, as stated above.

---

**Erick Guarnizo** · portfolio project (AI)
