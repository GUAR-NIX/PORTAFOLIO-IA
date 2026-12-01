🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🧾 Extracting PDF invoices into validated JSON (local LLM + Ecuador's SRI rules)

Turns Ecuadorian PDF invoices (digital, **scanned** or **rotated**) into structured JSON **validated with business rules**: RUC
(tax ID) and access key with check digits, items that add up to the subtotal, subtotal − discount + VAT = total, 12% or 15% VAT
depending on the date. It runs **100% locally and for free**: pypdf, the OCR that ships with Windows and `qwen2.5:7b` on Ollama,
on a PC **with no GPU**. It was compared with a regular-expression baseline on 200 synthetic invoices of 5 different layouts, one
of them **never seen** while writing the regex or the prompt.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-qwen2.5%3A7b-000000)
![pydantic](https://img.shields.io/badge/pydantic-structured%20output-E92063)
![OCR](https://img.shields.io/badge/OCR-Windows.Media.Ocr-0078D4)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-20%20passing-success)

![Unseen template](reports/app/01_plantilla_nunca_vista.png)

---

## 🏆 Results (local qwen2.5:7b, CPU)

The same sample of **50 invoices** for every method (10 per template, stratified: 20 scanned/rotated, 10 with missing fields). The
regex was also measured on all 200. In brackets, the **95% CI** (n = 50): invoice bootstrap for fields and items, Wilson interval
for perfect invoices.

| Method | Exact fields | Item F1 | 100% correct invoices | Time per invoice |
|---|---:|---:|---:|---:|
| Regex (baseline) | 81.8% [73.3–89.6] | 78.2% [68.0–86.5] | 52% [39–65] | **0.9 ms** |
| **LLM + validation + retry** (measured) | **97.5%** [96.0–98.7] | **96.1%** [91.6–99.3] | **70%** [56–81] | ~2 min |
| LLM + deterministic repairs ¹ | 98.2% [96.7–99.5] | 97.2% [93.0–100] | 82% [69–90] | ~2 min |
| **Cascade: regex → LLM only if the regex does not validate** ¹ | **98.9%** [97.8–99.8] | **97.2%** [93.0–100] | **86%** [74–93] | LLM on **46%** of the 50 (30% of the 200) ² |

¹ The repairs were written **after** seeing the run's errors: these are optimistic figures (see *Honest reading*). Also, the CIs of
the three LLM rows overlap: with 50 invoices the measured 70% cannot be told apart from the optimistic rows' 82–86%.
² The 50-invoice sample is stratified and carries more hard invoices (scanned and template E) than the 200: in the sample the regex
fails validation on 46% of the invoices and the cascade calls the LLM on those; on the 200 it is 30%.

| Where the difference shows | Regex | LLM (measured) |
|---|---:|---:|
| **Template E, never seen** (decimal comma `1.234,56`, date `23-jun-2024`, other labels), n = 10 | **0%** perfect [0–28] · item F1 **0%** | **60%** perfect [31–83] · fields 97% [95–100] · item F1 92% [74–100] |
| **Scanned or rotated** (OCR), n = 20 | **10%** perfect [3–30] | **60%** perfect [39–78] |
| Digital invoices of templates A–D (the ones it was written for) | **100%** (135/135 on the 200) | 79% (19/24 in the sample) ³ |
| Fields that are NOT printed: does it return null or invent? | 12/12 null | 11/12 null · **1 invented** |

³ Counting also the 6 digital invoices of template E, the LLM gets 23 of 30 right (77%).

| Piece | Result |
|---|---|
| Windows' native OCR | 29 invoices with no text layer · **0.33 s** per page · **7/7** rotated pages straightened |
| Validations as a traffic light (measured LLM) | 45 approved and correct · **3** flagged for review (the 3 with errors) · **2** silent errors ² |
| Retry with correction | 3 invoices retried, **0 fixed** (the 3 scanned ones with damaged OCR: see below) |
| LLM cost | mean 134 s · median 120 s · p90 205 s · 1.06 calls · 879 input and 504 output tokens |

² In validatable fields or items; they were item descriptions and the repairs bring them to 0. **Names** are not validated by any
rule: that is where the remaining silent errors are (company name 90%, customer 92%).

| | | |
|---|---|---|
| ![By field](reports/figures/01_exactitud_por_campo.png) | ![By template](reports/figures/02_por_plantilla_y_condicion.png) | ![Traffic light](reports/figures/03_validacion_semaforo.png) |

### 🔍 What I learned from the errors

- **The regex is perfect… until the format changes.** 135 of 135 digital invoices correct on the layouts I wrote it for, 0.9 ms
  each. On layout E, which I did not look at, it does not extract **a single item** (it reads `86,33` as text) and mistakes the
  company name for the "Contribuyente:" label. The LLM, without changing a line, extracts 97% of the fields.
- **The LLM gets wrong what has no rule.** On an invoice whose issuer is an individual it **swapped the issuer's and the
  customer's names**: every amount reconciled and it passed as valid. Validations protect figures and identifiers, not names.
- **"CONSUMIDOR FINAL" (end consumer) → null.** On 3 invoices the model set the ID 9999999999999 but left the name empty; on
  another it did the opposite (it set 9999999999999 as the name of a customer that was not printed: the only invented value).
- **A retry does not fix a bad read.** The 3 invoices that failed validation were scanned and OCR had damaged the text ("IVA 12%"
  → `IVA 1296`, quantities and prices of a receipt in shifted columns). Telling the model "the total does not add up" does not help
  if the right number is not in the text; on one of them, the retry moved the error from one field to another. What was valuable
  was **flagging them for human review** instead of approving them.
- **The signed discount.** Template B prints `Descuento -$3.14`; the model copied the sign and the total stopped adding up.
  Validation caught it on the first test, but the retry did not fix it either: it was solved in the schema (the discount is always
  stored as positive).

### Honest reading

- **Synthetic data.** Generating the invoices gives the exact truth of every field and allows publishing them, but they are cleaner
  than real ones (no stamps, signatures, stains, handwriting or multiple pages). The figures are a **ceiling**.
- **Two figures when I fixed things after seeing the errors.** The repairs (end consumer, quantity × price stuck to the
  description) and the punctuation normalization in the metric (`CIA. LTDA` = `Cía. Ltda.`, applied to every method) came after
  the run. That is why the "measured" row (70% perfect) is the honest figure and 82–86% is optimistic: it was designed looking at
  these same 50 invoices.
- **A small sample for the LLM.** Each call takes 1–3 min on a shared CPU (~5 tokens/s; the 49 digits of the access key cost almost
  one token each): the 200 invoices would take ~7 h. With 50, each invoice is worth 2 points and 10 per template do not allow
  claiming small differences between templates (the 95% CIs above go from ±3 points on exact fields to ±12–25 on perfect
  invoices). What is clear is that the LLM beats the regex on template E and on the scanned ones.
- **The item metric is strict.** An item counts only if the description is ≥ 0.85 similar *and* quantity, price and total are
  exact. "LLAVE DE PASO 1/2 PULGADA 25 x 6.84" with the right amounts counts as an error.
- **A per-line tolerance that is too loose.** The rule `quantity × price = total` accepts a 0.5% difference; on a scanned receipt
  the model shifted the columns and one line passed because it was within that margin (the invoice was still flagged because of
  the total). Lowering it to ±0.02 USD is the next change; I did not make it so as not to invalidate the recorded run.
- **Against the regex it is not a fair fight on the seen templates:** I wrote it looking at them. That is why template E exists.

## 🧠 Architecture

```mermaid
flowchart LR
    PDF["PDF invoice"] --> T{"Does it have<br/>a text layer?"}
    T -->|yes| P["pypdf · layout mode<br/>(table rows on one line)"]
    T -->|no| O["Windows OCR<br/>+ tries 0/90/180/270°<br/>+ rebuilds rows by coordinate"]
    P --> X["Text"]
    O --> X
    X --> R["Regex (0.9 ms)"]
    R --> V1{"Passes the<br/>validations?"}
    V1 -->|yes| OK["Validated JSON"]
    V1 -->|no| L["qwen2.5:7b · structured output<br/>with pydantic's JSON Schema"]
    L --> REP["Deterministic<br/>repairs"]
    REP --> V2{"SRI validations<br/>RUC · 49-digit key · sums · VAT"}
    V2 -->|yes| OK
    V2 -->|no, 1st time| C["Errors returned<br/>to the model → retry"]
    C --> L
    V2 -->|no, after retry| H["🟠 Human review<br/>(the attempt with fewer errors is kept)"]
```

| Decision | Why |
|---|---|
| **Structured output** with the pydantic schema | Ollama can only generate JSON with those fields and types: there is no free text to "parse" and the JSON never failed in 53 calls. |
| **Fields in the invoice's order** (issuer → number → authorization → date → customer → items → totals) | Ollama generates the JSON in schema order; a lesson from the customs-regulation RAG (AI project), where a different order cost 40 points. |
| **SRI validations** instead of "trusting" | The check digit of the RUC (modulo 10/11) and of the access key (modulo 11), plus the key ↔ RUC/date/number cross-check, catch a miscopied digit or the customer's RUC set as the issuer. The sums catch lost items. |
| **Retry with the errors in natural language** | "subtotal (775.34) − discount + VAT (66.54) = 841.88, but the total is 621.02": the model knows what to check. Max. 1 retry (each call costs ~2 min). |
| **Regex → LLM cascade** | The regex solves 70% of the 200 invoices in 1 ms (54% in the 50-invoice sample, which carries harder ones) and, when it fails, the validations almost always notice. The LLM only handles the rest: 30% of the 200, 46% of the 50. |
| **Windows' native OCR** (`winrt`) | No Tesseract install or model downloads; 0.33 s per page. On Linux/Mac it is disabled and the app says so. |
| **`pypdf` in layout mode** | Normal mode puts each cell on its own line and you lose which quantity goes with which price. |
| **Unseen template** | Measuring the regex only on the formats it was written for would make it look perfect. |
| **Recorded mode** | Every LLM call was saved: the tests, the app and the evaluation reproduce without Ollama, and an interrupted run resumes (it was interrupted 3 times). |

## 🧪 The data: 200 synthetic invoices

| Template | Layout | The hard part |
|---|---|---|
| **A · SRI RIDE** | two boxes, 6-column table, 9 total lines | `SUBTOTAL` vs `SUBTOTAL 15%`; company name on 2 lines |
| **B · Modern** | color band, "Facturar a", authorization at the bottom | `Descuento -$3.14` with a sign; `$` on every amount |
| **C · 80 mm receipt** | Courier, items on 2 lines | access key split over 2 lines; truncated names |
| **D · Services** | letterhead, no table, date in words | "1. Humita — 1 × $1.40 = $1.40"; "1 de noviembre de 2023" |
| **E · Compact (never seen)** | different labels | `1.234,56`, `23-jun-2024`, "Contribuyente", "Adquirente", "Suma" |

- **Noise:** 22 scanned (image with no text, tilted ±2°, noise, blur, low-quality JPEG) and 7 also rotated 90/180/270°; 22 with
  missing fields (no authorization, no customer or no ID → the truth is null).
- **Consistent amounts:** 12% VAT until 2024-03-31 and 15% from 2024-04-01; 25% with a discount; 1–12 items from 6 sectors
  (hardware, technology, stationery, services, restaurant, cleaning).
- **Nothing real:** names from random combinations of common first and last names; random RUCs and IDs that only satisfy the check
  digit. Reproducible with a fixed seed (`python generar_datos.py`, ~10 s).

| Scanned (OCR) | Scanned receipt, flagged for review |
|---|---|
| ![Scanned](reports/app/02_escaneada_ocr.png) | ![Review](reports/app/03_ticket_para_revision.png) |

## 🚀 How to run it

Full guide for Windows and interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish)

```bash
ollama pull qwen2.5:7b
pip install -r requirements.txt && pip install -e .
python generar_datos.py                          # 200 invoices in data/raw (~10 s)
pytest                                           # 20 tests, no Ollama or network
streamlit run app/streamlit_app.py               # upload a PDF
python -m facturas.extractor factura.pdf         # one invoice from the terminal
FACTURAS_GRABAR=1 python -m facturas.correr_llm  # evaluation with the LLM (~2 h on CPU, resumable)
python -m facturas.evaluar                       # metrics and figures
```

**Without Ollama:** `FACTURAS_PROVEEDOR=grabado streamlit run app/streamlit_app.py` and pick an example invoice: the responses
recorded during the evaluation are replayed. On Windows, everything in one command:
`powershell -ExecutionPolicy Bypass -File .\evaluar_en_mi_pc.ps1`.

## 📁 Structure

```
├── src/facturas/
│   ├── generar.py        200 synthetic invoices: 5 templates (reportlab), simulated scanner, JSON truth
│   ├── sri.py            ID card, RUC (modulo 10/11), 49-digit access key, VAT rate by date
│   ├── esquema.py        pydantic model = truth + JSON Schema for Ollama + type validator
│   ├── texto.py          pypdf (layout) · Windows OCR · orientation detection · rows by coordinate
│   ├── regex_base.py     baseline without an LLM (written looking at templates A–D)
│   ├── llm.py            Ollama client + recorded mode
│   ├── extractor.py      prompt, structured output, validation and retry with correction
│   ├── validaciones.py   business rules with messages in Spanish (for the user and for the model)
│   ├── reparaciones.py   later deterministic fixes (end consumer, descriptions)
│   ├── metricas.py       per-field accuracy, item F1, perfect invoice
│   ├── correr_llm.py     resumable run over the stratified sample
│   ├── evaluar.py        regex vs. LLM vs. cascade, by template and condition, traffic light, cost
│   └── graficos.py
├── app/streamlit_app.py  upload a PDF → validated JSON, compared with the regex and the truth
├── tests/                20 tests (simulated or recorded LLM; OCR is skipped outside Windows)
├── data/muestras/        10 example invoices with their truth (2 per template)
├── data/catalogo.csv     template, condition and missing fields of each invoice
├── data/textos.jsonl     text extracted from the 200 (avoids repeating the OCR)
├── data/grabacion_llm.jsonl   the 53 LLM calls of the evaluation
├── reports/              evaluacion.json, detail by invoice and method, predictions, figures, screenshots
└── generar_datos.py · evaluar_en_mi_pc.ps1
```

## 📚 Sources and license

- **Data:** **synthetic** invoices generated by this project (`src/facturas/generar.py`), with no data about real people;
  published under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- **Rules:** access key and RIDE format according to the SRI's *Technical sheet for electronic receipts*
  ([SRI](https://www.sri.gob.ec/facturacion-electronica)); public validation algorithms for the ID card and RUC (modulo 10 and
  modulo 11); 15% VAT from April 1, 2024.
- **Model:** [Qwen2.5-7B-Instruct](https://ollama.com/library/qwen2.5) via Ollama (Apache 2.0 license).
- **Code:** MIT (see [`LICENSE`](LICENSE)). The **data** (the synthetic invoices) are CC0 1.0, as stated above.

---

**Erick Guarnizo** · portfolio project (AI)
