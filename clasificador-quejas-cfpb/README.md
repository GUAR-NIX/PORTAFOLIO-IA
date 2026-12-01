🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 📨 Routing financial complaints: TF-IDF vs. embeddings vs. LLM, cascade and urgency

Do you need a **local LLM** to route financial complaints to the right desk, or is a **TF-IDF + logistic regression** enough?
This project measures it with **50,568 real CFPB complaints** (*Consumer Financial Protection Bureau*, US; original texts **in
English**) with a **temporal split** (train on older complaints, test on recent ones), compares 5 approaches and 2 cascades **on
the same 300 complaints**, detects **urgency** (fraud, foreclosure, repossession, legal threats) and tests the transfer to
**Spanish**. Everything runs locally on CPU with Ollama (`qwen2.5:7b`, `bge-m3`), with a FastAPI API and a Streamlit app.

> The figures in the Spanish README are written by `python -m quejas.informe` from `reports/resultados.json` and a test checks that
> they match; this English page is a translation of the same run.

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-qwen2.5%3A7b%20%C2%B7%20bge--m3-000000)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF%20%C2%B7%20LR-F7931E?logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)

---

## 🎯 Conclusions

1. **With no examples the LLM clearly loses; with 6 examples it reaches the level of the cheap classifiers, without beating
   them.** On the same 300 recent complaints: TF-IDF + LR **0.825** (95% CI 0.779–0.865), zero-shot LLM **0.695**
   (0.643–0.742), few-shot LLM **0.799** (0.754–0.842). Going from 0 to 6 examples raises Macro-F1 by +0.104 (paired CI 0.059 to
   0.152). TF-IDF's advantage over the few-shot LLM (+0.027, CI -0.022 to 0.075) is **not distinguishable** with 300 complaints:
   you cannot say which one is better, only that TF-IDF takes 0.10 ms per complaint and the LLM 12.3 s.
2. **Why the zero-shot fails (confusion matrix):** it sends to "credit reporting" complaints that the CFPB filed under another
   desk: Debt collection → Credit reporting and bureaus (19 complaints, 20% of its errors); Credit and prepaid cards → Credit
   reporting and bureaus (16 complaints, 17% of its errors); Credit and prepaid cards → Bank accounts and transfers (6
   complaints, 6% of its errors). Collection and card complaints often mention the credit report, but the CFPB label follows the
   product the consumer chose. With 6 examples that bias goes down, although collection → reporting is still its most frequent
   error.
3. **The cascade does not make anything worse and may help a little, but that is not proven.** With the threshold set on
   validation, 23.3% of the complaints reach the LLM; the cascade with few-shot reaches 0.842 (0.799–0.880) vs. 0.825 for TF-IDF
   alone: +0.017 (CI -0.018 to 0.051, not distinguishable), with ~2.9 s mean latency. With zero-shot: 0.830 (not
   distinguishable from TF-IDF).
4. **Temporal drift is real and measurable:** the same TF-IDF drops from 0.846 (same period as training) to 0.774 on recent
   complaints (difference -0.072, CI -0.087 to -0.056). A random split would have overestimated production performance.
5. **With few labels, embeddings; with hundreds, TF-IDF is enough.** With 10 examples per desk, bge-m3 + LR gives 0.703 and
   TF-IDF 0.635; with 300 per desk, 0.798 vs. 0.820. TF-IDF with all 25,722 complaints (0.825) barely improves over TF-IDF with
   1,800 (0.820): on recent complaints the limit is drift and label ambiguity, not the amount of data.
6. **Urgency: no detector is good yet.** On the 10,770 recent complaints, TF-IDF + LR reaches F1 0.407 (precision 46.8%, recall
   36.0%) and the rules 0.263. The common set has only 26 urgent complaints: the differences between TF-IDF, rules and the LLM
   fall within their intervals.
7. **Spanish:** on 60 translated real complaints, TF-IDF drops from 52 to 29 hits (its vocabulary is English); bge-m3 + LR goes
   from 49 to 42 and the few-shot LLM from 48 to 43. With 60 complaints, bge-m3 + LR and the few-shot LLM cannot be told apart;
   what is clear is that a TF-IDF trained in English is useless for complaints in Spanish.

---

## 🧠 Architecture

```mermaid
flowchart LR
    C["CFPB complaints<br/>50,568 with a narrative"] --> M["Cleaning (XXXX masks)<br/>product → 6 desks<br/>urgency label"]
    M --> P["Temporal split<br/>train to 03-2017 · val Apr-Sep 2017<br/>test from Oct 2017"]
    P --> T["TF-IDF + LR<br/>calibrated probability (T)"]
    P --> E["bge-m3 + LR<br/>1,800 examples"]
    P --> L["LLM qwen2.5:7b<br/>zero-shot / few-shot<br/>logprobs"]
    T --> D{"confidence<br/>≥ τ = 0.704?"}
    D -->|yes| R["Desk = TF-IDF<br/>(cheap)"]
    D -->|no| L2["The LLM decides<br/>few-shot (expensive)"]
    L2 --> R2["Desk = LLM"]
    T --> A{"confidence ≥<br/>abstention τ?"}
    A -->|no| H["Human triage"]
    M --> U["Urgency: rules + TF-IDF<br/>(2nd task)"]
    R & R2 & H & U --> S["FastAPI API · Streamlit app"]
```

The cascade threshold, the calibration temperature, the abstention threshold and the urgency threshold are chosen on
**validation** and reported on **test**; each piece is evaluated separately on the same complaints.

---

## 📌 The problem and the data

A financial institution receives free-text complaints that must reach one of **6 desks**. The desks are **my own grouping** of
the CFPB products (not an official taxonomy); their names are translated here from the Spanish used in the code:

| CFPB product | Desk (own grouping) | Rows in the Parquet |
| --- | --- | ---: |
| `Credit reporting, credit repair services, or other personal consumer reports` | Credit reporting and bureaus | 12,335 |
| `Credit reporting` | Credit reporting and bureaus | 7,947 |
| `Debt collection` | Debt collection | 15,611 |
| `Mortgage` | Mortgages and home loans | 11,014 |
| `Credit card` | Credit and prepaid cards | 4,650 |
| `Credit card or prepaid card` | Credit and prepaid cards | 2,698 |
| `Prepaid card` | Credit and prepaid cards | 346 |
| `Bank account or service` | Bank accounts and transfers | 3,707 |
| `Checking or savings account` | Bank accounts and transfers | 1,696 |
| `Money transfer, virtual currency, or money service` | Bank accounts and transfers | 744 |
| `Money transfers` | Bank accounts and transfers | 388 |
| `Student loan` | Student, auto and consumer loans | 4,231 |
| `Consumer Loan` | Student, auto and consumer loans | 2,358 |
| `Vehicle loan or lease` | Student, auto and consumer loans | 659 |
| `Payday loan, title loan, or personal loan` | Student, auto and consumer loans | 509 |
| `Payday loan` | Student, auto and consumer loans | 445 |
| `Other financial service` | *(excluded)* | 72 |
| `Virtual currency` | *(excluded)* | 6 |

- **Origin:** a public Parquet mirror of the CFPB data (69,416 rows). 50,568 narratives of 15 to 260 words are kept, with no
  duplicates, received between 2015-03-19 and 2018-04-25. The CFPB masks personal data with `XXXX`; those masks are removed
  before TF-IDF.
- **Temporal split** (not random): complaints are sorted by date received.

| Desk | train | same-period holdout | val | test |
| --- | ---: | ---: | ---: | ---: |
| Credit reporting and bureaus | 5,481 | 663 | 5,066 | 4,747 |
| Debt collection | 6,955 | 805 | 2,339 | 2,436 |
| Mortgages and home loans | 4,324 | 503 | 886 | 781 |
| Credit and prepaid cards | 3,131 | 343 | 936 | 995 |
| Bank accounts and transfers | 2,417 | 298 | 739 | 969 |
| Student, auto and consumer loans | 3,414 | 388 | 1,110 | 842 |

- **train** (25,722): received up to 2017-03-31, with the CFPB's old product list.
- **same-period holdout** (3,000): drawn from that same period; used to measure drift.
- **val** (11,076, April–September 2017): **every** threshold and the calibration are chosen here.
- **test** (10,770, from October 2017). Within test, the **common set**: 300 complaints balanced by desk that **every** approach
  is evaluated on, including the LLM.
- `bge-m3 + LR` is trained on 1,800 complaints (300 per desk) from train because each embedding costs ~0.8 s on this CPU (25,722
  would take ~6 h); the learning curve shows how much is lost because of that.

---

## 🏆 Results on the common set (300 recent, balanced complaints)

| Approach | Macro-F1 (95% CI) | Accuracy (95% CI) | Top-2 | Brier | CPU latency |
| --- | ---: | ---: | ---: | ---: | ---: |
| TF-IDF + LR (25,722 ex.) | **0.825** (0.779–0.865) | 82.7% (78.3%–86.7%) | 93.3% | 0.255 | 0.10 ms |
| TF-IDF + LR (1,800 ex.) | **0.820** (0.773–0.860) | 82.0% (77.3%–86.0%) | 93.7% | 0.284 | 0.09 ms |
| Zero-shot bge-m3 prototypes | **0.690** (0.639–0.737) | 69.3% (64.3%–74.3%) | 83.7% | 0.532 | 789 ms |
| bge-m3 + LR (1,800 ex.) | **0.798** (0.752–0.842) | 80.0% (75.7%–84.7%) | 90.0% | 0.298 | 789 ms |
| Zero-shot LLM (qwen2.5:7b) | **0.695** (0.643–0.742) | 69.0% (63.7%–74.0%) | 84.3% | 0.599 | 13.9 s |
| Few-shot LLM (qwen2.5:7b, 6 ex.) | **0.799** (0.754–0.842) | 80.0% (75.7%–84.3%) | 89.3% | 0.399 | 12.3 s |
| Cascade TF-IDF → zero-shot LLM | **0.830** (0.787–0.867) | 83.0% (78.7%–87.0%) | 90.7% | 0.315 | 3.3 s |
| Cascade TF-IDF → few-shot LLM | **0.842** (0.799–0.880) | 84.3% (80.3%–88.3%) | 91.7% | 0.284 | 2.9 s |

95% CI by bootstrap (1,000 complaint resamples). Multiclass Brier: lower is better (0 = perfect). The LLM's probabilities come from
the **logprobs** of the category's first token. Latencies on a CPU with no GPU and another process using Ollama at the same time:
they are orders of magnitude.

**Paired differences** (the same complaints in each resample; "not distinguishable" = the CI includes 0):

| Comparison (Macro-F1 A − B) | Difference | Paired 95% CI | Distinguishable? |
| --- | ---: | ---: | ---: |
| TF-IDF + LR (25,722 ex.) − zero-shot LLM (qwen2.5:7b) | +0.131 | [0.072 to 0.190] | yes |
| TF-IDF + LR (25,722 ex.) − few-shot LLM (qwen2.5:7b, 6 ex.) | +0.027 | [-0.022 to 0.075] | **no** |
| Few-shot LLM (qwen2.5:7b, 6 ex.) − zero-shot LLM (qwen2.5:7b) | +0.104 | [0.059 to 0.152] | yes |
| bge-m3 + LR (1,800 ex.) − zero-shot LLM (qwen2.5:7b) | +0.104 | [0.046 to 0.164] | yes |
| bge-m3 + LR (1,800 ex.) − few-shot LLM (qwen2.5:7b, 6 ex.) | −0.000 | [-0.047 to 0.046] | **no** |
| TF-IDF + LR (25,722 ex.) − bge-m3 + LR (1,800 ex.) | +0.027 | [-0.012 to 0.065] | **no** |
| bge-m3 + LR (1,800 ex.) − TF-IDF + LR (1,800 ex.) | −0.021 | [-0.063 to 0.021] | **no** |
| Cascade TF-IDF → few-shot LLM − TF-IDF + LR (25,722 ex.) | +0.017 | [-0.018 to 0.051] | **no** |
| Cascade TF-IDF → zero-shot LLM − TF-IDF + LR (25,722 ex.) | +0.005 | [-0.031 to 0.040] | **no** |
| TF-IDF + LR (25,722 ex.) − zero-shot bge-m3 prototypes | +0.136 | [0.079 to 0.189] | yes |

| Approach comparison | Learning curve |
|---|---|
| ![Comparison](reports/figures/02_comparacion_enfoques.png) | ![Few-shot](reports/figures/03_curva_few_shot.png) |

| Examples per desk | Total | bge-m3 + LR | TF-IDF + LR |
| --- | ---: | ---: | ---: |
| 2 | 12 | 0.459 ± 0.016 | 0.394 ± 0.059 |
| 5 | 30 | 0.598 ± 0.046 | 0.520 ± 0.027 |
| 10 | 60 | 0.703 ± 0.023 | 0.635 ± 0.008 |
| 30 | 180 | 0.753 ± 0.012 | 0.712 ± 0.021 |
| 100 | 600 | 0.790 ± 0.006 | 0.778 ± 0.003 |
| 300 | 1,800 | 0.798 ± 0.000 | 0.820 ± 0.000 |

### Cheap → LLM cascade

TF-IDF + LR decides when its **calibrated** probability is ≥ 0.704; otherwise, the LLM decides. The threshold was set on
validation so that the 25% with the lowest confidence go to the LLM; on test 23.3% reached the LLM. The curve below sweeps every
threshold on the test set: it shows the shape (the few-shot never drops below TF-IDF alone until it receives more than half the
complaints; the zero-shot does), not where to pick the point, because picking it there would be tuning on the test.

![Cascade](reports/figures/06_cascada_tfidf_llm.png)

### Where do they go wrong?

![Confusion matrices](reports/figures/05_matrices_confusion.png)

Most frequent confusions of the zero-shot LLM: Debt collection → Credit reporting and bureaus (19 complaints, 20% of its errors);
Credit and prepaid cards → Credit reporting and bureaus (16 complaints, 17% of its errors); Credit and prepaid cards → Bank
accounts and transfers (6 complaints, 6% of its errors). Of TF-IDF: Credit reporting and bureaus → Student, auto and consumer
loans (6); Debt collection → Credit reporting and bureaus (6); Credit and prepaid cards → Bank accounts and transfers (6).

---

## 🧭 LLM confidence: why the one the LLM writes is not used

Asking the LLM for a `confianza` (confidence) field in the JSON was tested: **53 of 54 responses said 0.99**
(`data/experimento_confianza_autodeclarada.jsonl`), so it was useless for any decision. Instead, four signals were compared by
their AUROC for separating the LLM's hits from its errors (0.5 = chance):

| Signal | AUROC (zero-shot LLM) | AUROC (few-shot LLM) |
| --- | ---: | ---: |
| Token probability (LLM logprobs) | 0.61 | 0.66 |
| Agreement zero-shot = few-shot | 0.76 | 0.57 |
| Agreement LLM = TF-IDF | 0.83 | 0.76 |
| TF-IDF calibrated probability | 0.61 | 0.71 |

![Signals](reports/figures/08_senales_confianza_llm.png)

- The probability from the LLM's **logprobs** does vary (it is not always 0.99), but it separates hits from errors poorly (AUROC
  0.61 in zero-shot and 0.66 in few-shot): 66.3% of the zero-shot responses have probability ≥ 0.99, including many wrong ones.
- The best alarm is **disagreement with TF-IDF** (AUROC 0.83 / 0.76). Agreement between zero-shot and few-shot helps for the
  zero-shot (0.76) but barely for the few-shot (0.57): when they disagree (62 complaints), the few-shot is right 69.4% of the time.
- **That is why the cascade and abstention use the cheap classifier's calibrated probability**: it is computed for every
  complaint before calling the LLM, it is calibrated and its threshold is chosen on validation without spending calls, and on
  test it behaves as it says (reliability curve close to the diagonal). Several LLM samples would cost several more calls per
  complaint (and with temperature 0 they would return the same).

---

## 📉 Temporal drift

TF-IDF + LR trained on complaints up to March 2017: Macro-F1 **0.846** (0.832–0.859) on the same-period holdout vs. **0.774**
(0.765–0.783) on the 10,770 complaints from October 2017. Difference -0.072 (95% CI -0.087 to -0.056). The drop coincides with the
April 2017 change, when the CFPB renamed the products and issues on its form (the desks absorb the new names); I did not separate
how much is due to that and how much to other changes (companies, new topics such as cryptocurrencies).

![Drift](reports/figures/04_deriva_temporal.png)

| Quarter received | Complaints | Macro-F1 | Accuracy |
| --- | ---: | ---: | ---: |
| 2017Q2 | 4,866 | 0.806 | 81.1% |
| 2017Q3 | 6,210 | 0.793 | 81.6% |
| 2017Q4 | 5,206 | 0.774 | 78.3% |
| 2018Q1 | 5,054 | 0.778 | 78.6% |
| 2018Q2 | 510 | 0.731 | 77.3% |

| Desk | F1 same period | F1 recent | Change |
| --- | ---: | ---: | ---: |
| Credit reporting and bureaus | 0.880 | 0.807 | −0.073 |
| Debt collection | 0.864 | 0.791 | −0.073 |
| Mortgages and home loans | 0.918 | 0.858 | −0.060 |
| Credit and prepaid cards | 0.788 | 0.700 | −0.088 |
| Bank accounts and transfers | 0.815 | 0.822 | +0.007 |
| Student, auto and consumer loans | 0.812 | 0.668 | −0.144 |

Note: the same-period holdout has a different desk mix from the recent complaints ("credit reporting" grows in 2018); Macro-F1
averages per desk and dampens that effect, but does not remove it.

---

## 🎚️ Calibration, abstention threshold and Brier

bge-m3 + LR (1,800 training complaints) has a Brier of 0.307 uncalibrated; its optimal temperature on validation is T = 0.82
(< 1: the model is **underconfident**, its mean confidence is 72.4% with 80.0% accuracy) and calibration lowers it to 0.298 (ECE
0.079 → 0.046). A regularized linear classifier trained on few complaints tends to flatten its probabilities. TF-IDF is already
calibrated (T = 0.96, Brier 0.256 → 0.255). The LLM cannot be calibrated without spending calls on validation: its Brier is 0.599
(zero-shot) and 0.399 (few-shot) and it is overconfident.

![Reliability](reports/figures/07_curvas_confiabilidad.png)

**Abstention to human triage.** With 14 USD per misrouted complaint and 3.50 USD to review one by hand, the minimum-cost threshold
was chosen on validation and applied on test: for TF-IDF + LR, τ = 0.75 automates 72.3% of the complaints with 91.7% accuracy
(without abstention: 82.7%) and saves 25.5% of the cost. For bge-m3 + LR, τ = 0.78: 60.3% automated, 91.7% accuracy, 25.4%
saving.

---

## 🚨 Second task: urgency

"Urgent" = on the CFPB form the consumer chose an issue of fraud or identity theft, foreclosure risk (including "Loan
modification, collection, foreclosure" and "Struggling to pay mortgage"), vehicle repossession, or threats of arrest, garnishment
or a lawsuit without notice (7.6% of the corpus). The label does not come from the text, so it measures the detectors
independently, but it is noisy.

| Detector | Set | Complaints (urgent) | Precision | Recall (95% CI) | F1 (95% CI) | PR-AUC |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Rules (keywords) | full recent | 10,770 (642) | 16.9% | 59.3% (55%–63%) | **0.263** (0.242–0.284) | — |
| TF-IDF + LR (threshold on val) | full recent | 10,770 (642) | 46.8% | 36.0% (32%–40%) | **0.407** (0.369–0.444) | 0.411 |
| Rules (keywords) | common | 300 (26) | 28.6% | 69.2% (50%–87%) | **0.404** (0.264–0.524) | — |
| TF-IDF + LR (threshold on val) | common | 300 (26) | 60.9% | 53.8% (35%–75%) | **0.571** (0.389–0.733) | 0.556 |
| Zero-shot LLM (qwen2.5:7b) | common | 300 (26) | 37.5% | 46.2% (26%–66%) | **0.414** (0.238–0.556) | 0.273 |
| Few-shot LLM (qwen2.5:7b, 6 ex.) | common | 300 (26) | 38.0% | 73.1% (55%–89%) | **0.500** (0.355–0.632) | 0.386 |

![Urgency](reports/figures/09_urgencia.png)

| Type (CFPB issue) | Urgent complaints in test | TF-IDF recall | Rules recall |
| --- | ---: | ---: | ---: |
| Legal threat / garnishment | 74 | 18.9% | 60.8% |
| Foreclosure / modification | 220 | 65.9% | 58.2% |
| Fraud / identity theft | 311 | 23.2% | 59.8% |
| Vehicle repossession | 37 | 0.0% | 59.5% |

By type (table above): the rules find more cases of fraud, repossession and legal threats, at the cost of flagging many complaints
that are not urgent; TF-IDF is more precise and finds more foreclosure cases (the most frequent type in training), but misses the
minority types. For production it would make sense to combine both (flag if either flags) and hand-review a sample of the label,
which is a noisy proxy.

---

## 🌎 Spanish

The 60 Spanish complaints are **translations of real complaints** from the common set (the first ~80 words), with their CFPB
label, made with Claude (a different model from qwen2.5:7b, so as not to favor it) and without review by a professional
translator. Translations of real complaints were chosen rather than texts written by an AI, which would be cleaner and easier. No
model saw Spanish in training.

| Approach (not trained in Spanish) | Hits in English | Hits in Spanish | Accuracy in Spanish (95% CI) |
| --- | ---: | ---: | ---: |
| TF-IDF + LR (25,722 ex.) | 52/60 | 29/60 | 48.3% (35%–60%) |
| Zero-shot bge-m3 prototypes | 38/60 | 38/60 | 63.3% (50%–75%) |
| bge-m3 + LR (1,800 ex.) | 49/60 | 42/60 | 70.0% (57%–80%) |
| Zero-shot LLM (qwen2.5:7b) | 37/60 | 35/60 | 58.3% (47%–72%) |
| Few-shot LLM (qwen2.5:7b, 6 ex.) | 48/60 | 43/60 | 71.7% (60%–82%) |
| Cascade TF-IDF → few-shot LLM | 51/60 | 43/60 | 71.7% (58%–83%) |

![Spanish](reports/figures/10_transferencia_espanol.png)

- **TF-IDF** gets 29 of 60 right in Spanish vs. 52 with the same complaints in English: its vocabulary was learned in English and
  is barely shared with Spanish.
- **bge-m3 + LR** (42/60) and the **few-shot LLM** (43/60) keep most of their performance; their intervals (57%–80% and 60%–82%)
  overlap almost completely, so there is no winner. The zero-shot LLM gets 35/60.
- In the **cascade**, 80% of the Spanish complaints get low confidence from TF-IDF and go to the LLM (vs. 28% of the same
  complaints in English), so the cascade protects itself: it gets 43/60.
- An asymmetry to keep in mind: the Spanish version translates the first ~80 words, while the models see up to 110 words of the
  English original.

---

## 🖥️ App, API and reproduction

```powershell
streamlit run app/app_streamlit.py     # paste a complaint: route (TF-IDF → LLM or triage), decision and urgency
uvicorn api.main:app --reload          # /clasificar, /enrutar (cascade + urgency), /enrutar_lote
python ..\scripts\artifacts.py fetch --project clasificador-quejas-cfpb   # trained model and embeddings from the release
powershell -ExecutionPolicy Bypass -File .\evaluar_en_mi_pc.ps1   # reproduces everything from the recordings, no Ollama
```

Detailed guide: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish) · Card: **[MODEL_CARD.md](MODEL_CARD.md)**
(Spanish)

The slow runs (embeddings and LLM) are **resumable** and recorded: the LLM responses live in `data/` and the trained model and the
embeddings are in the repository's [`artifacts-v1` release](https://github.com/GUAR-NIX/PORTAFOLIO-IA/releases/tag/artifacts-v1).
The evaluation, `pytest`, the API and the app run without Ollama. The Spanish README, the card and the guide are generated with
`python -m quejas.informe` and a test checks that their figures match `reports/resultados.json`.

```text
├── descargar_datos.py          CFPB download, product → desk mapping, urgency and temporal splits
├── data/                       recorded LLM responses, few-shot examples, translated complaints (embeddings: release)
├── src/quejas/
│   ├── grabar.py               resumable runs against Ollama (embeddings, zero/few-shot LLM)
│   ├── llm.py                  Ollama client, prompt, JSON Schema and probabilities from logprobs
│   ├── modelos.py              TF-IDF, bge-m3, LLM, cascade, temperature calibration, urgency
│   ├── evaluacion.py           bootstrap CIs, paired differences, Brier, ECE, AUROC, abstention
│   ├── entrenar.py             full pipeline → reports/ and models/
│   ├── informe.py              generates README, MODEL_CARD and guide from reports/resultados.json
│   └── predecir.py             route of one complaint (used by the API and the app)
├── api/main.py · app/app_streamlit.py
├── notebooks/                  3 executed notebooks (data and drift · comparison and cascade · urgency, Spanish and API)
└── tests/                      pytest tests (no Ollama)
```

**Code and data:** the **code** is MIT (see [`LICENSE`](LICENSE)); the **data** (the CFPB's Consumer Complaint Database) are in
the public domain and are downloaded with `descargar_datos.py`; the 60 Spanish complaints are my own translations of real
complaints and are published under the same condition as their source.

**Source:** Consumer Complaint Database — CFPB (public domain): <https://www.consumerfinance.gov/data-research/consumer-complaints/>
· Parquet mirror: <https://huggingface.co/datasets/milesbutler/consumer_complaints>.

---

**Erick Guarnizo** · portfolio project (AI and NLP)
