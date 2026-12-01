🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 📊 Executive KPI summaries with every figure verified

A local LLM (`qwen2.5:7b` on Ollama, CPU) writes, for management, the economic summary of a Latin American country from World Bank
indicators, and an **automatic verifier checks every number in the text** against a deterministic KPI layer: correct, incorrect
(with the real value) or unsourced. Four approaches are compared on a **validation** set (5 reports for 2023, used to tune the
prompt) and a **test** set (12 reports for 2024 on other countries, run only once).

> The figures in the Spanish README are written by `python -m kpis.informe` from `reports/` and a test checks that they match; this
> English page is a translation of the same run. The reports themselves are written in Spanish.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-qwen2.5%3A7b-000000)
![Pydantic](https://img.shields.io/badge/output-pydantic%20structured-E92063)
![World Bank](https://img.shields.io/badge/data-World%20Bank%20WDI-0078D4)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-no%20Ollama-success)

---

## 📌 Summary in figures (test: 12 reports for 2024)

| Approach | Figures (per report) | Hallucinated (95% CI) | Incorrect | Unsourced | Reports with no error at all | Finding coverage (95% CI) | Misleading readings detected | LLM calls | Time per report |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| (a) Free LLM | 101 (8.4) | 4.0% (1.1–6.8%) | 4 | 0 | 66.7% | 66.7% (56.2–77.1%) | 12 of 46 checked | 1.00 | 56 s |
| (b) Structured LLM | 99 (8.2) | 6.1% (0.0–14.1%) | 6 | 0 | 83.3% | 81.2% (68.8–93.8%) | 15 of 44 checked | 1.00 | 144 s |
| **(c) (b) + verification and retry** | 97 (8.1) | 3.1% (0.0–7.9%) | 3 | 0 | 91.7% | 81.2% (68.8–93.8%) | 13 of 42 checked | 1.50 | 230 s |
| (d) Deterministic template | 288 (24.0) | 0.0% (0.0–0.0%) | 0 | 0 | 100.0% | 64.6% (54.2–72.9%) | 0 of 24 checked | 0.00 | < 1 s |

95% CI: bootstrap by report (2,000 resamples of whole reports). "Hallucinated" = incorrect + unsourced, over all the figures the
verifier extracts from the text. "Misleading readings" = comparisons with the region or with the previous year written backwards,
or the change in GDP in dollars presented as growth; a separate check detects them (`src/kpis/comparaciones.py`). Prompt chosen on
validation: `v1`.

**What the results show**

1. **The LLM barely invents figures when it has the table in front of it.** On test it hallucinates 4.0% of the figures in free
   text, 6.1% with structured output and 3.1% with verification and retry. With 12 reports, these differences are **not
   significant** (the CIs overlap; (c) − (b) = -3.0 pp, CI -6.9 pp to 0.0 pp).
2. **The real problem is misleading readings with correct figures.** Between 26.1% (free text) and 34.1% (structured) of the
   checkable qualitative readings are wrong: "inflation (4.6%) stayed below the median (4.3%)" or "Ecuador's GDP grew 2.5%" when
   real GDP fell 1.9% (the 2.5% is the change in current dollars). The figure verifier accepts them because every number exists.
3. **Structured output improves coverage**: 81.2% of the essential findings vs. 66.7% in free text (+14.6 pp, CI 6.2 pp to 25.0
   pp): it is structure's only significant advantage, probably because every claim has to cite its indicator.
4. **Verify and retry** raises the reports with no error at all from 83.3% to 91.7%, in exchange for 1.50 calls per report and 230
   s instead of 144 s. One report (Honduras) still fails after two retries.
5. **The deterministic template is never wrong** (288 figures, 0 errors, 0 misleading readings, < 1 s) and reads almost as well as
   free text (3.62 vs. 3.71 out of 5), but covers fewer findings (64.6%): it chooses with fixed rules, not judgment.

**Recommendation**: for a report that goes to management, the template provides the reliable base; the LLM adds value when it writes
about facts already selected and when its text goes through **both** checks (figures and direction of comparisons), with the errors
fed back into the retry.

---

## 🧭 How it works

```mermaid
flowchart LR
    A[World Bank API<br/>14 indicators · 18 countries · 2000–2025] --> B[(Snapshot<br/>data/instantanea_wdi.csv)]
    B --> C[Deterministic KPI layer<br/>change · median · gap · ranking · anomalies]
    C --> T[Report table<br/>country + year]
    T --> D1[a · Free LLM<br/>Markdown]
    T --> D2[b · Structured LLM<br/>pydantic JSON + references]
    T --> D4[d · Template<br/>no LLM]
    D1 --> V{Verifier<br/>extracts every figure<br/>and looks it up in the layer}
    D2 --> V
    D4 --> V
    C --> V
    V -- errors with the real value --> R[c · Retry<br/>up to 2 times]
    R --> D2
    V --> K[Direction check<br/>region · previous year · GDP]
    K --> M[Metrics: hallucination · coverage<br/>misleading readings · readability · time]
    V --> S[Streamlit app<br/>figures in green / red]
```

| Piece | File |
|---|---|
| Download with cache and snapshot | `src/kpis/descargar.py` |
| KPI layer (source of truth) | `src/kpis/capa_kpis.py` |
| Figure extractor for Spanish text | `src/kpis/numeros.py` |
| Figure verifier | `src/kpis/verificador.py` |
| Comparison direction check | `src/kpis/comparaciones.py` |
| Pydantic schema of the report | `src/kpis/esquema.py` |
| The 4 approaches and the prompts | `src/kpis/generadores.py` |
| Ollama client with recording and network retries | `src/kpis/llm.py` |
| Evaluation, CIs, figures and the README | `src/kpis/evaluacion.py`, `ejecutar_evaluacion.py`, `graficos.py`, `informe.py` |
| App and API | `app/app_streamlit.py`, `api/main.py` |

---

## 🏆 Results

### 1. The four approaches on test

![Hallucination and coverage](reports/figures/03_alucinacion_y_cobertura.png)

| Comparison (test, same 12 reports) | Metric | Difference | 95% CI |
|---|---|---:|---:|
| (c) (b) + verification and retry − (b) Structured LLM | Hallucinated figures | -3.0 pp | -6.9 to 0.0 pp |
| (c) (b) + verification and retry − (b) Structured LLM | Coverage | 0.0 pp | 0.0 to 0.0 pp |
| (b) Structured LLM − (a) Free LLM | Hallucinated figures | 2.1 pp | -5.1 to 10.9 pp |
| (b) Structured LLM − (a) Free LLM | Coverage | 14.6 pp | 6.2 to 25.0 pp |
| (c) (b) + verification and retry − (a) Free LLM | Hallucinated figures | -0.9 pp | -6.3 to 5.1 pp |
| (c) (b) + verification and retry − (a) Free LLM | Coverage | 14.6 pp | 6.2 to 25.0 pp |
| (d) Deterministic template − (c) (b) + verification and retry | Hallucinated figures | -3.1 pp | -8.0 to 0.0 pp |
| (d) Deterministic template − (c) (b) + verification and retry | Coverage | -16.7 pp | -29.2 to -4.2 pp |

- The hallucinated figures are few and of three kinds: invented ranking positions ("improving its position from 13 to 12", when the
  previous year's position is not in the table), wrong positions ("first place in remittances", it was second) and the model's own
  calculations (a "trade deficit of 4.1%" the LLM got by subtracting exports and imports). None is an invented indicator value.
- The JSON references are less reliable than the text: only 77.9% of (b)'s references match the layer (the model writes "4.7%" as
  `47` or puts the median with the country code), and it also pastes on average 3.2 technical tuples per report into the text, such
  as "(desempleo, MEX, 2024, valor, 27)".

![Figures and misleading readings](reports/figures/04_cifras_y_lecturas_enganosas.png)

Misleading readings on test by type:

| Approach | Vs. the region, backwards | Vs. the previous year, backwards | GDP in USD presented as growth |
|---|---:|---:|---:|
| (a) Free LLM | 4 | 3 | 5 |
| (b) Structured LLM | 8 | 2 | 5 |
| (c) (b) + verification and retry | 7 | 2 | 4 |
| (d) Deterministic template | 0 | 0 | 0 |

The GDP confusion is the most serious one for a manager: the table carries the change in GDP in current dollars and real growth,
and the model leads with the first ("Colombia's GDP grew 14.6%") even though the economy grew 1.5%.

### 2. Verification and retry

![Retries](reports/figures/05_reintentos.png)

On test, 5 of 12 reports were retried (because of figures with errors or references that do not exist in the table). 10 reports
passed with no error on the first attempt and 11 at the end. The curve rises because only the hard reports reach another attempt: in
Honduras the model fixed one figure and in the retry replaced 2024 unemployment (4.9%) with 2023's (6.1%), which the verifier accepts
because it exists for the previous year. Correcting with an LLM can introduce new errors.

### 3. Prompt tuning on validation

| Approach · prompt | Figures (per report) | Hallucinated (95% CI) | Correct per report | Correct JSON references | References pasted in the text (per report) | Coverage |
|---|---:|---:|---:|---:|---:|---:|
| (b) Structured LLM · `v1` | 34 (6.8) | 0.0% (0.0–0.0%) | 6.8 | 88.5% | 3.0 | 60.0% |
| (b) Structured LLM · `v2` | 24 (4.8) | 4.2% (0.0–15.0%) | 4.6 | 97.3% | 0.0 | 80.0% |
| (c) (b) + verification and retry · `v1` | 34 (6.8) | 0.0% (0.0–0.0%) | 6.8 | 88.5% | 3.0 | 60.0% |
| (c) (b) + verification and retry · `v2` | 40 (8.0) | 2.5% (0.0–10.3%) | 7.8 | 97.1% | 0.0 | 75.0% |
| (a) Free LLM · `v1` | 41 (8.2) | 2.4% (0.0–6.4%) | 8.0 | — | 0.0 | 65.0% |
| (d) Deterministic template | 120 (24.0) | 0.0% (0.0–0.0%) | 24.0 | 100.0% | 0.0 | 90.0% |

- `v2` adds explicit rules (copy figures as they are, pp for changes in rates, do not calculate, do not invent targets, JSON format
  for the references). Unexpected result: the model became **quieter**: it wrote 4.8 figures per report vs. 6.8, and in Argentina it
  wrote none. A report with no figures has 0% hallucination, so the selection rule was completed on validation: a version is only
  eligible if it averages at least 4 correct figures per report. With or without that rule, `v1` wins (0.0% vs. 4.2%).
- `v2` did solve two problems of `v1` that show up on test: badly written references and tuples pasted into the text. That trade-off
  remains open (see Limitations).

![Prompt improvement](reports/figures/06_mejora_prompt_validacion.png)

### 4. Readability (judged by hand, blind)

A 1-to-5 rubric on four criteria, on 6 test reports × 4 approaches, with the texts shuffled and without knowing which approach
produced each one (`data/rubrica_textos.md`, `data/rubrica_legibilidad.csv`). The rubric is in `docs/GUIA_PASO_A_PASO.md`.

| Approach | Clarity | Conciseness | Usefulness for deciding | Executive tone | **Mean** |
|---|---:|---:|---:|---:|---:|
| (a) Free LLM | 4.00 | 3.83 | 3.00 | 4.00 | **3.71** |
| (b) Structured LLM | 2.83 | 3.17 | 2.33 | 2.83 | **2.79** |
| (c) (b) + verification and retry | 2.83 | 3.17 | 2.50 | 2.83 | **2.83** |
| (d) Deterministic template | 4.00 | 4.00 | 3.50 | 3.00 | **3.62** |

Free text reads best; structured output loses because of the pasted technical tuples and because of contradictions ("GDP
contracted" and "growth accelerated" in the same report on Brazil). The template scores high on clarity and usefulness, but sounds
like a table turned into sentences.

![Readability](reports/figures/07_legibilidad_rubrica.png)

### 5. Can the verifier be trusted? A manual audit

I reviewed by hand the 13 test figures the verifier flagged as incorrect or unsourced and a random sample of 40 it flagged as
correct (`data/auditoria_verificador.csv`).

| Verifier \ manual review | correct | incorrect | unsourced |
|---|---:|---:|---:|
| correct | 38 | 1 | 1 |
| incorrect | 3 | 6 | 4 |

- Of those flagged as bad, 10 were (76.9%). The other 3 are country counts ("among the 18 countries") or a rank written without the
  word "puesto" ("puesto 14 y 15"): the verifier slightly **overestimates** hallucination.
- Of those flagged as correct, 38 were (95.0%). The two failures are a ranking "7" that matched by chance an inflation of 6.7% and a
  "decreased to 6.1%" that is the previous year's value.
- 8 of the 40 correct figures in the sample are in a misleading sentence: the figure is right and the conclusion is not.

### 6. Time per report

![Time](reports/figures/08_tiempo_por_informe.png)

Desktop CPU (Ryzen 5 4600G, no GPU). Structured output takes longer than free text because the JSON with references has more tokens;
the retry adds one or two calls on the reports with errors. The validation runs shared the CPU with other containers, so their times
are higher.

### 7. The KPI layer: Ecuador vs. the region

![Ecuador vs. region](reports/figures/01_ecuador_vs_region.png)

In 2024 Ecuador had the worst contraction of the 18 economies (−1.9%, rank 18; Argentina and Bolivia also contracted), with the
region's largest current account surplus (5.7% of GDP) and extreme poverty that rose 2.6 pp, to 7.3%, the third highest.

![Anomaly map](reports/figures/02_mapa_anomalias.png)

The anomaly detector flags using only each country's prior history; the peaks of 2009 (financial crisis) and 2020–2021 (pandemic and
rebound) appear without anyone pointing them out.

---

## 🛠️ Design decisions

1. **Separate calculating from writing.** Every quotable figure comes from the KPI layer (change, regional median, gap, ranking,
   anomaly). The LLM only receives that table and writes; the verifier checks against the same layer. That way the "truth" does not
   depend on the model.
2. **Changes in pp for rates and in % for levels.** Confusing percentage points with percent is the typical unit error; the verifier
   accepts it only if the number matches and flags it (`pp_escrito_como_%`).
3. **Rounding tolerance, not a fixed percentage.** "3.5%" accepts 3.45 to 3.55; "123.8 billion" accepts ±0.05 billion. A fixed 5%
   margin would let errors through on large figures.
4. **Ambiguous figures with several candidates.** "5,503 USD" can be 5.503 or 5,503; Spanish "billones" can be 10¹² or the anglicism
   10⁹. The extractor returns both readings, each with its own tolerance.
5. **Context before global search.** A number is compared first with its structured reference and then with the indicator, country
   and year of its sentence. Only if the sentence names no indicator is the whole table searched, and only for figures with decimals
   or a scale: "3" matches too many things by chance.
6. **Anomalies without looking at the future.** Robust z (median and MAD) of the change against the same country's previous years,
   with a scale floor (0.5 pp or 2%) so that population, which changes by tenths, is not anomalous every year.
7. **Validation and test with no overlap.** Validation: 5 countries in 2023. Test: another 12 countries in 2024, Ecuador included.
   The prompts were tuned only on validation; the test was run once.
8. **Bootstrap by report.** Figures within the same report are not independent; resampling individual figures would give CIs that
   are too narrow.
9. **Everything recorded.** Each Ollama response is saved with a fingerprint of (model, messages, schema, options). The evaluation,
   the tests, the app and the API run without Ollama, and an interrupted run resumes without repeating calls.
10. **Bugs found along the way.** Reviewing real outputs led to fixing four extractor failures: ordinals with "ª/º" ("18ª
    posición"), reference tuples pasted into the text, figures that are part of the indicator's name ("USD 3,00 al día", "PPA
    2021", "0–100") and the English thousands comma ("5,503 USD"). The last one appeared while reviewing the **test** outputs, so
    that fix did see test data; the audit's other false positives were left as they are.

---

## ⚠️ Limitations

- **A correct figure is not a correct sentence.** The verifier checks that the number exists for that indicator, not what the
  sentence concludes. The LLM writes "GDP grew 2.5%" with the change in current dollars when real GDP fell, or "below the median"
  when it is above. The direction check (`comparaciones.py`) detects three patterns, is conservative (it does not judge if it cannot
  identify an indicator) and does **not** feed (c)'s retries; doing so is the natural next step.
- **Small sample.** 12 test reports and about 100 figures per approach: the hallucination-rate CIs overlap and do not allow ranking
  the LLM approaches against each other.
- **Keyword-based coverage.** A reference finding counts as covered if its indicator is named, even if the sentence gets it wrong. I
  built the reference list from the same KPI layer the template uses, which may favor (d) on validation.
- **A single-rater rubric.** I scored readability myself, blind to the ids, but the template's style is recognizable. With a single
  judge there is no inter-rater agreement.
- **The verifier accepts the previous year.** If the sentence does not name the year, figures from the report's year and the
  previous one are accepted; that is how "decreased to 6.1%" (a 2023 value) got through.
- **Data.** WDI's external debt does not cover high-income countries (Chile, Uruguay, Panama, Costa Rica), and poverty and Gini are
  not published every year; the table uses the latest value from up to 3 years earlier and says so. Venezuela is left out of the
  evaluated reports.
- **A single model and temperature 0.** The results are from a quantized `qwen2.5:7b` on CPU; another model may have a different
  error profile.

---

## ▶️ How to reproduce

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt -e .     # on Linux/Mac: .venv/bin/python
.venv/Scripts/python -m pytest -q -p no:cacheprovider          # no network and no Ollama
.venv/Scripts/python -m kpis.ejecutar_evaluacion               # regenerates reports/ from the recordings
.venv/Scripts/python -m kpis.informe                           # regenerates the Spanish README and the guide
streamlit run app/app_streamlit.py                             # app
uvicorn api.main:app                                           # optional API (/kpis, /verificar, /informe)
```

To request the data again: `python -m kpis.descargar --forzar`. To call the LLM again: `ollama serve`, `ollama pull qwen2.5:7b` and
then `KPIS_PROVEEDOR=ollama python -m kpis.correr_llm validacion`, `validacion_c` and `prueba` (resumable: what is recorded in
`data/grabacion_llm.jsonl` is not repeated). The notebooks in `notebooks/` are executed and read `reports/`.

```
├── src/kpis/          KPI layer, extractor, verifier, comparisons, generators, evaluation
├── app/  api/         Streamlit and FastAPI
├── data/              WDI snapshot, LLM recordings, reference findings, manual review
├── reports/           resultados.json, detail CSVs, generated reports and figures
├── notebooks/         01 data and KPIs · 02 extractor and verifier · 03 evaluation
├── scripts/           notebooks, manual review and README and guide templates
└── tests/             pytest (KPIs, extractor, verifier, comparisons, API, README against reports/)
```

---

## 📚 Source and license

- **Data**: World Bank, *World Development Indicators*, API v2 (downloaded on 2026-10-27), **CC BY 4.0** license. Indicators: GDP
  and GDP per capita (current USD), real GDP growth, inflation, unemployment (ILO), exports and imports, current account, FDI,
  remittances (% of GDP), external debt (% of GNI), extreme poverty (USD 3.00 a day, 2021 PPP), Gini and population.
- **Code**: MIT license (see `LICENSE`).
- **Model**: `qwen2.5:7b` (Qwen, Apache 2.0 license) served locally with Ollama.
