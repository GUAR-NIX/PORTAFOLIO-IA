🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🌐 Open data agent with tools: World Bank + Open-Meteo

A local LLM (`qwen2.5:7b` on Ollama, CPU) answers questions about Latin American economics and weather by **calling 5 tools**
connected to the World Bank (WDI) and Open-Meteo (ERA5). The project measures separately **what the LLM decides** (which tool,
with which arguments, when to abstain) and **what the code does** (validate, verify, execute and write up), on a **validation**
set (44 questions, used for tuning) and a **new test** set (60 questions, run only once).

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-qwen2.5%3A7b%20tools-000000)
![APIs](https://img.shields.io/badge/APIs-World%20Bank%20%C2%B7%20Open--Meteo-0078D4)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-20%20passing-success)

The questions and answers are in Spanish, the language the agent was built for; this page translates the analysis.

---

## 📌 Summary in figures

| | Validation (44) | **Unseen test (60)** |
|---|---:|---:|
| Correct agent answer (95% CI) | 93.2% (0.84–1.00) | **95.0% (0.88–1.00)** |
| The LLM picks the exact tools (in-domain questions) | 94.4% | 95.5% |
| The LLM picks exact tools **and** arguments | 86.1% | 95.5% |
| Correct abstention out of domain (95% Wilson CI) | 100.0% (0.68–1.00) | 100.0% (0.81–1.00) |
| … of which the LLM abstained **on its own**, without the code | 37.5% | 56.2% |
| LLM turns per question (mean) | 2.11 | 1.95 |
| Mean latency per question (CPU) | 49.2 s | 31.6 s |

Test baselines: LLM without tools **23.3%**, rule-based router **60.0%**, text ReAct **46.7%**.

---

## 🛠️ Design decisions and mistakes I fixed

Measuring an agent with tools is easy to get wrong. These are the design mistakes I found in a review and how they were
resolved:

1. **Overfitting to the benchmark.** A domain "guardrail" built from a list of regexes with the literal words of the trick
   questions (`bitcoin`, `nasdaq`, `mars`, `hospital beds`, `tokyo`…) gives a high number that means nothing. Here there are no
   topic lists: the LLM decides whether to call tools and the code applies rules **derived from the tools' capabilities**
   (catalog, coverage and grounding of each argument). An automated test checks that those words are not in the engine.
2. **The code must not overwrite the LLM.** If the model's arguments are replaced by the ones a regex extracts, and the code adds
   the second API and the calculator on its own, what gets measured is the code, and the ablation gives it away (adding Pydantic
   moves nothing and the whole jump comes from the fixed chaining). Here **what the LLM proposes** is executed; if an argument is
   invalid, the error goes back to the LLM so it can fix it in the next turn.
3. **Tautological faithfulness.** The final answer comes from a template (`sintetizar_respuesta_verificada`), so its faithfulness
   holds by construction and **is not presented as the model's merit**. What is measured is the faithfulness of the text the LLM
   writes (below).
4. **Separate validation and test.** The 44 **validation** questions are used to tune everything (rules, choice of prompt). The
   **test** set (60 questions with other countries, years, cities and wordings, and 16 out-of-domain questions of different
   kinds: population, poverty, Venezuela, Toronto, tomorrow's forecast, PM2.5, elections…) is run only once.
5. **Figures that come from the data.** Every example figure comes from the snapshot: Ecuador's GDP per capita of **5,463.65 USD
   (2020)**, **6,718.14 USD (2023)**, **5,976.16 USD (2015)**. A test checks that figures that do not exist in the data do not
   appear in the guide.
6. **Live APIs.** There is a real HTTP client with caching, pauses and retries, and two modes (`instantanea` and `vivo`).
7. **A validation question with an empty ground truth.** V25 asked for Brazil's renewable energy in 2022, a year with no
   `EG.FEC.RNEW.ZS` value in WDI; it was corrected to 2021.

---

## 🏆 Results

### 1. Validation vs. unseen test

Correct answer = in domain, the final answer contains every reference figure (error ≤ 1%) without abstaining; out of domain, it
abstains without executing any tool. 95% CI: percentile bootstrap with 2,000 resamples; when all answers are the same
(degenerate bootstrap), Wilson (marked "W").

| Approach | Set | Correct answer (95% CI) | In domain | Out-of-domain abstention | False abstention in domain | LLM turns | Mean latency |
|---|---|---:|---:|---:|---:|---:|---:|
| 1 · LLM without tools | Validation (44) | 18.2% (0.07–0.30) | 0.0% | 100.0% (0.68–1.00 W) | 33.3% | 1.00 | 8.9 s |
|  | **Test (60)** | 23.3% (0.13–0.35) | 0.0% | 87.5% (0.69–1.00) | 52.3% | 1.00 | 8.0 s |
| 2 · Rule-based router (no LLM) | Validation (44) | 63.6% (0.50–0.77) | 55.6% | 100.0% (0.68–1.00 W) | 0.0% | 0.00 | < 1 ms |
|  | **Test (60)** | 60.0% (0.47–0.72) | 45.5% | 100.0% (0.81–1.00 W) | 6.8% | 0.00 | < 1 ms |
| 3 · Text ReAct (LLM, 1 turn) | Validation (44) | 54.5% (0.39–0.68) | 44.4% | 100.0% (0.68–1.00 W) | 36.1% | 1.00 | 10.8 s |
|  | **Test (60)** | 46.7% (0.33–0.58) | 34.1% | 81.2% (0.62–1.00) | 40.9% | 1.00 | 11.7 s |
| **4 · Tool-calling agent (prompt v2)** | Validation (44) | 93.2% (0.84–1.00) | 91.7% | 100.0% (0.68–1.00 W) | 0.0% | 2.11 | 49.2 s |
|  | **Test (60)** | **95.0% (0.88–1.00)** | 93.2% | 100.0% (0.81–1.00 W) | 6.8% | 1.95 | 31.6 s |

- The agent **does not drop** on test (93.2% → 95.0%; the intervals overlap almost completely, so the difference is not
  significant).
- The **rule-based router does show overfitting**: its regexes were written for the 44 validation questions and on simple test
  questions it falls from 100% to 71.4%.
- The LLM without tools **gets no in-domain question right** in either set and invents figures: on average it cites 0.68 numbers
  per answer that do not match the real value. Out of domain, on test it answers from memory 2 of 16 ("Argentina's public debt in
  2022 … 395.1 billion").

| Validation vs. test | Test by question type |
|---|---|
| ![Validation vs. test](reports/figures/02_validacion_vs_prueba.png) | ![By category](reports/figures/04_respuesta_correcta_por_categoria.png) |

### 2. What the LLM does and what the code does

The LLM metrics score **what it proposes before any intervention by the code** (arguments normalized only for format by Pydantic,
e.g. `"Perú"→"PER"`). In-domain questions: 36 in validation and 44 in test.

| Approach | Set | Exact tools, turn 1 | Exact tools (all turns) (95% CI) | Exact tools + arguments (95% CI) | Mean argument accuracy | LLM abstains on its own out of domain |
|---|---|---:|---:|---:|---:|---:|
| 3 · Text ReAct | Validation | 44.4% | 44.4% (0.28–0.61) | 44.4% (0.28–0.61) | 52.8% | 100.0% |
| 3 · Text ReAct | **Test** | 36.4% | 36.4% (0.23–0.50) | 34.1% (0.20–0.48) | 45.3% | 81.2% |
| 4 · Agent · prompt v1 | Validation | 91.7% | 91.7% (0.81–1.00) | 77.8% (0.61–0.92) | 91.0% | 75.0% |
| 4 · Agent · prompt v2 | Validation | 86.1% | 94.4% (0.86–1.00) | 86.1% (0.75–0.97) | 97.9% | 37.5% |
| 4 · Agent · prompt v2 | **Test** | 77.3% | 95.5% (0.89–1.00) | 95.5% (0.89–1.00) | 95.5% | 56.2% |

"Turn 1" penalizes calculation questions by design: with v2 the LLM queries the data in turn 1 and calls the calculator in turn
2, which is the right thing to do.

| Who | Stage | Validation | Test |
|---|---|---:|---:|
| LLM | Picks the exact combination of tools (all turns) | 94.4% | 95.5% |
| LLM | Exact tools and arguments (year, country, city, figures) | 86.1% | 95.5% |
| LLM | Abstains on its own (calls no tools) out of domain | 37.5% | 56.2% |
| LLM | Numeric faithfulness of the text the LLM writes | 76.4% | 80.7% |
| Code | Final out-of-domain abstention (after Pydantic + grounding) | 100.0% | 100.0% |
| Code | False abstention in domain (grounding/validation too strict) | 0.0% | 6.8% |
| Code | Faithfulness of the final answer (template: by construction) | 97.2% | 93.2% |
| System | Correct answer (all questions) | 93.2% | 95.0% |

How to read it:
- **Tool and argument selection is the LLM's merit** (95.5% on test): the code no longer completes or rewrites calls.
- **Abstention is mostly the code's merit.** On test the LLM abstained on its own on 9 of 16 out-of-domain questions; on the
  other 7 it attempted a call (country `VEN`, city "Cuenca" or "Toronto", variable "humidity", indicator "debt", 2010 weather…)
  that **Pydantic rejected** for being outside the catalog or the coverage. The LLM read the error and abstained. No out-of-domain
  question executed a tool.
- **Grounding verification** stopped three calculator calls with **invented** figures in validation (the LLM called it in the
  same turn as the query, before seeing the data). But it also produces **false abstentions**: on test, "What percentage of
  Mexicans used the internet in 2020?" does not name Mexico and grounding rejected `MEX`.
- **If the LLM wrote the answer**, only 80.7% of the reference figures would appear correctly in its text (on test). That is why
  the final answer is built with a template; the LLM's text is shown separately in the API and the app.

![LLM vs. code attribution](reports/figures/03_atribucion_llm_vs_codigo.png)

### 3. Prompt improvement measured on validation

v1 = the tools' original descriptions. v2 = each description adds when to use it, the argument format and an invented example
(values that do not come from the benchmark), and the system prompt adds 4 process rules (compare in a single call, cross both APIs
in the same turn, calculator in the next turn with the observed values, correct or abstain on an error). The selection rule was
fixed beforehand: the one with the most correct answers on validation wins. Only the winner (v2) was run on test.

| Metric (validation, 44) | v1 | v2 | Effect |
|---|---:|---:|---:|
| Correct answer | 84.1% | 93.2% | +9.1 pp |
| LLM: exact tools (all turns) | 91.7% | 94.4% | +2.8 pp |
| LLM: exact tools + arguments | 77.8% | 86.1% | +8.3 pp |
| LLM: exact tools in turn 1 | 91.7% | 86.1% | −5.6 pp |
| LLM: abstains on its own out of domain | 75.0% | 37.5% | −37.5 pp |
| Final out-of-domain abstention | 100.0% | 100.0% | 0.0 pp |
| Faithfulness of the LLM's text | 80.6% | 76.4% | −4.2 pp |
| LLM turns per question | 1.89 | 2.11 | +0.22 |
| Mean latency | 36.1 s | 49.2 s | +13.2 s |

With v1 the LLM failed mostly on calculation (it passed the calculator's arguments wrongly or did not call it: 7 errors). v2 fixes
most of them, but makes the LLM **more prone to attempt a call** out of domain (75.0% → 37.5% own abstention); Pydantic stops
those calls. It is a real trade-off: v2 relies more on the code's validation.

![Prompt improvement](reports/figures/05_mejora_prompt_validacion.png)

### 4. Agent errors on test (3 of 60)

| Question | What happened | Responsible |
|---|---|---|
| T06 "What percentage of Mexicans used the internet in 2020?" | The LLM correctly asked for `MEX`; grounding rejected it because "Mexicans" is not a country alias | Code (false abstention) |
| T36 "Percentage change in Bolivia's life expectancy from 2000 to 2020" | The LLM abstained, saying 2000 is "outside the 1990-2024 range" | LLM |
| T42 "Percentage change in renewable energy in Chile between 2000 and 2020" | The same reasoning error about the year range | LLM |

In validation, the 3 errors were calculator calls with invented figures that grounding blocked and that the LLM did not retry.

### 5. Cost: latency and turns

The agent makes **1.95 LLM turns per question** on test (2.14 on in-domain ones): 1 if it abstains, 2 for data + answer, 3 when it
uses the calculator. Each turn sends about 1,500 prompt tokens (the schemas of 5 tools), so on CPU latency is the main cost:
**31.6 s on average** on test (median 31.4 s, p90 44.2 s) vs. **8.0 s** for the LLM without tools and **< 1 ms** for the rule-based
router. Validation measured 49.2 s because it ran while another local project was using the same Ollama. Real traffic would need a
GPU, or reserving the agent for compound questions and answering simple ones with rules + validation.

![Latency and turns](reports/figures/06_latencia_y_pasos_por_pregunta.png)

---

## 🌍 Data and APIs: snapshot mode and live mode

| Mode | Where the tools read from | Coverage | Use |
|---|---|---|---|
| `instantanea` (default) | `data/instantanea_indicadores.json` (3,178 WDI observations) and `data/instantanea_clima.json` (21,924 city-days) | World Bank 1990–2024 · weather **2020–2024** | reproducible evaluation, tests, offline demo |
| `vivo` (`AGENTE_MODO_DATOS=vivo`) | `api.worldbank.org/v2` and `archive-api.open-meteo.com/v1/archive` via `src/agente/clientes_api.py` | World Bank 1960–2024 · weather **since 1940** | current data and years outside the snapshot |

- **The 2020–2024 weather window is a design decision of the snapshot**, not an Open-Meteo limit, whose ERA5 archive goes back to
  1940. In live mode, "What was the accumulated rainfall in Quito between 1995-01-01 and 1995-12-31?" is answered
  (**2,860.4 mm**), while in snapshot mode the agent abstains because Pydantic rejects the date
  (`reports/prueba_modo_vivo.json`, 5 questions in both modes).
- **HTTP client:** disk cache (`data/cache_api/`, SHA-1 key of URL + parameters), at least 1 s between requests and up to 4
  retries with exponential backoff on `429`/`5xx` (honors `Retry-After`). On the day of the test, the World Bank API took about
  30 s per request: without the cache, live mode would be unusable.
- **Ground truth verified against the APIs:** the 98 distinct data calls of validation and test were re-run in live mode and **all
  98 match** the snapshot (difference ≤ 0.5%; `reports/verificacion_verdad_terreno_vivo.csv`). Open-Meteo series can vary by a
  few tenths: Guayaquil's 2023 rainfall is 1,559.2 mm in the snapshot and 1,558.5 mm live.

| Data coverage | Weather + economy cross |
|---|---|
| ![Coverage](reports/figures/01_cobertura_datos_banco_mundial_y_clima.png) | ![Cross](reports/figures/07_cruce_real_clima_economia_latam.png) |

---

## 🧠 Architecture

```mermaid
flowchart LR
    Q["Question"] --> LLM["qwen2.5:7b · Ollama tools API<br/>(picks tools and arguments,<br/>or abstains)"]
    LLM -->|"no calls"| ABS["Abstention"]
    LLM -->|"tool_calls"| PYD{"Pydantic<br/>(catalog, types,<br/>mode coverage)"}
    PYD -->|"error"| OBS["Error returned to the LLM<br/>as a tool message"]
    PYD -->|"valid"| ANC{"Grounding<br/>(country, city, years, measure,<br/>calculator figures)"}
    ANC -->|"unsupported"| OBS
    ANC -->|"grounded"| EJ["Execute tool<br/>snapshot or live API"]
    EJ --> OBS2["JSON observation<br/>returned to the LLM"]
    OBS --> LLM
    OBS2 --> LLM
    LLM -->|"end (max. 3 turns)"| PLA["Final answer from a template<br/>+ the LLM's text separately"]
```

| Component | Done by | File |
|---|---|---|
| Pick a tool, arguments, abstain, ask for another turn | **LLM** | `motor_agente.ejecutar_agente_herramientas` |
| Normalize aliases and reject values outside the catalog or coverage | Code (Pydantic) | `herramientas.py` |
| Reject arguments not supported by the question | Code (`verificar_anclaje`) | `motor_agente.py`, vocabulary in `config.TERMINOS_*` |
| Compute changes, differences, correlations | Code (calculator, at the LLM's request) | `herramientas.calcular_correlacion_o_cambio` |
| Write the final answer | Code (template) | `motor_agente.sintetizar_respuesta_verificada` |

---

## 🖥️ Streamlit app and API

```bash
streamlit run app/app_streamlit.py
```

The app shows the final answer, the LLM's own text and **the trace of each turn**: tools requested, arguments the LLM proposed,
validated arguments, rejections with their reason and the JSON observations. The 104 evaluation questions work without Ollama; a
new question needs `ollama serve`. You can choose `instantanea` or `vivo` mode.

```bash
uvicorn api.main:app --reload          # http://localhost:8000/docs
```

`POST /consultar` (with `modo_datos`) also returns `rastro_pasos_llm` and `texto_llm`; `POST /evaluar_traza` audits whether the
figures in an external answer come from the tools.

---

## 🚀 How to run it

Guide for Windows and 10 interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish) · Technical
card: **[MODEL_CARD.md](MODEL_CARD.md)** (Spanish)

```powershell
pip install -r requirements.txt; pip install -e .
pytest -q                                    # 20 tests, no Ollama or network
python -m agente.ejecutar_evaluacion         # reproduces reports/ from the recordings (~1 min)
```

To query the LLM again (hours on CPU, resumable): `cd src; python -m agente.correr_llm validacion`, then `prueba_agente` and
`prueba_base`.

---

## 📁 Structure

```text
├── app/app_streamlit.py          app with the tool trace
├── api/main.py                   FastAPI (/health, /herramientas, /consultar, /evaluar_traza)
├── data/
│   ├── instantanea_*.json        World Bank and Open-Meteo snapshots
│   ├── conjunto_validacion.json  44 questions (V01-V44) with ground truth
│   ├── conjunto_prueba.json      60 new questions (T01-T60) with ground truth
│   └── grabacion_llm.jsonl       512 qwen2.5:7b responses (SHA-1 fingerprint of the prompt)
├── src/agente/
│   ├── config.py                 catalog, capability vocabulary, modes and coverage
│   ├── clientes_api.py           HTTP client with cache, pauses and retries
│   ├── datos.py                  snapshots and data source by mode
│   ├── herramientas.py           5 tools + Pydantic + v1/v2 descriptions
│   ├── motor_agente.py           4 approaches; agent with a tool-calling loop and grounding
│   ├── conjuntos.py              test set (60)
│   ├── evaluacion.py             ground truth, LLM/system metrics, 95% CI
│   ├── correr_llm.py             runs and records the LLM calls (resumable)
│   ├── verificacion_vivo.py      ground truth and agent against the live APIs
│   ├── ejecutar_evaluacion.py    evaluation pipeline, tables and figures
│   └── graficos.py               7 PNG figures
├── notebooks/                    ingestion, architecture and evaluation (executed)
├── reports/                      CSV, resultados.json and figures
└── tests/test_agente.py          20 tests
```

---

## ⚖️ Limitations

- **Small sets written by the same author.** With 60 questions, the agent's CI on test goes from 0.88 to 1.00. The test set was
  written after freezing the code, but not by independent annotators.
- **The grounding vocabulary is manual** (`config.TERMINOS_*`): it describes what each tool measures, but an unforeseen synonym or
  a demonym ("Mexicans") produces false abstentions (6.8% on test).
- **The zero-shot and ReAct baselines** in validation reuse recordings from an earlier run with the same prompts (only V25 was
  recorded again); the test ones were recorded with the same prompt and `num_ctx=2048`.
- **Calculation, the LLM's weak spot:** 62.5% in validation and 80.0% on test. The failures are the model's reasoning (calling the
  calculator before seeing the data, believing 2000 is outside 1990–2024), not the code's.
- **The figures are those of the snapshot** downloaded on 2026-10-22; the World Bank revises series and Open-Meteo can vary by
  tenths.

---

## 📚 Sources

- **World Development Indicators** — World Bank, API v2 (CC BY 4.0): <https://api.worldbank.org/v2/> ·
  <https://datahelpdesk.worldbank.org/knowledgebase/articles/889392>
- **Open-Meteo Historical Weather API** — ERA5 / Copernicus reanalysis (CC BY 4.0 data, with attribution):
  <https://open-meteo.com/en/docs/historical-weather-api>. **API terms of use:** Open-Meteo's free access is **for non-commercial
  use only** (this project is an educational portfolio); commercial use requires its paid plan or your own server. The data's CC
  BY license does not change that service condition. `instantanea` mode (evaluation and tests) does not call the API; `vivo` mode
  does, with caching and pauses to respect its limits.

## 📜 License

The **code** is MIT (see [`LICENSE`](LICENSE)). The **data** keep their own license: World Bank WDI (CC BY 4.0) and Open-Meteo /
ERA5 (CC BY 4.0, free API for non-commercial use only), as stated in *Sources*.

---

**Erick Guarnizo** · portfolio project (tool-using agents, local LLM and open data)
